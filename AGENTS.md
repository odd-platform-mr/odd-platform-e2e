# AGENTS.md

`odd-platform-e2e` is one repository of the ODD Platform multi-repository workspace split from opendatadiscovery/odd-platform; [README.md](README.md) says what it holds.

- Build and test: `npm ci && npm run lint:ci && npm run format:check && npm run build`.
- Sibling repositories live next to this one (`../<name>`): `odd-platform-deployment`, `odd-platform-contract`, `odd-platform-ui`, `odd-platform-api`. A change to the API contract (`odd-platform-contract/odd-platform-specification/openapi.yaml`) affects both the backend and the UI; build both.
