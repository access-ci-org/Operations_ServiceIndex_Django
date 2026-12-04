ACCESS Operations (CONECT) Service Index Django Interface

### Deployed using Ansible found in: [github.com/access-ci-org/Operations_ServiceIndex_Infrastructure/tree/main/ansible](https://github.com/access-ci-org/Operations_ServiceIndex_Infrastructure/tree/main/ansible)

Currently using:
- uv
- Python 3.12
- Django 5.2

### GitHub Workflows information on actions, permissions, etc, is found at [.github/workflows/README.md](.github/workflows/README.md)

## Secrets

The encrypted values in `Operations_ServiceIndex_Infrastructure/ansible/passwords.yml` are also stored in AWS Secrets Manager. Github Secrets are documehted in `.github/workflows/README.md`.

There was formerly a [provision](https://github.com/access-ci-org/Operations_ServiceIndex_Django/commit/892495df8e9447132659f5c865f704302ab4ec84) directory in this repo that has since been made obsolete with the creation of the uv based local development environments (2025/26). This linked commit link (from November 28, 2022) contains an updated README, but marks a point in time to that now obsolete local development code.
