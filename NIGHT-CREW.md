# Night Crew sandbox

This [owner-controlled sandbox](https://github.com/kittu181707/night-crew-highlightjs) is the maintenance target for [Night Crew](https://github.com/kittu181707/Night-Crew). Official releases remain with the upstream project. Its [upstream origin](https://github.com/highlightjs/highlight.js/tree/4ed8342069dee155ed066b29a761f03dba0977bb) is licensed under the [BSD-3-Clause LICENSE](LICENSE).

Only this fork's `main` may be targeted. Never open automatic upstream PRs or write to upstream.

Planned maintenance requires verified receipts, original tests and a passing [fork SonarQube gate](https://sonarcloud.io/summary/overall?id=kittu181707_night-crew-highlightjs) for the exact revision.

Use Node 24 in an environment isolated from secrets. Run these commands in order.

```sh
npm ci --ignore-scripts
npm run build
npm test
```

Timing tests require no overlapping scans or competing builds. Record performance failures and block merging. Never disable tests or relax budgets.

Tirion is the primary coding agent. Codex assists review and verification. Follow [AGENTS.md](AGENTS.md) guidance for `Assisted-by` trailers.
