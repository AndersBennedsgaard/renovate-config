# Renovate Configuration

Shared default configuration for [Renovate](https://docs.renovatebot.com/) across my GitHub repositories.

The `default.json` preset provides common dependency update settings, including support for Nix flakes and Python projects using uv.

Repositories can extend this configuration with:

```json
{
  "extends": ["github>AndersBennedsgaard/renovate-config"]
}
```
