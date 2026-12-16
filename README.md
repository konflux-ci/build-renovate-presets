# build-renovate-presets

Shared Renovate [preset](https://docs.renovatebot.com/key-concepts/presets) for repositories maintained
by the Konflux Build team.

Repositories onboarded to Konflux already use the
[Mintmaker default configuration](https://github.com/konflux-ci/mintmaker/blob/main/config/renovate/renovate.json).
This preset adds Build team rules on top of that.

> [!NOTE]
> Renovate comes with many built-in presets. Before creating a new `packageRule`, check the
> "Included Presets" section on the sidebar [here](https://docs.renovatebot.com).

## Usage

Add the preset to the `extends` array in the repository `renovate.json`:

```json
{
  "extends": ["github>konflux-ci/build-renovate-presets//default.jsonc"]
}
```

A [packageRule](https://docs.renovatebot.com/configuration-options/#packagerules) applies only when
it matches a dependency or dependency manager. Settings in the repository file override the preset,
because Renovate resolves `extends` first. See
[config precedence](https://docs.renovatebot.com/config-overview/#config-precedence) for more details.

```json
{
  "extends": ["github>konflux-ci/build-renovate-presets//default.jsonc"],
  "packageRules": [
    {
      "matchManagers": ["..."],
      "schedule": ["weekly"]
    }
  ]
}
```
