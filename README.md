# End-to-End Job Market Analytics Platform

An application that collects job postings, transforms and stores them in a
SQLite database, and presents job-market insights through a web dashboard,
FastAPI endpoints, and a chatbot.

## Problem

Job seekers need a clearer way to compare job postings and understand which
skills, salaries, work modes, and locations are in demand. This project turns
job-posting data into searchable market insights and career-planning tools.

## Architecture

```mermaid
flowchart LR
    A[Remotive and Jobicy APIs] --> B[ETL: collect and transform]
    B --> C[(SQLite Database)]
    C --> D[FastAPI Backend]
    D --> E[Web Dashboard]
    D --> F[Job-Market Chatbot]
```

The pipeline can also generate synthetic demonstration postings. The API runs
an ingestion pass at startup and starts a periodic scheduler.

## Features

- ETL pipeline to collect, clean, standardize, and store job postings and
  extracted skills
- Analytics for skill demand, salary, work mode, and hiring locations
- Interactive dashboard with job search, category and work-mode filters, and
  charts
- Resume skill matching and a career learning plan
- Add-on tools for skill-gap analysis, salary prediction, skill-demand trends,
  fresher insights, and city opportunities
- Chatbot for job-market questions and a separate extras chat with read-only
  SQL and learning-roadmap features
- CSV export for Power BI

## Tech Stack

Python, SQLite, FastAPI, HTML, CSS, JavaScript, Chart.js, Pandas,
scikit-learn, statsmodels, and pytest.

## Results

The local database snapshot (`data/job_market.db`) contains **2,217
job postings** across Remotive, Jobicy, and generated demonstration data.
Counts can change when the ETL pipeline runs.

Top skills in this snapshot, counted by postings:

| Skill | Postings |
|---|---:|
| Agile | 1,480 |
| Python | 1,044 |
| Docker | 732 |
| SQL | 597 |
| AWS | 580 |

![Job Market Analytics dashboard](docs/extras/images/dashboard.png)

More screenshots and details are available in the
[extras guide](docs/extras/README.md).

## Project Structure

- `etl/` - job collectors, transformation, pipeline, and scheduler
- `database/` - SQLite schema and database manager
- `api/` - FastAPI application and feature routers
- `backend/` - analytics services and feature modules
- `dashboard/` - dashboard UI and extras pages
- `chatbot/` - job-market chatbot and extras chat modules
- `data/` - local SQLite database and ETL input/output folders
- `docs/` - documentation and screenshots
- `tests/` - platform and extras tests
- `notebooks/` - exploratory analysis

## How to Run

### Prerequisites

- Python 3.11 or newer
- Git
- Internet access for installing dependencies and collecting live postings

### Get the project

```powershell
git clone https://github.com/Wincyveronika-21/end-to-end-job-market-analytics-platform.git
cd end-to-end-job-market-analytics-platform
```

### Install

From the project root, create and activate a virtual environment, then install
the dependencies:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install -r requirements-extras.txt
```

### Run the ETL pipeline

```powershell
python -m etl.pipeline
```

### Start the API and dashboard

```powershell
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000
```

The dashboard is served by the API; no separate dashboard command is needed.
Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) for the main dashboard,
[/static/extras/index.html](http://127.0.0.1:8000/static/extras/index.html)
for the extras, or [/docs](http://127.0.0.1:8000/docs) for the API
documentation. Stop the server with `Ctrl+C`.

## Tests

Run the platform and extras tests from the project root:

```powershell
python -m pytest -q tests/extras tests/test_platform.py
```

## Future Improvements

- Schedule and monitor data-quality checks
- Add more job data sources
- Expand automated tests and deployment options

## Author

Wincy Veronika J | [GitHub](https://github.com/Wincyveronika-2)
