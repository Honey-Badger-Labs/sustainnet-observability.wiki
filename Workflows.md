# Workflows and schedules

Times in SAST (UTC+2).

| Workflow | File | Runs | State |
|---|---|---|---|
| Deploy Dashboard to GitHub Pages | `deploy-pages.yml` | Push to `main`/`development` touching `docs/**`, manual | Active; last run failed 27 Jun 2026 |
| Development CI | `development-ci.yml` | PRs and pushes to `development` (Node 18) | Active; last run failed 27 Jun 2026 |
| Generate DORA Metrics | `dora-metrics.yml` | **Daily 05:00 SAST** (`0 3 * * *` UTC), manual, script changes | Disabled by GitHub (inactivity) |
| Testing Metrics | `testing-metrics.yml` | **Daily 04:00 SAST** (`0 2 * * *` UTC), manual | Disabled by GitHub (inactivity) |
| Deploy infrastructure / Production deploy | `*.yml.disabled` | Never | Renamed to disable |
