# Acceptance criteria

Each criterion stands alone: you can tell whether software meets it from its own wording and `SPEC.md`. Numbers never change. A criterion that stops applying stays listed, marked "Retired".

"The verifier" is `licence-verify`, "the issuer" is `licence-issue`, and "the service" is `licence-signd` (`SPEC.md`, section 8).

Where a criterion names a reason code, it is the code reported when no earlier check fails, in the check order of `SPEC.md`, section 5.2 (verifier) or 6.2 (issuer).

## AC-01: Trusted keys only

A licence verifies only when its header `kid` names a key in the trusted key set and the signature checks against that key. An unknown `kid` is rejected as `UNKNOWN_KEY`; a signature that does not check is rejected as `BAD_SIGNATURE`.

## AC-02: Any change breaks it

Changing, adding or removing any byte of a valid licence file makes the verifier reject it.

## AC-03: One device

A licence is valid only when `--device-id` equals its `dev`. Otherwise it is rejected as `WRONG_DEVICE`.

## AC-04: Licence window

With a clock, a licence is valid from its `nbf` included up to its `exp` excluded. A clock before `nbf` is rejected as `NOT_YET_VALID`; a clock at or after `exp` is rejected as `EXPIRED`.

## AC-05: Entitlement window

In a valid licence, an entitlement with a window is listed in `active` only when the clock is at or after its `nbf` and before its `exp`. Being outside its window does not make the licence invalid.

## AC-06: Inherited window

In a valid licence, an entitlement with no window is always listed in `active`.

## AC-07: Windows inside the licence

The issuer and the service refuse a request in which any entitlement window starts before the licence window or ends after it, with `ENTITLEMENT_OUTSIDE_LICENCE`. Equal edges are allowed.

## AC-08: Never crashes

For any licence file content, of any size, the verifier prints one JSON result and exits with status 0 or 1 within 1 second. It never ends with an unhandled error. A licence file that cannot be read is a usage error: exit status 2, nothing on stdout.

## AC-09: Earlier versions

Every licence file valid under an earlier format version is still valid under the current verifier, with the same active entitlements, while its signing key is still trusted.

## AC-10: Clock rollback

A `--now` earlier than the last time seen is rejected as `CLOCK_ROLLBACK`. A run with no `--now` is rejected as `NO_CLOCK`.

## AC-11: Same request, same licence

Issuing the same request twice with the same signer key gives byte-identical licence files, from the issuer and from the service. Requests that differ only in the order of their entitlements count as the same request.

## AC-12: Every rejection has a reason

Every rejection and every refusal carries exactly one reason code from `SPEC.md`, section 7, and it is the code of the first failing check in the order `SPEC.md` gives.

## AC-13: No private key in the issuer

The issuer and the service hold no private key and contain no signing code. Every signature they output came from the signer command, called as `sign <kid>` with the key ID in that licence's header, over exactly the signing input in that output.

## AC-14: One algorithm

In a file whose three parts are well formed, the verifier accepts only `alg` `"Ed25519"` with `typ` `"licence+jws"`. Any other string value, including `"none"` and `"EdDSA"`, is rejected as `BAD_ALG`.

## AC-15: Size limit

A licence file over 65536 bytes is rejected as `TOO_LARGE` without being parsed, and the verifier reads no more than 65537 bytes of it.

## AC-16: Exact bytes

For a given request and signer key, the issuer's output is byte for byte the licence file that `SPEC.md`, section 6.3, describes, including the licence ID and the canonical header and payload.

## AC-17: Strict about the unknown

A correctly signed licence with an unknown format version is rejected as `UNSUPPORTED_VERSION`, whatever other members it has (a payload that is not strict JSON, or is nested too deeply, is `MALFORMED` first: section 3.7). A correctly signed licence of a known version with a member that `SPEC.md` does not list is rejected as `MALFORMED`.

## AC-18: Invalid requests refused

The issuer and the service refuse a request that breaks `SPEC.md`, section 6.2, with the code of the first failing check: `MALFORMED_REQUEST`, `BAD_VALUE`, `BAD_WINDOW`, `WINDOW_TOO_LONG`, `TOO_MANY_ENTITLEMENTS` or `DUPLICATE_ENTITLEMENT`.

## AC-19: Service errors

The service follows the request order of `SPEC.md`, section 8.3: a missing or wrong bearer token gets 401 `UNAUTHORIZED`; a wrong content type, an encoded body or a body over 65536 bytes gets 400 `MALFORMED_REQUEST`; a refused request gets 400 with its issuer code; a signer failure gets 502 `SIGNER_FAILED`. Each refusal body is the JSON error object `SPEC.md` describes.

## AC-20: Concurrent issuing

Concurrent identical requests to the service all get the same licence. Concurrent different requests each get their own correct licence.

## AC-21: Last time seen

The last time seen becomes the larger of its old value and the clock whenever a licence passes checks 1 to 11 of `SPEC.md`, section 5.2, including a licence then rejected at checks 12 to 14. A licence rejected at checks 1 to 11 never changes it, and it never moves backward. If the new value cannot be saved, the verifier exits with status 2 and prints no result.

## AC-22: Vetted cryptography

The verifier checks Ed25519 signatures with the `cryptography` library and contains no hand-written cryptography.

## AC-23: Strict encoding

The verifier rejects as `MALFORMED`:

- any byte outside the compact JWS, including a trailing newline;
- a part that is not strict base64url (padding, characters outside the alphabet, a bad length, non-zero unused bits), whatever the signature;
- a header that is not strict JSON, has duplicate member names, or has a `kid` outside the value rules;
- in a correctly signed payload: duplicate member names, numbers that are not plain integers, and entitlements not sorted by name.

## AC-24: Short licences

The issuer and the service refuse a request whose licence window is longer than 31622400 seconds (366 days), with `WINDOW_TOO_LONG`. A window of exactly 31622400 seconds is allowed.

## AC-25: Usage errors first

The verifier checks its arguments, its trusted key set and its state file before it checks the licence. Any problem with them, as `SPEC.md`, section 8.2, defines, ends the run with exit status 2, a message on stderr and nothing on stdout, whatever the licence file contains.
