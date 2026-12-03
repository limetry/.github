# Limetry

Action governance for AI agents and CI — evaluate privilege **before** secrets, deploys, and tools run.

| | |
| --- | --- |
| Product | [limetry.org](https://limetry.org) |
| Contact | [limetry.org/contact](https://limetry.org/contact) · hello@limetry.org |
| Privacy | [limetry.org/privacy](https://limetry.org/privacy) |

## Start here

- **[`limetry/limetry`](https://github.com/limetry/limetry)** — open-source Limetry monorepo (SDK, CLI, server, policies)
- **[`limetry/limetry-ci`](https://github.com/limetry/limetry-ci)** — [GitHub Marketplace Action](https://github.com/marketplace/actions/limetry-ci-privilege-gate): gate CI privilege & deploy intents

```yaml
- uses: limetry/limetry-ci@v1
  with:
    limetry_api_key: ${{ secrets.LIMETRY_API_KEY }}
    policy_id: ${{ vars.LIMETRY_CI_POLICY_ID }}
    action_type: deploy
    require_trusted: "true"
```

## Packages

Published from the monorepo: `@limetry/sdk`, `@limetry/ci`, `@limetry/cli`, and related packages on [npm](https://www.npmjs.com/org/limetry).
