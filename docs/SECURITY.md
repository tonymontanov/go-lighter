# Security: go-lighter

- Key handling lives in [internal/signing](../internal/signing/); signing material and private keys never appear in public files, fixtures, logs, examples or reports.
- Transaction vectors and signing tests use deterministic fixtures and synthetic keys. Never copy real account data into the repository.
- Use local fixtures; never contact live services from routine tests. `make smoke` reaches the live API and `make vectors` rewrites fixtures; both require explicit authorization. Publication, tagging, committing and pushing require separate authorization.
- Follow [docs/DEPLOY.md](DEPLOY.md) for deployment notes; deploying is an operator decision.
- Report suspected leaks or vulnerabilities to the repository operator; do not disclose them outside the private workspace.
