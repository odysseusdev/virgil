---
description: use of the changesets tool for versioning, changelog generation, and releases on publishable TypeScript packages; applies whenever authoring or maintaining a publishable or versioned TypeScript package, web or CLI, that ships discrete releases.
---

# changesets

use changesets for version bumps, changelog generation, and release coordination on any publishable TypeScript package.

## when-to-use

- use changesets over alternatives (semantic-release, manual versioning) for version bumps, changelog generation, and release coordination
- apply to any publishable or versioned TypeScript package, web or CLI, that ships discrete releases
- skip for continuously-deployed applications with no discrete release step

## automation

- use the `changesets/action` GitHub Action to automate the release flow instead of running `version`/`publish` locally
- trigger the action on push to the main branch; it opens or updates a "Version Packages" pull request whenever unreleased changesets exist on that branch
- let the action run the publish step automatically once the "Version Packages" pull request is merged
- verify npm's current recommended registry-auth mechanism for the publish step at implementation time via websearch rather than assuming a fixed token/secret setup; npm's auth model for automated publishing changes over time (classic long-lived `NPM_TOKEN` secrets are deprecated as of this writing, with npm pushing OIDC-based "trusted publishing" as the modern replacement — confirm what's current before wiring up the action)
