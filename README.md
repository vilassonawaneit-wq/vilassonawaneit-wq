# SailPoint ISC | Application Onboarding at Scale

**Identity Security Cloud / IdentityNow · Account Aggregation · Identity Correlation · Access Governance**

An independent, offline Python demonstration of application onboarding concepts using synthetic account data. JDBC, SCIM and delimited file sources are represented as JSON fixtures; no live SailPoint tenant or connector is used.

## Architecture

![Onboarding architecture](docs/architecture.png)

## Features

- Validate required account attributes and detect duplicate source accounts.
- Correlate accounts to identities using employee IDs.
- Map known entitlements to sample access profiles.
- Flag unmatched accounts, invalid schemas and unknown entitlements for review.
- Produce a structured JSON onboarding report.

## Run locally

Requires Python 3.9+; standard library only.

```bash
python demo.py
python -m unittest -v
```

## Sample results

| Outcome | Count |
|---|---:|
| Correlated | 3 |
| Duplicate | 1 |
| Uncorrelated | 1 |
| Invalid schema | 1 |
| Unknown entitlement | 1 |

See [sample data](data/sample.json), [expected output](data/expected-output.json), [test report](docs/test-results.txt) and [implementation notes](docs/implementation-notes.md).

## Scope and limitations

This is a small synthetic proof of concept, not a load or scalability benchmark. It does not provision accounts, call APIs, perform actual connector aggregation, or deploy any configuration. Production use would require tenant-specific connector configuration, correlation validation, secure credential handling, pagination, retries, access approvals and testing.
