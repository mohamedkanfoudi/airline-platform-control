# Security and Privacy Plan

- Never commit secrets, personal access tokens, connection strings or private keys.
- Use local environment variables and ignored `.env` files for development.
- Use managed identity/service principals or secret stores for cloud execution after design approval.
- Enforce least privilege and separate Dev/Test/Prod identities.
- Demonstrate tenant-level isolation with negative tests.
- Classify data and define retention/deletion policies.
- Audit privileged access and sensitive-data reads where supported.
- Scan commits and CI artifacts for secrets.
- Public project repository must contain only synthetic or appropriately licensed public data samples.
- Treat operational records as synthetic; do not introduce real passenger PII.
