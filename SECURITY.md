# Security policy

## Scope

This repository is a **fictional teaching sample**. It contains no production code, no deployed
service, and no real credentials. There is nothing here to compromise.

## Reporting a problem

If you find a security-relevant defect in the sample workflows, open a
[GitHub issue](https://github.com/timothywarner-org/contoso-actions-2026/issues) describing it.
Because nothing here is deployed, public disclosure carries no operational risk.

Please report anything in these categories, since a bad pattern in a teaching sample propagates:

- A third-party action referenced by tag or branch instead of a full commit SHA
- Untrusted event data substituted directly into a `run:` block instead of passed through `env:`
- A permission granted more broadly than the job needs
- Any credential, token, or identifier that looks real

## What is deliberately not here

`id-token: write` is declared on the `deploy` job and never used. That is intentional and is the
point of the lesson: the permission authorizes requesting an OIDC token, and nothing more. No cloud
trust relationship exists for this repository.
