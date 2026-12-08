# licence-spec

> This is the specification of the worked example for airlock: the one written contract that two programs, [licence-issuer](https://github.com/floyda/licence-issuer) and [licence-verifier](https://github.com/floyda/licence-verifier), were built to. The specification was written by a person, with a model's help; the programs were written by models alone. It is part of the worked example for [airlock](https://github.com/floyda/airlock), a software factory on one Mac in which a model codes each ticket in a sandbox and tests it never sees decide whether the work passes. The record of how it was built, with every run and figure, is in [airlock-lab](https://github.com/floyda/airlock-lab).

The specification for signed device licences.

- `SPEC.md`: the licence file format, the rules, and the command-line test entry points.
- `ACS.md`: the acceptance criteria. Each one stands alone.
- `api/openapi.yaml`: the HTTP API of the issuing service.

Where the files disagree, `SPEC.md` wins.
