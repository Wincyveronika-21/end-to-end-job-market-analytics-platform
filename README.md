# End-to-End Job Market Analytics Platform

An end-to-end job-market analytics application that collects job postings,
transforms and stores them in SQLite, and presents insights through an
interactive dashboard, FastAPI endpoints, and career tools.

## Problem

Job seekers need a clearer way to compare postings and understand which skills,
salaries, work modes, and locations are in demand. This project turns job
posting data into searchable market insights and career-planning tools.

## Architecture

```mermaid
flowchart LR
    A[Remotive and Jobicy APIs] --> B[ETL: collect and transform]
    B --> C[(SQLite Database)]
    C --> D[FastAPI Backend]
    D --> E[Web Dashboard]
    D --> F[Job-Market Chatbot]
```

The pipeline can also generate synthetic demonstration postings. The API
initializes the database, runs an ingestion pass at startup, and starts a
periodic scheduler.

## Features

- Ingests postings from Remotive and Jobicy, with synthetic records available
  for local demonstrations
- Analyzes job volume, skill demand, salary, work mode, and hiring locations
- Provides an interactive dashboard with job search, category and work-mode
  filters, and charts
- Matches resume skills to job requirements and creates career learning plans
- Includes skill-gap analysis, salary prediction, demand trends, fresher
  insights, and a city-opportunity map
- Provides job-market chat and an extras chat with read-only SQL and
  learning-roadmap features
- Exports data as CSV for Power BI

## Tech Stack

- **Backend:** Python 3.11+, FastAPI, Uvicorn
- **Data and machine learning:** SQLite, SQL, Pandas, scikit-learn,
  statsmodels
- **Frontend:** HTML, CSS, JavaScript, Chart.js, Plotly
- **Tests:** pytest

## Results

The local database snapshot contained **2,217 job postings** when measured.
That total comprised 31 Remotive postings, 706 Jobicy postings, and 1,480
generated demonstration postings. Counts can change when the ETL pipeline runs.

Top skills in that snapshot, counted by postings:

| Skill | Postings |
|---|---:|
| Agile | 1,480 |
| Python | 1,044 |
| Docker | 732 |
| SQL | 597 |
| AWS | 580 |

![Job Market Analytics dashboard](docs/extras/images/dashboard.png)

More feature screenshots are in [`docs/extras/images`](docs/extras/images/).
See the [extras guide](docs/extras/README.md) for feature details.

## Run Locally

### Prerequisites

- Git
- Python 3.11 or newer
- Internet access to install dependencies and collect live postings

### Clone and create a virtual environment

```powershell
git clone https://github.com/Wincyveronika-21/end-to-end-job-market-analytics-platform.git
cd end-to-end-job-market-analytics-platform
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux, create and activate the environment with:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Install dependencies

With the virtual environment active, run:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt -r requirements-extras.txt
```

### Run the ETL pipeline manually (optional)

```bash
python -m etl.pipeline
```

### Start the API and dashboard

```bash
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000
```

The API initializes the database and runs ingestion at startup, so a separate
ETL run is optional. The dashboard is served by the API; no separate dashboard
command is needed. Open the [dashboard](http://127.0.0.1:8000/),
[extras workspace](http://127.0.0.1:8000/static/extras/index.html), or
[API documentation](http://127.0.0.1:8000/docs). Stop the server with
`Ctrl+C`.

## Tests

The platform test module defines nine test functions. Run the platform and
extras tests from the project root:

```bash
python -m pytest -q tests/extras tests/test_platform.py
```

## Project Structure

```text
api/                 FastAPI application and feature routers
backend/             Analytics services and feature implementations
chatbot/             Job-market assistants
config/              Application and database configuration
dashboard/           Dashboard pages and extras
data/                ETL data and local database
database/            SQLite schema and database manager
docs/                Guides and screenshots
etl/                 Collectors, transformations, and scheduler
models/              Generated model artifacts
tests/               Platform and feature tests
utils/               Shared utilities
```

For Power BI connection and data-model guidance, see
[`docs/power_bi_guide.md`](docs/power_bi_guide.md).

## Author

Wincy Veronika J | [GitHub](https://github.com/Wincyveronika-2)
