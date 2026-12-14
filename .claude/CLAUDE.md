# renovate-config

Shared Renovate presets for Citizens Advice. Public repo.

- `.github/renovate.json` makes this repo extend its own preset.
- `default.json` is the preset, consumed by other repos via `"extends": ["github>citizensadvice/renovate-config"]`.
- Validate locally: `npx --yes --package renovate -- renovate-config-validator --strict default.json .github/renovate.json`
- `main` is protected: changes go through a PR, need CODEOWNERS approval (`@citizensadvice/software-engineering`) and a passing `Validate Renovate config` check.
- Changes affect every repo that extends this preset, so keep them conservative.
- `README.md` documents what every rule in `default.json` does. Whenever you change `default.json` or `.github/renovate.json`, update the README's rules table in the same change, and before finishing check that the README description and the config still match (every rule described, nothing described that isn't configured).
- Security updates always trump the cooldown. This relies on Renovate's default `vulnerabilityAlerts` settings (`minimumReleaseAge: null`, no grouping), so never override `vulnerabilityAlerts` in a way that reintroduces a cooldown, grouping or schedule for security updates.
- Keep the usage and contributing sections of the README in step with reality (the validate command, the PR requirements and the layout above).
- PR descriptions: keep them short and focus on what changed functionally and why, not a file-by-file breakdown. Don't add a "CI passes" checkbox, since it's a hard requirement. Only mention testing that went beyond the normal checks, in a sentence (for example, "ran a script to confirm the schedule meets Renovate's rules"). Do include anything a reviewer must know or act on, such as follow-up steps or risks.
