# agent-platform-git-fixture

Disposable **target** repository for [Agent Platform](https://github.com/firstfunus/AgentPlatform) Git Plugin tests.

- Safe to clone, commit on copies, push test branches, and open throwaway PRs.
- Not a product codebase. Expect force-pushes and history rewrites on `main` during plugin development.
- Do **not** use AgentPlatform itself as the Git Plugin mutation target.

## Intended use

The Git Plugin prepares an **isolated working copy** of this repository (or another configured source), runs scoped operations there, and returns structured results. This repo is only the source identity for those experiments.

## Seed content

`fixture-marker.txt` exists so readiness / status / commit demos have a stable path to touch.
