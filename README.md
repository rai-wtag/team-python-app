# team-python-app (demo)

Demo repository for the DefectDojo two-team pilot. **Not a real application**: the manifests use
deliberately old library versions so Trivy and Renovate have something to report.

| Folder | Manifest | What it pretends to be |
|---|---|---|
| `api/` | `requirements.txt` | public REST API (Django) |
| `etl/` | `pyproject.toml` + `poetry.lock` | nightly ETL with pandas |
| `dashboard/` | `Pipfile` + `Pipfile.lock` | Flask dashboard |
| `connector/` | `pom.xml` | Kafka connector feeding the ETL |
| `docs/` | `Gemfile` + `Gemfile.lock` | Jekyll documentation site |
| `web/` | `package.json` + `package-lock.json` | web frontend and API proxy |

`.github/workflows/security-scan.yml` sends the results to DefectDojo (Organization `team-python`,
Asset `team-python-app`) as three engagements: **Inventory** (every package, no SLA), **Trivy**
(vulnerabilities) and **Renovate** (available updates; dry run, never opens PRs).
