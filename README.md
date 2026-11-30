# patchwave-renovate-config

A [Renovate](https://docs.renovatebot.com/) preset for repositories that use [PatchWave](https://patchwave.ai).

## Usage

Add the preset to the end of the `extends` list in your Renovate config, so that it overrides the presets before it:

```json
{
  "extends": ["config:recommended", "github>contextbridge/patchwave-renovate-config"]
}
```

## Settings

| Option | Value | Reason |
| ------ | ----- | ------ |
| [`commitBodyTable`](https://docs.renovatebot.com/configuration-options/#commitbodytable) | `true` | Renovate lists each updated package with its old and new version in the commit message. PatchWave reads the updates of a pull request from that table. |
| [`gitIgnoredAuthors`](https://docs.renovatebot.com/configuration-options/#gitignoredauthors) | PatchWave's commit email | Renovate keeps updating a pull request after PatchWave pushes to it. |
| [`rebaseWhen`](https://docs.renovatebot.com/configuration-options/#rebasewhen) | `conflicted` | Renovate doesn't rebase a branch just because it is behind. Those rebases remove PatchWave's commits. |
| [`automerge`](https://docs.renovatebot.com/configuration-options/#automerge) | `false` | PatchWave decides when to merge. |

Renovate adds the table the next time it rewrites a branch. For an open pull request, tick the rebase checkbox in the pull request body to get the table sooner. This removes any commits that other authors pushed to the branch.

## Your own settings

### Ignored authors

Renovate doesn't combine `gitIgnoredAuthors` lists. If you set your own, include PatchWave's email:

```json
{
  "gitIgnoredAuthors": ["288340492+patchwave[bot]@users.noreply.github.com", "other-bot@example.com"]
}
```

If you self-host Renovate, this preset also replaces the `gitIgnoredAuthors` list in your global config. Add those emails to your repository's list too.

### Automerge

The preset turns automerge off with a package rule, so a top-level `"automerge": true` has no effect. Your own package rules and `vulnerabilityAlerts.automerge` can turn it back on. Remove those settings if you want PatchWave to decide when to merge.

Renovate support for PatchWave is in private beta. Contact us at support@patchwave.ai to sign up!
