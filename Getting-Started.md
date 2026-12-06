## Prerequisites

Node.js 26, Docker Desktop, and [gitleaks](https://github.com/gitleaks/gitleaks) for the pre-commit hook.

## Run offline (no AWS)

```bash
make install    # install workspace packages
make env        # create .env with a random ADMIN_TOKEN
make up-no-aws  # start on a labelled, scripted mock model
make open       # http://actwise.localhost
```

## Run on Amazon Bedrock

1. Create an IAM user with [`infra/iam/actwise-demo-policy.json`](https://github.com/yogeshsalunke15/when-the-ai-can-act/blob/main/infra/iam/actwise-demo-policy.json) (replace `ACCOUNT_ID`) and one access key.
2. Copy `.env.aws.example` to `.env.aws`, add the key, `chmod 600 .env.aws`. It is git-ignored and kept out of images.
3. `make guardrail` (or create it from `infra/guardrails/`) and put its ID in `.env`.
4. `make check-aws`, then `make up`.

## Commands

| Command | Purpose |
|---|---|
| `make check` | Format, lint, type checks and 100 tests (what CI runs) |
| `make test` | Unit, integration and scenario tests, no AWS needed |
| `make eval` | Live evaluation on Bedrock, 10 runs per case |
| `make reset` | Reset conversations, approvals, audit, ledger |
| `make down` / `make logs` | Stop / follow both services |

## Safety

Local only (`127.0.0.1`), synthetic data, simulated payments. The vulnerable configuration is refused unless `ALLOW_VULNERABLE_MODE` is set, and always labelled in the UI. To remove the AWS resources afterwards: [`docs/aws-cleanup.md`](https://github.com/yogeshsalunke15/when-the-ai-can-act/blob/main/docs/aws-cleanup.md).
