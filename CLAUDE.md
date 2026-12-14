# renovate-config

Shared Renovate presets for Citizens Advice. Public repo.

- `default.json` is the preset, consumed by other repos via `"extends": ["github>citizensadvice/renovate-config"]`.
- Validate locally: `npx --yes --package renovate -- renovate-config-validator --strict default.json`
- `main` is protected: changes go through a PR, need CODEOWNERS approval (`@citizensadvice/software-engineering`) and a passing `Validate Renovate config` check.
- Changes affect every repo that extends this preset, so keep them conservative.
