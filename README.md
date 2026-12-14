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

### Raising the `dev tools` PR weekly

By default the `dev tools` PR is raised whenever updates are ready, so it can reappear often. To limit it to once a week, add a rule that matches the group by name and sets a schedule. Spread the load by picking a different window from other repositories, such as Monday morning (`before 12pm on monday`) or Monday afternoon (`after 12pm on monday`). Keep the window wide: Renovate only runs every few hours, so a narrow one can be missed entirely. Set `lockFileMaintenance.schedule` the same way if you want that moved too:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>citizensadvice/renovate-config"],
  "packageRules": [
    {
      "matchJsonata": ["groupName = \"dev tools\""],
      "schedule": ["before 12pm on monday"]
    }
  ]
}
```

This repository's [`.github/renovate.json`](.github/renovate.json) does this. The rule applies only to updates in the group, so major updates and `0.x` minors, which aren't grouped, are unaffected. Security updates ignore schedules. The group name must match the `dev tools` rule in `default.json`; if it is ever renamed, update the repositories that use this.

## What the rules do

These rules live in [`default.json`](default.json). Optional presets live in [`presets/`](presets).

| Rule | Effect |
| --- | --- |
| Timezone | Schedules are evaluated in `Europe/London`. |
| Best practices | Extends Renovate's [`config:best-practices`](https://docs.renovatebot.com/presets-config/#configbest-practices), which builds on `config:recommended` (Dependency Dashboard, monorepo grouping, semantic commit prefixes) and adds the pinning, config migration, npm cooldown and lockfile maintenance rules below. |
| Pinning | GitHub Actions and Docker images are pinned to a digest, and dev dependencies to an exact version, rather than a mutable tag or range. Renovate keeps the pins and version comments up to date. |
| Lockfile maintenance | Once a week (any time on Monday, `Europe/London`, a wide window so a Renovate run isn't missed) Renovate refreshes lockfiles, so transitive dependencies keep moving even when nothing direct has changed. Every repository using the default gets the same day, so a repository can spread the load by setting its own `lockFileMaintenance.schedule` next to `extends`. |
| Release cooldown | Every update waits until the release is at least 3 days old (`minimumReleaseAge`), so releases which are yanked for being broken are less likely to reach us, as well as letting a release stabilise and minimise the risk of supply chain poisoning attacks. For npm, the same age limit is also applied when the lockfile is refreshed. |
| Security updates | Security updates always trump the cooldown: they skip the 3 day wait, are never grouped, and are raised immediately. This is Renovate's default `vulnerabilityAlerts` behaviour, which this preset deliberately does not override. It relies on GitHub vulnerability alerts being enabled on the repository. |
| `dev tools` group | Minor, patch, pin and digest updates to GitHub Actions and npm `devDependencies` are bundled into a single `dev tools` PR. |
| Major and 0.x updates | Major updates are not grouped, so each one gets its own PR. The same goes for minor updates to semver `0.x` versions, where a minor release can contain breaking changes. Patch and digest updates to `0.x` versions are still grouped. |

## Optional presets

Automerge is off by default. Repositories opt in per group by adding the matching preset to `extends`:

| Preset | Effect |
| --- | --- |
| `github>citizensadvice/renovate-config//presets/automerge-dev-tools` | Automerges the `dev tools` group once checks pass. Uses Renovate's own automerge (`platformAutomerge` is off) so that it works with a branch-protection bypass for the Renovate app. Major updates are never automerged. Includes the automerge window below. |
| `github>citizensadvice/renovate-config//presets/automerge-window` | Included by every automerge preset. Merges only happen 9:30am to 4pm Monday to Thursday and 9:30am to 1pm on Friday, London time, and never on a blackout date. It limits only when Renovate merges, not when it raises or updates PRs, and takes effect when Renovate next runs inside the window. Generated file, do not edit by hand. |

Before opting in, make sure the repository has meaningful required status checks, because automerge relies on them. If the repository requires approving reviews, either leave automerge off, or add the Renovate app to the bypass list for the pull request requirement (in a ruleset, or in classic branch protection under "allow specified actors to bypass required pull requests").

### Blackout dates

Renovate schedules can't express exclusions, so the automerge window is generated. [`automerge-schedule/blackout-dates.json`](automerge-schedule/blackout-dates.json) lists the dates automerge must not run on: England and Wales bank holidays (from [gov.uk](https://www.gov.uk/bank-holidays.json)) and our change freezes. To add a freeze, add an entry with an inclusive `start` and `end` date and a reason, then regenerate:

```sh
node automerge-schedule/generate.mjs
```

Commit the updated `presets/automerge-window.json` with the data change. Dates in the past can be deleted from the list. CI fails if it is out of date. Windows are generated only for the years listed in `years`, so add the next year (and its bank holidays) before the year runs out. CI fails once the current year isn't covered, because automerge would otherwise have no valid windows.

## Contributing

- Changes to `main` go through a pull request. It needs an approval from a code owner (`@citizensadvice/software-engineering`) and a passing `Validate Renovate config` check.
- Every repository that extends this preset is affected by a change, so keep changes conservative and explain the reasoning in the PR.
- Validate locally before pushing:

  ```sh
  npm ci --strict-allow-scripts
  npm test
  ```

- Install scripts are blocked except for the ones approved in `allowScripts` in `package.json`. If the install fails because a package gained a new one (usually on a Renovate PR), review it, then run `npm install-scripts approve <package>` or `deny <package>` and commit the result.

- Update the tables above in the same PR as any rule change.
- Don't edit `presets/automerge-window.json` by hand; change `automerge-schedule/blackout-dates.json` and regenerate.

## Licence

Apache 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).
