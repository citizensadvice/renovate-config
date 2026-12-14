# Citizens Advice Renovate config

Shared [Renovate](https://docs.renovatebot.com/) defaults for Citizens Advice repositories. The goal is to reduce the overhead of managing dependencies: low-risk updates are bundled together, risky ones get their own PR, and nothing is adopted until it has had a few days to settle.

## Using the preset

1. Ask for the Renovate GitHub app to be granted access to your repository (it is installed on the organisation, but access is granted per repository).
2. Enable Dependabot alerts in the repository's security settings. Renovate reads GitHub's vulnerability alerts to raise security updates, and without them security updates won't be raised.
3. Add a `.github/renovate.json` to your repository and merge it to the default branch:

   ```json
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["github>citizensadvice/renovate-config"]
   }
   ```

Because the repository already has a Renovate config, Renovate skips its onboarding PR and starts raising update PRs on its next run. Repository-specific settings can be added alongside `extends` in the same file.

## What the rules do

These rules live in [`default.json`](default.json).

| Rule | Effect |
| --- | --- |
| Timezone | Schedules are evaluated in `Europe/London`. |
| Release cooldown | Every update waits until the release is at least 3 days old (`minimumReleaseAge`), so releases which are yanked for being broken are less likely to reach us, as well as letting a release stabilise and minimise the risk of supply chain poisoning attacks. |
| Security updates | Security updates always trump the cooldown: they skip the 3 day wait, are never grouped, and are raised immediately. This is Renovate's default `vulnerabilityAlerts` behaviour, which this preset deliberately does not override. It relies on GitHub vulnerability alerts being enabled on the repository. |
| GitHub Actions digest pinning | Actions are pinned to a commit digest (via `helpers:pinGitHubActionDigests`) rather than a mutable tag. Renovate keeps the digest and the version comment up to date. |
| `dev tools` group | Minor, patch, pin and digest updates to GitHub Actions are bundled into a single `dev tools` PR. |
| Major updates | Major updates are not grouped, so each one gets its own PR. |

Automerge is not enabled by this preset.

## Contributing

- Changes to `main` go through a pull request. It needs an approval from a code owner (`@citizensadvice/software-engineering`) and a passing `Validate Renovate config` check.
- Every repository that extends this preset is affected by a change, so keep changes conservative and explain the reasoning in the PR.
- Validate locally before pushing:

  ```sh
  npx --yes --package renovate -- renovate-config-validator --strict default.json .github/renovate.json
  ```

- Update the table above in the same PR as any rule change.

## Licence

Apache 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).
