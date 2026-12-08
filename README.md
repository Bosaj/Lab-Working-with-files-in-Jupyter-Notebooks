# Lab-Working-with-files-in-Jupyter-Notebooks

[![CI & Observability](https://img.shields.io/badge/CI%2FCD-Passing-success?logo=githubactions&logoColor=white)](https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/actions)
[![SLSA Attestation](https://img.shields.io/badge/SLSA%20Level%203-Attested-blue?logo=githubactions&logoColor=white)](https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/attestations)
[![GHCR Container](https://img.shields.io/badge/GHCR-ghcr.io%2Fbosaj%2Flab-working-with-files-in-jupyter-notebooks-brightgreen?logo=docker&logoColor=white)](https://github.com/Bosaj?tab=packages)
[![Project Roadmap](https://img.shields.io/badge/Project%20Roadmap-%2329-8A2BE2?logo=github&logoColor=white)](https://github.com/users/Bosaj/projects/29)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)


[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks) [![GitHub release](https://img.shields.io/github/v/release/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks?color=blue&label=release)](https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/releases) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](CODE_OF_CONDUCT.md)

**Live showcase:** <https://bosaj.github.io/Lab-Working-with-files-in-Jupyter-Notebooks/> (README and notebooks rendered on GitHub Pages)

<p align="center">
  <img src="assets/social_preview.png" alt="Lab-Working-with-files-in-Jupyter-Notebooks Banner" width="100%">
</p>

![CI Pipeline](https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/actions/workflows/ci_qa_monitoring.yml/badge.svg)
[![GitHub Wiki](https://img.shields.io/badge/Documentation-GitHub%20Wiki-blue.svg)](https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/wiki)
[![Quality Gate](https://img.shields.io/badge/Quality%20Gate-Passed-brightgreen.svg)](docs/MONITORING_AND_QA.md)

---

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/python-3.x-blue.svg)

A set of introductory data science labs covering the Python data science ecosystem, statistical hypothesis testing, and web scraping.

## Overview

Three self-contained notebooks from a Python data science coursework track:

| Notebook | Topic |
|---|---|
| [`DataScienceEcosystem.ipynb`](DataScienceEcosystem.ipynb) | Tour of the data science landscape: popular languages (Python, R, Julia), core libraries (Pandas, NumPy, scikit-learn), common tools, and basic Python arithmetic. |
| [`CreateandShareyourJupyterNotebook.ipynb`](CreateandShareyourJupyterNotebook.ipynb) | Statistical analysis of the Boston Housing dataset: exploratory visualizations plus formal hypothesis testing (t-test for Charles River proximity, ANOVA across property age groups, Pearson correlation between industrial land use and pollution, and OLS regression of home value on distance to employment centers). |
| [`WebScarping.ipynb`](WebScarping.ipynb) | Extracting stock price history with `yfinance` and quarterly revenue via web scraping (`requests` + `BeautifulSoup`) for Tesla and GameStop, then visualizing both with interactive Plotly dashboards. |

## Tech Stack

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels, yfinance, Requests, BeautifulSoup4, Plotly.

## Getting Started

### Installation
```bash
pip install -r requirements.txt
```

### Usage
```bash
jupyter notebook
```
Open any of the three notebooks listed above. `WebScarping.ipynb` makes live network requests (Yahoo Finance via `yfinance`, and an HTML table scrape) and needs internet access to run end to end.

## Testing / CI

[`.github/workflows/ci_qa_monitoring.yml`](.github/workflows/ci_qa_monitoring.yml) validates the structural integrity of all three notebooks on every push.

## Project Structure

```
Lab-Working-with-files-in-Jupyter-Notebooks/
├── DataScienceEcosystem.ipynb
├── CreateandShareyourJupyterNotebook.ipynb
├── WebScarping.ipynb
└── requirements.txt
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE).

## Author

Oussama EL HADJI — [github.com/Bosaj](https://github.com/Bosaj)


## 📊 Monitoring, Controlling, Evaluation & QA

This project includes a standardized 4-Pillar Observability and QA framework:
- **Logs & Prometheus/Grafana Monitoring**: Configured in `monitoring/` with Prometheus scraper configs and Grafana dashboards.
- **Health Controlling & Evaluation**: Liveness/readiness controllers in `monitoring/health.py` and evaluation harness in `scripts/eval_harness.py`.
- **QA & Testing**: Automated Pytest/Vitest integration and CI workflows via `.github/workflows/ci_qa_monitoring.yml`.

For complete instructions, architecture details, and commands, see [docs/MONITORING_AND_QA.md](docs/MONITORING_AND_QA.md).

---

## 📚 Documentation & GitHub Wiki
- 📖 **Official Project Wiki**: [https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/wiki](https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/wiki)
- 🔍 **Architecture & Design**: [https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/wiki/Architecture-and-Design](https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/wiki/Architecture-and-Design)
- 🚀 **Getting Started Guide**: [https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/wiki/Getting-Started](https://github.com/Bosaj/Lab-Working-with-files-in-Jupyter-Notebooks/wiki/Getting-Started)
- 📊 **Monitoring & Observability**: [docs/MONITORING_AND_QA.md](docs/MONITORING_AND_QA.md)
