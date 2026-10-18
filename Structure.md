# Live URLs, structure and running it

| What | URL |
|---|---|
| Dashboard | https://honey-badger-labs.github.io/sustainnet-observability/ (built from `docs/`) |

## Structure
| Path | What it is |
|---|---|
| `docs/index.html`, `docs/data/` | The static dashboard and the JSON it reads |
| `docs/*.md` | [Elite Engineering Intelligence Stack](https://github.com/Honey-Badger-Labs/sustainnet-observability/blob/development/docs/ELITE-ENGINEERING-INTELLIGENCE-STACK.md) (6 layers: DORA, Flow, SPACE, Reliability, Value, Risk), [Executive Dashboard spec](https://github.com/Honey-Badger-Labs/sustainnet-observability/blob/development/docs/EXECUTIVE-DASHBOARD-SPECIFICATION.md), [Improvement priorities](https://github.com/Honey-Badger-Labs/sustainnet-observability/blob/development/docs/IMPROVEMENT-PRIORITIES.md), [Contributing](https://github.com/Honey-Badger-Labs/sustainnet-observability/blob/development/docs/CONTRIBUTING.md) |
| `shared/scripts/compute_dora.py`, `compute_testing.py` | Compute the metrics JSON from GitHub data |
| `shared/alerting`, `shared/dashboards`, `shared/iac` | Placeholders (README only) |
| `products/` | Per-product folders: aiwf, family-meal-planner, hraim, sn1ma-mcp, sustainnet-website, future-products, copilot-sessions |

## Run
The dashboard is a static page: serve `docs/` (for example `python3 -m http.server -d docs 8000`). The metric scripts are Python and run in the workflows below.

## Deploy
A push to `main` or `development` that touches `docs/**` (or a manual run) deploys Pages.
