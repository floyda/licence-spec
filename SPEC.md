# Licence specification

Format version 1.

Words in this document: **must** is a requirement; **may** is a permission. "Rejected as `CODE`" means the verifier reports that reason code. "Refused with `CODE`" means the issuer reports that reason code.

## 1. Purpose

A service issues **licence files**. Each licence is bound to one device, is valid for a period of time, and lists **entitlements**: named features the device may use. A program on the device verifies the licence offline, using public keys it already holds.

The licence file is signed. The verifier checks the signature over the exact bytes it received before it reads anything inside them.

## 2. Terms

| Term | Meaning |
|---|---|
| Licence | One signed file binding one device to a validity window and a list of entitlements. |
| Entitlement | A named feature. It may have its own window, which must lie inside the licence window. |
| Window | A start time `nbf` ("not before") and an end time `exp` ("expires"). A time `t` is inside the window when `nbf ≤ t < exp`: the start is included, the end is not. |
| Device ID | An opaque string naming one device. The device supplies its own ID to the verifier. |
| Key ID (`kid`) | A string naming one signing key. |
| Signer | The signing authority. It holds the private key and signs bytes on request. The issuer never holds a private key. |
| Trusted key set | The public keys a verifier accepts, each with its key ID. |
| Clock | The device's current time, given to the verifier as `--now`. A device may have no clock. |
| Last time seen | The latest clock value at which this device accepted a licence. Stored by the verifier between runs. |
| Reason code | A fixed upper-case name saying why a licence was rejected or a request was refused. |

All times are whole seconds since 1970-01-01T00:00:00Z (Unix time), as JSON integers.

## 3. Licence file format

### 3.1 The file

A licence file is a JWS in compact serialisation (RFC 7515, section 7.1):

```
BASE64URL(header) "." BASE64URL(payload) "." BASE64URL(signature)
```

The file is **exactly** these bytes: ASCII only, with no byte-order mark, no whitespace anywhere, and no trailing newline. Any other byte makes the file malformed.

### 3.2 base64url

Each of the three parts uses base64url as RFC 7515 defines it:

- only the characters `A-Z a-z 0-9 - _`;
- no padding: the character `=` never appears;
- the unused low bits of the last character are zero, so each byte string has exactly one encoding;
- no part is empty.

### 3.3 Header

The header is a JSON object with exactly three members, and no others:

| Member | Value |
|---|---|
| `alg` | `"Ed25519"` |
| `kid` | The signer's key ID. 1 to 64 characters from `A-Z a-z 0-9 . _ -`. |
| `typ` | `"licence+jws"` |

The issuer writes the header in RFC 8785 canonical form, which for these members is:

```json
{"alg":"Ed25519","kid":"<key id>","typ":"licence+jws"}
```

### 3.4 Payload

The payload is a JSON object with exactly these members:

| Member | Type | Meaning |
|---|---|---|
| `v` | integer | Format version. Always `1` in this version. |
| `lid` | string | Licence ID (section 3.5). |
| `dev` | string | Device ID. |
| `nbf` | integer | Licence window start, included. |
| `exp` | integer | Licence window end, excluded. |
| `ent` | array | Entitlements, 0 to 64 of them. |

Each entitlement is a JSON object with these members:

| Member | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes | Entitlement name. |
| `nbf` | integer | only with `exp` | Entitlement window start, included. |
| `exp` | integer | only with `nbf` | Entitlement window end, excluded. |

An entitlement has both `nbf` and `exp`, or neither. An entitlement with neither has the licence window.

The entries of `ent` are sorted strictly ascending by `name`, comparing names as bytes. Names are therefore unique.

The issuer writes the payload in RFC 8785 canonical form: members sorted by name, no whitespace, integers written in full.

### 3.5 Licence ID

`lid` is the base64url encoding (section 3.2) of the SHA-256 hash of the RFC 8785 canonical form of the **normalised request**. The normalised request is the issuing request (section 6.1) after it passes every check, with its `ent` array sorted by `name` as in section 3.4.

Two requests that differ only in the order of their entitlements therefore produce the same licence.

### 3.6 Signature

The signature is an Ed25519 signature (RFC 8032) over the **signing input**: the ASCII bytes of `BASE64URL(header) "." BASE64URL(payload)`, exactly as they appear in the file (RFC 7515, section 5.1; RFC 8037). It is 64 bytes, so its base64url form is 86 characters.

Ed25519 is deterministic: the same signing input and key always give the same signature.

### 3.7 JSON rules

These rules apply to the header, the payload and the issuing request:

- The text is valid JSON (RFC 8259) encoded as UTF-8.
- No object has two members with the same name, compared after decoding escapes.
- Every time and the version `v` is a JSON number written as a plain integer: digits only, with no sign, no fraction, no exponent and no leading zero. `1767225600.0` and `1.7672256e9` are not allowed.
- Members not listed in this specification are not allowed.

### 3.8 Value rules

| Value | Rule |
|---|---|
| Times (`nbf`, `exp`) | Integers from 0 to 9007199254740991 (2^53 − 1). |
| Windows | `exp` is greater than `nbf`, for the licence and for every entitlement that has a window. |
| Entitlement window inside the licence window | Entitlement `nbf` ≥ licence `nbf`, and entitlement `exp` ≤ licence `exp`. Equal edges are allowed. |
| Device ID, entitlement name, key ID | 1 to 64 characters from `A-Z a-z 0-9 . _ -`. Compared byte for byte. |
| Entitlements | 0 to 64 per licence. An empty list means "this device is licensed" and nothing more. |
| Licence file size | At most 65536 bytes (64 KiB). |
| Request size | At most 65536 bytes (64 KiB). |

## 4. The signer

The issuer is given a **signer command**: the path of an executable. The issuer runs it directly, not through a shell, with exactly one argument.

| Call | Input | Output on success |
|---|---|---|
| `<signer> key-id` | Nothing on stdin. | The current key ID followed by one newline (`\n`), and nothing else, on stdout. Exit status 0. |
| `<signer> sign` | The bytes to sign on stdin, then end of input. | The base64url signature (section 3.2) followed by one newline, and nothing else, on stdout. Exit status 0. |

For each licence the issuer calls `key-id` once, builds the header with that key ID, builds the signing input, then calls `sign` once with exactly the signing input.

The issuer refuses with `SIGNER_FAILED` when any call:

- exits with a status other than 0;
- takes longer than 10 seconds;
- prints anything other than the output above;
- returns a key ID that breaks the value rules, or a signature that does not decode to exactly 64 bytes.

What the signer writes to stderr is ignored.

The issuer has no private key and no signing code. Every signature in its output comes from the signer.

## 5. Verifying a licence

### 5.1 Inputs

The verifier is given: the licence file bytes, the trusted key set, this device's ID, the clock (or no clock), and the stored last time seen (or none).

### 5.2 Checks, in order

The verifier runs these checks in order and **stops at the first failure**. That failure's reason code is the result. A licence that passes every check is valid.

| # | Check | Rejected as |
|---|---|---|
| 1 | The file is at most 65536 bytes. Checked before anything is parsed. | `TOO_LARGE` |
| 2 | The file is exactly three non-empty base64url parts joined by two dots (sections 3.1 and 3.2). The header decodes to a JSON object (section 3.7) with exactly the members `alg`, `kid` and `typ`, all strings. The signature decodes to exactly 64 bytes. | `MALFORMED` |
| 3 | `alg` is `"Ed25519"` and `typ` is `"licence+jws"`. | `BAD_ALG` |
| 4 | `kid` is the key ID of a key in the trusted key set. | `UNKNOWN_KEY` |
| 5 | The signature is valid, under that key, over the signing input exactly as received. Checked **before** the payload is decoded or parsed. | `BAD_SIGNATURE` |
| 6 | The payload decodes to a JSON object (section 3.7) with a member `v` that is a plain integer. | `MALFORMED` |
| 7 | `v` is a supported format version. Version 1 is the only one. | `UNSUPPORTED_VERSION` |
| 8 | The payload has exactly the members of section 3.4, of the right types, following sections 3.7 and 3.8, with `ent` sorted and each entitlement having both or neither of `nbf` and `exp`. | `MALFORMED` |
| 9 | `dev` equals this device's ID. | `WRONG_DEVICE` |
| 10 | A clock is available. | `NO_CLOCK` |
| 11 | The clock is not earlier than the last time seen. Equal is allowed. With no last time seen, this check passes. | `CLOCK_ROLLBACK` |
| 12 | Every entitlement window lies inside the licence window (section 3.8). | `BAD_ENTITLEMENT_WINDOW` |
| 13 | The clock is at or after the licence `nbf`. | `NOT_YET_VALID` |
| 14 | The clock is before the licence `exp`. | `EXPIRED` |

Check 8 does not test whether entitlement windows lie inside the licence window; check 12 does.

### 5.3 Active entitlements

When a licence is valid, an entitlement is **active** when it has no window, or when the clock is inside its own window (`nbf ≤ clock < exp`).

An entitlement outside its own window is **not** a reason to reject the licence. The licence stays valid; that entitlement is simply not active.

### 5.4 Last time seen

The last time seen changes **only when a licence is valid**. It then becomes the larger of its old value and the clock. It never moves backward, and a rejected licence never changes it.

## 6. Issuing a licence

### 6.1 The request

An issuing request is a JSON object with exactly these members, following sections 3.7 and 3.8:

```json
{
  "dev": "device-0001",
  "nbf": 1767225600,
  "exp": 1769904000,
  "ent": [
    {"name": "export-pdf"},
    {"name": "beta-sync", "nbf": 1767225600, "exp": 1767830400}
  ]
}
```

`dev`, `nbf`, `exp` and `ent` have the meanings of section 3.4. The entries of `ent` may be in any order.

### 6.2 Checks, in order

The issuer runs these checks in order and **stops at the first failure**.

| # | Check | Refused with |
|---|---|---|
| 1 | The request is at most 65536 bytes and is a JSON object with exactly the members `dev`, `nbf`, `exp` and `ent`; each entitlement is an object with `name` and optionally `nbf` and `exp`; every member has the right JSON type; section 3.7 holds. | `MALFORMED_REQUEST` |
| 2 | Every string and time is inside the value rules of section 3.8. | `BAD_VALUE` |
| 3 | `exp` is greater than `nbf` for the licence. Each entitlement has both or neither of `nbf` and `exp`, and where it has both, `exp` is greater than `nbf`. | `BAD_WINDOW` |
| 4 | There are at most 64 entitlements. | `TOO_MANY_ENTITLEMENTS` |
| 5 | Entitlement names are unique. | `DUPLICATE_ENTITLEMENT` |
| 6 | Every entitlement window lies inside the licence window. | `ENTITLEMENT_OUTSIDE_LICENCE` |
| 7 | The signer calls succeed (section 4). | `SIGNER_FAILED` |

### 6.3 Building the licence

1. Normalise the request: sort `ent` by `name`, comparing names as bytes.
2. Compute `lid` from the normalised request (section 3.5).
3. Build the payload from the normalised request: `v` = 1, `lid`, `dev`, `nbf`, `exp`, `ent`. Write it in RFC 8785 canonical form.
4. Call the signer for its key ID. Build the header and write it in RFC 8785 canonical form.
5. Build the signing input from the two encoded parts.
6. Call the signer to sign the signing input.
7. Join the three parts with dots.

The same normalised request, signed by a signer with the same key, always gives a byte-identical licence file.

## 7. Reason codes

Every rejection and every refusal carries exactly one reason code, chosen by the check order in section 5.2 or 6.2.

**Verifier**

| Code | Meaning |
|---|---|
| `TOO_LARGE` | The file is over 64 KiB. |
| `MALFORMED` | The file breaks the format rules. |
| `BAD_ALG` | The header names an algorithm or type other than the ones in section 3.3. |
| `UNKNOWN_KEY` | The key ID is not in the trusted key set. |
| `BAD_SIGNATURE` | The signature does not check. |
| `UNSUPPORTED_VERSION` | The format version is not one this verifier supports. |
| `WRONG_DEVICE` | The licence names another device. |
| `NO_CLOCK` | The device has no clock. |
| `CLOCK_ROLLBACK` | The clock is earlier than the last time seen. |
| `BAD_ENTITLEMENT_WINDOW` | An entitlement window lies outside the licence window. |
| `NOT_YET_VALID` | The clock is before the licence window. |
| `EXPIRED` | The clock is at or after the end of the licence window. |

**Issuer**

| Code | Meaning |
|---|---|
| `MALFORMED_REQUEST` | The request is not a well-formed request. |
| `BAD_VALUE` | A string or time breaks the value rules. |
| `BAD_WINDOW` | A window ends at or before its start, or an entitlement has only one of `nbf` and `exp`. |
| `TOO_MANY_ENTITLEMENTS` | More than 64 entitlements. |
| `DUPLICATE_ENTITLEMENT` | Two entitlements share a name. |
| `ENTITLEMENT_OUTSIDE_LICENCE` | An entitlement window lies outside the licence window. |
| `SIGNER_FAILED` | The signer did not return a usable key ID or signature. |

**Service only**

| Code | Meaning |
|---|---|
| `UNAUTHORIZED` | The bearer token is missing or wrong. |

## 8. Test entry points

Each implementation provides a small command-line program, so that it can be driven and checked from outside. Exit status 2 always means a usage error: bad arguments, or an input file that cannot be read or is not in the required shape. A usage error prints a message on stderr.

### 8.1 `licence-issue` (issuer)

```
licence-issue --request <request.json> --signer-cmd <signer>
```

- On success: prints exactly the licence file bytes on stdout, with no trailing newline, and exits 0.
- On refusal: prints one line of JSON, `{"code":"<issuer code>","message":"<text>"}`, on stdout and exits 1.
- `<request.json>` holds the request bytes (section 6.1). A file that cannot be read is a usage error; a file whose content is not a valid request is a refusal.

### 8.2 `licence-verify` (verifier)

```
licence-verify --file <licence> --keys <keys.json> --device-id <id> [--now <time>] --state <state.json>
```

- `--file`: the licence file. Its bytes are checked exactly as stored.
- `--keys`: the trusted key set, as a JWK Set (RFC 7517, section 5). Each key has `kty` `"OKP"`, `crv` `"Ed25519"`, `x` (the 32-byte public key in base64url) and `kid`. A key of any other type, or two keys with the same `kid`, is a usage error.
- `--device-id`: this device's ID.
- `--now`: the clock, as a plain integer. Leaving it out means the device has no clock.
- `--state`: the file holding the last time seen, as `{"last_seen": <integer>}`. A missing file means no last time seen. A file that cannot be read, or is not in this shape, is a usage error. When a licence is valid, the verifier writes the new last time seen to this file (section 5.4), replacing it in a single step so that a crash cannot leave it half-written.

Output: one line of JSON on stdout, then a newline:

```json
{"valid":true,"reason":null,"lid":"<licence id>","active":["export-pdf"]}
```

| Member | Value |
|---|---|
| `valid` | `true` or `false`. |
| `reason` | `null` when valid; otherwise the reason code. |
| `lid` | The licence ID when valid; otherwise `null`. |
| `active` | Names of the active entitlements, sorted by name as bytes. Empty when not valid. |

The order of members in the output does not matter. Exit status: 0 when valid, 1 when rejected.

For any licence file, `licence-verify` prints a result and exits 0 or 1 within 1 second. It never ends with an unhandled error.

A device that deletes its state file loses rollback protection. Protecting that file is the device's job and is outside this specification.

### 8.3 `licence-signd` (issuing service)

An HTTP service. The full description is `api/openapi.yaml`.

Configuration, from environment variables:

| Variable | Required | Meaning |
|---|---|---|
| `LICENCE_SIGND_TOKEN` | yes | The bearer token clients must send. |
| `LICENCE_SIGND_SIGNER_CMD` | yes | The signer command (section 4). |
| `LICENCE_SIGND_PORT` | no | TCP port to listen on. Default `8080`. |

Endpoints:

- `POST /licences`: the body is an issuing request (section 6.1) with content type `application/json`.
  - The service checks the token first. A missing or wrong `Authorization: Bearer <token>` header gets status 401 with code `UNAUTHORIZED`.
  - It then runs the checks of section 6.2.

  | Status | When | Body |
  |---|---|---|
  | 200 | Licence issued. The same request gets 200 and the same bytes every time. | The licence file, content type `application/jose`. |
  | 400 | Checks 1 to 6 failed, or the content type is not `application/json` (`MALFORMED_REQUEST`). | Error object. |
  | 401 | Token missing or wrong. | Error object, code `UNAUTHORIZED`. |
  | 502 | Check 7 failed. | Error object, code `SIGNER_FAILED`. |

- `GET /healthz`: no token needed. Status 200, body `ok`.

The error object is JSON: `{"code":"<code>","message":"<text>"}`.

Concurrent requests are allowed. Concurrent identical requests all get the same licence; concurrent different requests each get their own.

The service is delivered as a Docker image that runs `licence-signd`, listens on `LICENCE_SIGND_PORT`, and can run a signer command mounted into the container.

## 9. Libraries

No hand-written cryptography: signature checking and hashing use the libraries named here.

| Side | Need | Library |
|---|---|---|
| Verifier (Python) | Ed25519 signature check | `cryptography` |
| Verifier (Python) | JOSE handling | Optional. A JOSE library may be used (`joserfc` and `jwcrypto` both support `Ed25519`), but the rules here win, including the check order and strict decoding. |
| Issuer (Rust) | SHA-256 | `sha2` |
| Issuer (Rust) | RFC 8785 canonical JSON | `serde_json_canonicalizer` |
| Issuer (Rust) | Signing | None. The signer signs. |

The verifier never re-serialises JSON: it checks the signature over the bytes it received, so it needs no canonical-JSON library.

## 10. Versioning

Only format version 1 exists. A later version will use a new value of `v`. A verifier keeps accepting every earlier version it ever supported.

Keys rotate without a format change: a new key gets a new `kid`, and verifiers add its public key to their trusted key set.

## Appendix A: Worked example

This example is complete and can be checked byte for byte. It uses the test key from RFC 8032, section 7.1, test 1. **That key's secret is public. Never trust it in production.**

**Key.** As a trusted key set (section 8.2):

```json
{"keys":[{"kty":"OKP","crv":"Ed25519","kid":"rfc8032-test1","x":"11qYAYKxCrfVS_7TyWQHOg7hcvPapiMlrwIaaPcHURo"}]}
```

**Request**, as sent (entitlements deliberately not sorted):

```json
{"dev":"device-0001","nbf":1767225600,"exp":1769904000,"ent":[{"name":"export-pdf"},{"name":"beta-sync","nbf":1767225600,"exp":1767830400}]}
```

`nbf` is 2026-01-01T00:00:00Z, `exp` is 2026-02-01T00:00:00Z, and `beta-sync` ends at 2026-01-08T00:00:00Z.

**Normalised request**, canonical form (section 3.5). Its SHA-256, in base64url, is the licence ID:

```
{"dev":"device-0001","ent":[{"exp":1767830400,"name":"beta-sync","nbf":1767225600},{"name":"export-pdf"}],"exp":1769904000,"nbf":1767225600}
```

```
lid = 35mgbZ5GfbOvc_JbFUndpWDmlwCpoh1xlWp9ModCmt0
```

**Header**, canonical form:

```
{"alg":"Ed25519","kid":"rfc8032-test1","typ":"licence+jws"}
```

**Payload**, canonical form:

```
{"dev":"device-0001","ent":[{"exp":1767830400,"name":"beta-sync","nbf":1767225600},{"name":"export-pdf"}],"exp":1769904000,"lid":"35mgbZ5GfbOvc_JbFUndpWDmlwCpoh1xlWp9ModCmt0","nbf":1767225600,"v":1}
```

**Signing input** (section 3.6):

```
eyJhbGciOiJFZDI1NTE5Iiwia2lkIjoicmZjODAzMi10ZXN0MSIsInR5cCI6ImxpY2VuY2UrandzIn0.eyJkZXYiOiJkZXZpY2UtMDAwMSIsImVudCI6W3siZXhwIjoxNzY3ODMwNDAwLCJuYW1lIjoiYmV0YS1zeW5jIiwibmJmIjoxNzY3MjI1NjAwfSx7Im5hbWUiOiJleHBvcnQtcGRmIn1dLCJleHAiOjE3Njk5MDQwMDAsImxpZCI6IjM1bWdiWjVHZmJPdmNfSmJGVW5kcFdEbWx3Q3BvaDF4bFdwOU1vZENtdDAiLCJuYmYiOjE3NjcyMjU2MDAsInYiOjF9
```

**Licence file**, 431 bytes, no trailing newline:

```
eyJhbGciOiJFZDI1NTE5Iiwia2lkIjoicmZjODAzMi10ZXN0MSIsInR5cCI6ImxpY2VuY2UrandzIn0.eyJkZXYiOiJkZXZpY2UtMDAwMSIsImVudCI6W3siZXhwIjoxNzY3ODMwNDAwLCJuYW1lIjoiYmV0YS1zeW5jIiwibmJmIjoxNzY3MjI1NjAwfSx7Im5hbWUiOiJleHBvcnQtcGRmIn1dLCJleHAiOjE3Njk5MDQwMDAsImxpZCI6IjM1bWdiWjVHZmJPdmNfSmJGVW5kcFdEbWx3Q3BvaDF4bFdwOU1vZENtdDAiLCJuYmYiOjE3NjcyMjU2MDAsInYiOjF9.IailDh78OE1XqlMLTA7FCqvQ-aknsV1_3TJMlqWYp9f2NCb7R00If3GjXtaE8aIepPO8hxQxZoDMWHqXq0DNBQ
```

**Expected results** with `--device-id device-0001` and no state file:

| `--now` | Result |
|---|---|
| `1767225600` | Valid. `active` is `["beta-sync","export-pdf"]`. |
| `1767830400` | Valid. `active` is `["export-pdf"]`: `beta-sync` has ended. |
| `1769904000` | Rejected as `EXPIRED`. |
| `1767225600` with `--device-id device-0002` | Rejected as `WRONG_DEVICE`. |
