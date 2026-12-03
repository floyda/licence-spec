# Acceptance criteria

Each criterion stands alone: you can tell whether software meets it from its own wording and `SPEC.md`. Numbers never change. A criterion that stops applying stays listed, marked "Retired".

"The verifier" is `licence-verify`, "the issuer" is `licence-issue`, and "the service" is `licence-signd` (`SPEC.md`, section 8).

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

For any input file, the verifier prints one JSON result and exits with status 0 or 1 within 1 second. It never ends with an unhandled error.

## AC-09: Earlier versions

Every licence file valid under an earlier format version is still valid under the current verifier, with the same active entitlements.

## AC-10: Clock rollback

A `--now` earlier than the last time seen is rejected as `CLOCK_ROLLBACK`. A run with no `--now` is rejected as `NO_CLOCK`.

## AC-11: Same request, same licence

Issuing the same request twice with the same signer key gives byte-identical licence files, from the issuer and from the service. Requests that differ only in the order of their entitlements count as the same request.

## AC-12: Every rejection has a reason

Every rejection and every refusal carries exactly one reason code from `SPEC.md`, section 7, and it is the code of the first failing check in the order `SPEC.md` gives.

## AC-13: No private key in the issuer

The issuer and the service hold no private key and contain no signing code. Every signature they output came from the signer command, over exactly the signing input in that output.

## AC-14: One algorithm

The verifier accepts only `alg` `Ed25519` with `typ` `licence+jws`. Any other value, including `none` and `EdDSA`, is rejected as `BAD_ALG`.

## AC-15: Size limit

A licence file over 65536 bytes is rejected as `TOO_LARGE` without being parsed.

## AC-16: Exact bytes

For a given request and signer key, the issuer's output is byte for byte the licence file that `SPEC.md`, section 6.3, describes, including the licence ID and the canonical header and payload.

## AC-17: Strict about the unknown

A licence with an unknown format version is rejected as `UNSUPPORTED_VERSION`. A licence of a known version with a member that `SPEC.md` does not list is rejected as `MALFORMED`.

## AC-18: Invalid requests refused

The issuer and the service refuse a request that breaks `SPEC.md`, section 6.2, with the code of the first failing check: `MALFORMED_REQUEST`, `BAD_VALUE`, `BAD_WINDOW`, `TOO_MANY_ENTITLEMENTS` or `DUPLICATE_ENTITLEMENT`.

## AC-19: Service errors

The service answers a missing or wrong bearer token with status 401 and code `UNAUTHORIZED`, a refused request with status 400 and its issuer code, and a signer failure with status 502 and `SIGNER_FAILED`, each as the JSON error object `SPEC.md` describes.

## AC-20: Concurrent issuing

Concurrent identical requests to the service all get the same licence. Concurrent different requests each get their own correct licence.

## AC-21: Last time seen

The last time seen moves forward only when a licence is valid, and never moves backward. A rejected licence never changes the state file.

## AC-22: Vetted cryptography

The verifier checks Ed25519 signatures with the `cryptography` library and contains no hand-written cryptography.

## AC-23: Strict encoding

The verifier rejects as `MALFORMED`: base64url with padding or characters outside its alphabet; duplicate JSON member names; times or versions that are not plain integers; entitlements not sorted by name; and any byte outside the compact JWS, including a trailing newline.

This follows the check order in `SPEC.md`, section 5.2. A defect in the payload is reached only when the signature is valid; with an invalid signature the result is `BAD_SIGNATURE`.
