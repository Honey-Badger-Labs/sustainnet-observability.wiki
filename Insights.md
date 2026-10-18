# Insights (as of 18 Oct 2026)

| | |
|---|---|
| Open PRs | 1: [#7](https://github.com/Honey-Badger-Labs/sustainnet-observability/pull/7) add CODEOWNERS (opened 18 Jan 2026) |
| Open issues | 0 |
| Last commit | 28 Feb 2026 |
| Dependabot | Security updates on, 0 open alerts |
| Secret scanning | On, with push protection |

## Reuse ideas
- The **raw data → compute script → JSON → static page** pattern is already reused by the private show dashboard.

## Risks
- **Stale public numbers:** the dashboard shows the last good deploy while the data feed is off. If revived, re-enable the two metric jobs and fix CI first.
- Node 18 in CI is end-of-life.
- Several `shared/` folders are placeholders, so the README describes more than the repo contains.
