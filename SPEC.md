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
| Device ID | An opaque string naming one device. A real device takes its ID from a source its user cannot change, such as its hardware. The verifier's `--device-id` option exists so the verifier can be driven from outside (section 8.2). |
| Key ID (`kid`) | A string naming one signing key. |
| Signer | The signing authority. It holds the private keys and signs bytes on request. The issuer never holds a private key. |
| Trusted key set | The public keys a verifier accepts, each with its key ID. |
| Clock | The device's current time, given to the verifier as `--now`. A device may have no clock. |
| Last time seen | The latest clock value recorded by the verifier (section 5.4). Stored between runs. |
| Reason code | A fixed upper-case name saying why a licence was rejected or a request was refused. |
| Plain integer | A JSON number, or a command-line value, written as ASCII digits only: no sign, no fraction, no exponent, and no leading zero. `0` is a plain integer. |

All times are whole seconds since 1970-01-01T00:00:00Z (Unix time).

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
- the length is never one more than a multiple of 4;
- the unused low bits of the last character are zero, so each byte string has exactly one encoding;
- no part is empty.

Whether a part follows these rules can be checked from its characters alone, without looking at what it decodes to.

### 3.3 Header

The header is a JSON object with exactly three members, and no others:

| Member | Value |
|---|---|
| `alg` | `"Ed25519"` |
| `kid` | The signer's key ID. 1 to 64 characters from `A-Z a-z 0-9 . _ -`. |
| `typ` | `"licence+jws"` |

The encoded header part is at most 256 characters.

The issuer writes the header in RFC 8785 canonical form, which for these members is:

```json
{"alg":"Ed25519","kid":"<key id>","typ":"licence+jws"}
```

### 3.4 Payload

The payload is a JSON object with exactly these members:

| Member | Type | Meaning |
|---|---|---|
| `v` | plain integer | Format version. Always `1` in this version. |
| `lid` | string | Licence ID (section 3.5): exactly 43 base64url characters (section 3.2), decoding to 32 bytes. |
| `dev` | string | Device ID. |
| `nbf` | plain integer | Licence window start, included. |
| `exp` | plain integer | Licence window end, excluded. |
| `ent` | array | Entitlements, 0 to 64 of them. |

Each entitlement is a JSON object with these members:

| Member | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes | Entitlement name. |
| `nbf` | plain integer | only with `exp` | Entitlement window start, included. |
| `exp` | plain integer | only with `nbf` | Entitlement window end, excluded. |

An entitlement has both `nbf` and `exp`, or neither. An entitlement with neither has the licence window.

The entries of `ent` are sorted strictly ascending by `name`, comparing names as bytes. Names are therefore unique.

The issuer writes the payload in RFC 8785 canonical form: members sorted by name, no whitespace, integers written in full.

### 3.5 Licence ID

`lid` is the base64url encoding (section 3.2) of the SHA-256 hash of the RFC 8785 canonical form of the **normalised request**. The normalised request is the issuing request (section 6.1) after it passes every check, with its `ent` array sorted by `name` as in section 3.4.

Two requests that differ only in the order of their entitlements therefore produce the same licence. The verifier checks the format of `lid` but does not recompute it.

### 3.6 Signature

The signature is an Ed25519 signature (RFC 8032) over the **signing input**: the ASCII bytes of `BASE64URL(header) "." BASE64URL(payload)`, exactly as they appear in the file (RFC 7515, section 5.1; RFC 8037). It is 64 bytes, so its base64url form is 86 characters.

Ed25519 is deterministic: the same signing input and key always give the same signature.

### 3.7 JSON rules

These rules apply to every JSON text in this specification: the header, the payload, the issuing request, the trusted key set and the state file.

- The text is strict JSON (RFC 8259) in strict UTF-8: no byte-order mark, no invalid UTF-8, and no `\u` escape that decodes to an unpaired surrogate. `NaN`, `Infinity` and other non-JSON literals are not allowed.
- No object has two members with the same name, compared after decoding escapes.
- Every value this specification calls a plain integer is a JSON number written as a plain integer (section 2). `1767225600.0`, `1.7672256e9` and `-1` are not plain integers. `true` and `false` are never integers.
- Members not listed in this specification are not allowed.
- Implementations read integers from their text, so that a very long run of digits is reported by the rules here and never crashes a parser. JSON nested more than 16 levels deep is malformed, and never crashes a parser. A payload whose text is not strict JSON as the first rule of this section defines it, or that is nested more than 16 levels deep, counting the outermost value as level 1, is `MALFORMED` at check 6, whatever its `v`. Only arrays and objects count as levels; a string, number or literal inside them does not add one.

The verifier does not require canonical form: the order of members and the whitespace inside a decoded header or payload do not matter. A verifier compares decoded string values; how a string is escaped in the text does not matter. (The file itself has no whitespace, because every part is base64url.)

### 3.8 Value rules

| Value | Rule |
|---|---|
| Times (`nbf`, `exp`) | Plain integers from 0 to 9007199254740991 (2^53 − 1). |
| Format version `v` | A plain integer from 0 to 9007199254740991. |
| Windows | `exp` is greater than `nbf`, for the licence and for every entitlement that has a window. |
| Entitlement window inside the licence window | Entitlement `nbf` ≥ licence `nbf`, and entitlement `exp` ≤ licence `exp`. Equal edges are allowed. |
| Device ID, entitlement name, key ID | 1 to 64 characters from `A-Z a-z 0-9 . _ -`. Compared byte for byte. |
| Licence ID | Exactly 43 base64url characters, decoding to 32 bytes. |
| Entitlements | 0 to 64 per licence. An empty list means "this device is licensed" and nothing more. |
| Licence file size | At most 65536 bytes (64 KiB). |
| Request size | At most 65536 bytes (64 KiB). |

## 4. The signer

The issuer is given a **signer command**: the path of an executable. The issuer runs it directly, not through a shell, with the arguments below. The signer inherits the issuer's environment, so it can find its own key configuration there.

| Call | Input | Output on success |
|---|---|---|
| `<signer> key-id` | Nothing on stdin. | The current key ID followed by one newline (`\n`), and nothing else, on stdout. Exit status 0. |
| `<signer> sign <kid>` | The bytes to sign on stdin, then end of input. | The base64url signature (section 3.2), made with the key named `<kid>`, followed by one newline, and nothing else, on stdout. Exit status 0. |

`sign` fails (exits with a status other than 0) when `<kid>` is not the signer's current key. A licence therefore never names one key and carries a signature from another, even when the signer changes key between the two calls.

For each licence the issuer calls `key-id` once, builds the header with that key ID, builds the signing input, then calls `sign` once with that key ID and exactly the signing input.

The issuer refuses with `SIGNER_FAILED` when any call:

- cannot be started (for example, the path does not exist or is not executable);
- exits with a status other than 0;
- has not exited 10 seconds after it was started. The issuer then kills it;
- prints more than 256 bytes on stdout, or anything other than the output above;
- returns a key ID that breaks the value rules, or a signature that does not decode to exactly 64 bytes.

What the signer writes to stderr is ignored.

The issuer has no private key and no signing code. Every signature in its output comes from the signer.

The signing key must be used only for licences. A key that also signs other data could be made to sign something that reads as a licence.

## 5. Verifying a licence

### 5.1 Inputs

The verifier is given: the licence file bytes, the trusted key set, this device's ID, the clock (or no clock), and the stored last time seen (or none).

Before any check below runs, the verifier validates its arguments, the trusted key set and the state file (section 8.2). Any problem with them is a usage error: no check runs and no result is reported.

### 5.2 Checks, in order

The verifier runs these checks in order and **stops at the first failure**. That failure's reason code is the result. A licence that passes every check is valid.

| # | Check | Rejected as |
|---|---|---|
| 1 | The file is at most 65536 bytes. The verifier reads at most 65537 bytes of it, before anything is parsed. | `TOO_LARGE` |
| 2 | The file is exactly three parts joined by two dots, and every part follows section 3.2. The payload part is checked only as base64url text: its content is not decoded or parsed here. The header part is at most 256 characters and decodes to a JSON object (section 3.7) with exactly the members `alg`, `kid` and `typ`, all strings, with `kid` following section 3.8. The signature decodes to exactly 64 bytes. | `MALFORMED` |
| 3 | `alg` is exactly `"Ed25519"` and `typ` is exactly `"licence+jws"`. | `BAD_ALG` |
| 4 | `kid` is the key ID of a key in the trusted key set. | `UNKNOWN_KEY` |
| 5 | The signature is valid, under that key, over the signing input exactly as received. Checked **before** the payload is decoded or parsed. | `BAD_SIGNATURE` |
| 6 | The payload decodes to strict UTF-8 JSON, is an object with no duplicate member names, and has a member `v` that is a plain integer no greater than 9007199254740991. The no-duplicate-names rule applies to every object in the payload, not only the outermost. Of the other rules of sections 3.7 and 3.8, only the nesting limit applies at this check. | `MALFORMED` |
| 7 | `v` is a supported format version. Version 1 is the only one. | `UNSUPPORTED_VERSION` |
| 8 | Every other rule of sections 3.4, 3.7 and 3.8, listed in full: exactly the members of section 3.4, of the right types; times as plain integers within range; `exp` greater than `nbf` for the licence and for every entitlement with a window; `dev`, entitlement names and `lid` in the right format; at most 64 entitlements, sorted and unique; each entitlement with both or neither of `nbf` and `exp`. | `MALFORMED` |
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

When a licence passes checks 1 to 11, the last time seen becomes the larger of its old value and the clock. Such a licence is genuine, is for this device, and has a clock that has not gone backward, so its clock can be trusted as far as the verifier can tell.

This happens whether the licence is then valid or is rejected at checks 12 to 14. Otherwise an expired licence could be made valid again by winding the clock back inside its window.

A licence rejected at checks 1 to 11 never changes the last time seen. The last time seen never moves backward.

If the new value cannot be saved, the verifier stops with a usage error and reports no result. It never reports a result whose clock it could not record.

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

The issuer runs these checks in order and **stops at the first failure**. The issuer makes no call to the signer for a request it refuses at checks 1 to 7.

| # | Check | Refused with |
|---|---|---|
| 1 | The request is at most 65536 bytes of strict UTF-8 JSON (section 3.7), and is an object with exactly the members `dev`, `nbf`, `exp` and `ent`; each entitlement is an object with `name` and optionally `nbf` and `exp`; strings are strings, `ent` is an array, and every time is a plain integer. A number with a sign, fraction or exponent fails here. | `MALFORMED_REQUEST` |
| 2 | Every string and time is inside the value rules of section 3.8. A plain integer greater than 9007199254740991, however many digits it has, fails here. | `BAD_VALUE` |
| 3 | `exp` is greater than `nbf` for the licence. Each entitlement has both or neither of `nbf` and `exp`, and where it has both, `exp` is greater than `nbf`. | `BAD_WINDOW` |
| 4 | The licence window is at most 31622400 seconds (366 days) long: `exp` − `nbf` ≤ 31622400. | `WINDOW_TOO_LONG` |
| 5 | There are at most 64 entitlements. | `TOO_MANY_ENTITLEMENTS` |
| 6 | Entitlement names are unique. | `DUPLICATE_ENTITLEMENT` |
| 7 | Every entitlement window lies inside the licence window. | `ENTITLEMENT_OUTSIDE_LICENCE` |
| 8 | The signer calls succeed (section 4). | `SIGNER_FAILED` |

Check 4 enforces short licences: a device keeps working by being issued a new licence before the old one ends. It is an issuing rule only; the verifier does not test it.

### 6.3 Building the licence

1. Normalise the request: sort `ent` by `name`, comparing names as bytes.
2. Compute `lid` from the normalised request (section 3.5).
3. Build the payload from the normalised request: `v` = 1, `lid`, `dev`, `nbf`, `exp`, `ent`. Write it in RFC 8785 canonical form.
4. Call `<signer> key-id`. Build the header with that key ID and write it in RFC 8785 canonical form.
5. Build the signing input from the two encoded parts.
6. Call `<signer> sign <kid>` with that key ID and the signing input.
7. Join the three parts with dots.

The same normalised request, signed with the same key, always gives a byte-identical licence file. After the signer changes key, the same request gives a new licence signed with the new key.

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
| `WINDOW_TOO_LONG` | The licence window is longer than 366 days. |
| `TOO_MANY_ENTITLEMENTS` | More than 64 entitlements. |
| `DUPLICATE_ENTITLEMENT` | Two entitlements share a name. |
| `ENTITLEMENT_OUTSIDE_LICENCE` | An entitlement window lies outside the licence window. |
| `SIGNER_FAILED` | The signer could not be run, or did not return a usable key ID or signature. |

**Service only**

| Code | Meaning |
|---|---|
| `UNAUTHORIZED` | The bearer token is missing or wrong. |

## 8. Test entry points

Each implementation provides a small command-line program, so that it can be driven and checked from outside.

Exit status 2 always means a usage error: bad arguments, or an input file that cannot be read or is not in the shape this section requires. A usage error prints a message on stderr and **nothing on stdout**.

### 8.1 `licence-issue` (issuer)

```
licence-issue --request <request.json> --signer-cmd <signer>
```

- On success: prints exactly the licence file bytes on stdout, with no trailing newline, and exits 0.
- On refusal: prints one line of JSON, `{"code":"<issuer code>","message":"<text>"}`, followed by one newline, on stdout, and exits 1.
- `--request`: only a file that cannot be read (missing, a directory, no permission) is a usage error. The content of any readable file, empty or not, goes through the checks of section 6.2.
- `--signer-cmd`: a signer that cannot be started is a refusal with `SIGNER_FAILED`, not a usage error.

### 8.2 `licence-verify` (verifier)

```
licence-verify --file <licence> --keys <keys.json> --device-id <id> [--now <time>] --state <state.json>
```

The verifier validates every argument and reads the key set and the state file **before** it checks the licence (section 5.1).

- `--file`: the licence file, checked exactly as stored. The verifier reads at most 65537 bytes. A file that cannot be opened or read is a usage error; any content that can be read gets a result.
- `--keys`: the trusted key set, as a JWK Set (RFC 7517, section 5) following section 3.7:
  - a JSON object with exactly one member, `keys`, a non-empty array;
  - each key is an object with exactly the members `kty` `"OKP"`, `crv` `"Ed25519"`, `kid` (following section 3.8) and `x` (strict base64url, section 3.2, decoding to exactly 32 bytes);
  - no two keys share a `kid`.

  Anything else is a usage error, including a private key member `d` and a key the `cryptography` library cannot load.
- `--device-id`: this device's ID, following section 3.8. Anything else is a usage error.
- `--now`: the clock, as a plain integer (section 2) from 0 to 9007199254740991. Anything else, including an empty value, is a usage error. Leaving the option out means the device has no clock.
- `--state`: the file holding the last time seen.
  - If the file does not exist, there is no last time seen.
  - Otherwise it must be JSON following section 3.7: an object with exactly one member, `last_seen`, whose value is a time (section 3.8). Anything else, including an empty file, is a usage error.
  - The verifier holds an exclusive lock on `<state.json>.lock` from reading the state until it has written it, so two runs cannot interleave.
  - If the state file or its lock cannot be opened or created for any reason other than the state file not existing, the run is a usage error.
  - When the last time seen changes (section 5.4), the verifier writes a temporary file in the same directory and renames it over the state file, so a crash cannot leave it half-written. If that fails, it is a usage error.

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

For any licence file content, of any size, `licence-verify` prints a result and exits 0 or 1 within 1 second, unless a usage error stops it first. It never ends with an unhandled error.

### 8.3 `licence-signd` (issuing service)

An HTTP service. `api/openapi.yaml` describes it; where the two differ, this section wins.

**Configuration**, from environment variables:

| Variable | Required | Meaning |
|---|---|---|
| `LICENCE_SIGND_TOKEN` | yes | The bearer token clients must send. Must not be empty. |
| `LICENCE_SIGND_SIGNER_CMD` | yes | The signer command (section 4). Must not be empty. |
| `LICENCE_SIGND_PORT` | no | TCP port, a plain integer from 1 to 65535. Default `8080`. |

If a required variable is missing or empty, or the port is not valid, the service does not start: it prints a message on stderr and exits with status 2. The signer command is not checked at start-up; a signer that cannot be started is a `SIGNER_FAILED` refusal for each request.

The service listens on all addresses (`0.0.0.0`) at the configured port. It speaks plain HTTP. In real use it sits behind a proxy that provides TLS; that proxy is outside this specification.

**Endpoints**

- `GET /healthz`: no token needed. Status 200, content type `text/plain`, body exactly `ok` with no newline.
- `POST /licences`: issues a licence. The service handles a request in this order and stops at the first failure:

  | # | Check | Status and code |
  |---|---|---|
  | 1 | There is exactly one `Authorization` header, of the form `Bearer <token>`: the scheme compared case-insensitively, one space, then a token equal byte for byte to `LICENCE_SIGND_TOKEN`, compared in constant time. | 401 `UNAUTHORIZED` |
  | 2 | The `Content-Type` media type is `application/json`, compared case-insensitively, with any parameters ignored. A missing header fails. | 400 `MALFORMED_REQUEST` |
  | 3 | There is no `Content-Encoding` other than `identity`, and the body is at most 65536 bytes. The service rejects a larger `Content-Length` without reading the body, and stops reading a body after 65537 bytes. | 400 `MALFORMED_REQUEST` |
  | 4 | Section 6.2, checks 1 to 7. | 400, with the issuer code |
  | 5 | Section 6.2, check 8. | 502 `SIGNER_FAILED` |

  On success: status 200, content type `application/jose`, body exactly the licence file. The same request, while the signer's key is unchanged, gets 200 and the same bytes every time.

- Any other path is 404, and any other method on these paths is 405. Neither needs a token, and their bodies are not specified.
- Any unexpected failure inside the service is 500. Its body is not specified.

Every refusal body is the error object: JSON `{"code":"<code>","message":"<text>"}`.

**Concurrency.** Concurrent requests are allowed. The service works on at most 16 issuing requests at once; further requests wait their turn. Concurrent identical requests all get the same licence; concurrent different requests each get their own.

**Docker.** The service is delivered as a Docker image that runs `licence-signd` and listens as above. The image must be able to run a signer mounted into the container that is either a statically linked executable or a `#!/bin/sh` script, so the image includes `/bin/sh`.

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

## 10. Versioning and keys

Only format version 1 exists. A later version will use a new value of `v`. A verifier keeps accepting every earlier version it ever supported.

Keys rotate without a format change: a new key gets a new `kid`, and verifiers add its public key to their trusted key set. Removing a key from a trusted key set retires it: licences signed with it are then rejected as `UNKNOWN_KEY`. Retiring every key that ever signed a format version is how that version is retired.

## 11. Outside this specification

These matter in real use but are not specified here:

- **TLS** in front of the service (section 8.3).
- **Which entitlements a client may request.** Anyone holding the service token can request any entitlement name for any device. Limiting that is a policy for the deployment.
- **Where a real device gets its device ID** (section 2).
- **Protecting the state file.** A device that deletes its state file loses rollback protection.
- **A device clock that wrongly jumps forward.** The last time seen moves forward with it, so later runs with the correct time are rejected as `CLOCK_ROLLBACK` until the clock catches up. Version 1 has no recovery path except clearing the state file.
- **The test key in Appendix A.** Its secret is public. Never put it in a production trusted key set.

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
