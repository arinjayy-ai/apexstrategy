# ApexStrategy

**An independent Formula 1 race strategy intelligence platform.**

ApexStrategy is a motorsport analytics project designed to help fans, student analysts, and sim-racing strategists explore historical race situations, forecast lap-time behaviour, and compare alternative pit-stop strategies.

## Problem

Race strategy depends on interacting variables such as tyre age, lap pace, pit-lane time loss, track conditions, and uncertainty. ApexStrategy aims to make these trade-offs easier to explore through an interactive, data-driven application.

## Planned features

- Historical Formula 1 race exploration and lap-by-lap replay
- Lap-time forecasting with measurable baseline comparisons
- Tyre-stint visualisation and pit-stop strategy simulation
- What-if scenario analysis with explicit assumptions
- Prediction uncertainty and model evaluation reports
- A deployed web application with automated testing and monitoring

## Technology

- Data and ML: Python, Pandas, NumPy, scikit-learn
- Backend: FastAPI, Pydantic
- Database: PostgreSQL
- Frontend: Next.js, React, TypeScript
- Testing and deployment: pytest, Playwright, Docker, GitHub Actions

## Development status

Status: Initial planning and data exploration.

The project will begin with historical data and reproducible model evaluation. Live-session features will be considered after the core product is validated and data-provider permissions are confirmed.

## Engineering principles

- Evaluate models on held-out races.
- Prevent future-information leakage.
- Make assumptions and limitations visible.
- Keep data ingestion reproducible and validated.
- Test critical workflows before deployment.
- Measure real user feedback and application reliability.

## Disclaimer

ApexStrategy is an independent educational and analytics project. It is not affiliated with, endorsed by, or an official product of Formula 1 or any racing team.

## Roadmap

1. Data exploration and ingestion
2. Baseline forecasting and evaluation
3. Strategy simulation engine
4. Historical replay interface
5. Public deployment and user testing
6. Reliability improvements and documentation

## License and data

The code license and third-party data usage conditions will be documented before the public release. Data remains subject to its respective provider's terms.
