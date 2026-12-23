# Contributing to Real-Time-Recommendation-Engine

Create a focused branch from main. Use a clean Python environment and synthetic fixtures. Avoid committing local environments, API keys, private datasets or generated databases.

## Checks

Install the development dependencies from pyproject.toml and run python -m pytest -q. For ranking changes report the dataset version, chronological split, candidate pool and held-out Recall@10 and NDCG@10. Report vector latency separately from full API latency.

## Pull request

Explain the user-visible change, reproduction steps and test results. Flag changes to data handling and external services. Identify the source and license of any reused code and preserve required notices. See [security reporting](SECURITY.md) for sensitive issues.
