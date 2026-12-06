# Job Market Analytics Platform

An end-to-end job-market analytics application that collects job postings, extracts in-demand skills, analyzes salary and location trends, and presents insights through an interactive dashboard and career tools.

## Preview

![Job Market Analytics dashboard](docs/extras/images/dashboard.png)

Additional feature captures are in [`docs/extras/images`](docs/extras/images/), including skill-gap analysis, salary prediction, and city opportunities.

## What it does

- Ingests job postings from Remotive and Jobicy, with synthetic records available for local demos.
- Explores job volume, salary, work mode, locations, and skill demand in a dashboard.
- Searches and filters listings by role, skill, company, and work mode.
- Provides resume-to-job skill matching, career plans, salary prediction, demand trends, city insights, and a read-only SQL chat.
- Stores data locally in SQLite and supports CSV export.

## Tech stack

- **Backend:** Python 3.11+, FastAPI, Uvicorn
- **Data and ML:** SQLite, SQL, Pandas, scikit-learn, statsmodels (Prophet optional)
- **Frontend:** HTML, CSS, JavaScript, Chart.js, Plotly
- **Tests:** pytest

## Run locally

1. Install Git and Python 3.11 or newer.
2. Clone the project and create a virtual environment:

   ```bash
   git clone https://github.com/Wincyveronika-21/end-to-end-job-market-analytics-platform.git
   cd end-to-end-job-market-analytics-platform
   python -m venv .venv
   ```

   Activate it with `source .venv/bin/activate` on macOS/Linux, or `\.venv\Scripts\Activate.ps1` in Windows PowerShell.

3. Install dependencies and start the application:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt -r requirements-extras.txt
   python -m uvicorn api.main:app --host 127.0.0.1 --port 8000
   ```

4. Open the [dashboard](http://127.0.0.1:8000/), [extras workspace](http://127.0.0.1:8000/static/extras/index.html), or [API docs](http://127.0.0.1:8000/docs).

## Results and verification

- **9 platform-level test cases** are defined in `tests/test_platform.py`, covering ETL, metrics, analytics, chatbot responses, resume matching, career plans, and PDF extraction.
- The ETL test requests **20 synthetic postings** for a reproducible local-data path.
- The repository includes screenshots of the dashboard and several feature outputs. Model quality, prediction error, and production-scale throughput are not reported, so no accuracy or performance claim is made here.

Run the platform and extras tests from the project root:

```bash
python -m pytest -q tests/extras tests/test_platform.py
```

## Project layout

```text
api/                 FastAPI application and routers
backend/             Analytics services and feature implementations
chatbot/             Job-market assistants
dashboard/           Dashboard pages
 data/                ETL data and local database
etl/                 Collectors, transformations, and scheduler
docs/                Guides and screenshots
tests/               Platform and feature tests
```

See [`docs/extras/README.md`](docs/extras/README.md) for feature details and additional previews.
