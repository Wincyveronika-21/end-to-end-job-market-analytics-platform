# Job Market Analytics Platform

An end-to-end job-market analytics application that collects job postings, extracts in-demand skills, analyzes salary and location trends, and presents insights through an interactive dashboard and career tools.

## Preview

![Job Market Analytics dashboard](docs/extras/images/dashboard.png)

## Features

- Live analytics for job volume, salary, work mode, cities, and skill demand.
- Search and filter job postings by role, skill, company, and work mode.
- Resume-to-job matching and career plans based on skill gaps.
- Extras for salary prediction, demand forecasts, fresher insights, city opportunities, and a read-only SQL chat.
- ETL ingestion from Remotive and Jobicy, SQLite storage, synthetic demo postings, and CSV export.

## Tech stack

- **Backend:** Python 3.11+, FastAPI, Uvicorn
- **Data:** SQLite, SQL, Pandas, scikit-learn, statsmodels (Prophet optional)
- **Frontend:** HTML, CSS, JavaScript, Chart.js, Plotly
- **Tests:** pytest

## Run locally

1. Install Git and Python 3.11 or newer.
2. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/Wincyveronika-21/end-to-end-job-market-analytics-platform.git
   cd end-to-end-job-market-analytics-platform
   ```

3. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # macOS/Linux
   source .venv/bin/activate
   # Windows PowerShell: .\.venv\Scripts\Activate.ps1
   ```

4. Install dependencies and start the API:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt -r requirements-extras.txt
   python -m uvicorn api.main:app --host 127.0.0.1 --port 8000
   ```

5. Open [the dashboard](http://127.0.0.1:8000/), [the extras workspace](http://127.0.0.1:8000/static/extras/index.html), or [the API docs](http://127.0.0.1:8000/docs). The app initializes its local database at `data/job_market.db` and attempts an ingestion pass on startup.

## Results

The running app presents job and salary trends, skills demand, locations, and work-mode analytics; the extras workspace adds career-planning and prediction tools. Run the existing platform and extras tests with:

```bash
python -m pytest -q tests/extras tests/test_platform.py
```

Screenshots of the dashboard and feature results are in [`docs/extras/images`](docs/extras/images/); see the [extras guide](docs/extras/README.md) for additional previews and details.

## Project layout

```text
api/                 FastAPI application and routers
backend/             Analytics services and extras
chatbot/             Job-market assistants
dashboard/           Dashboard and extras pages
data/                ETL data and local database
etl/                 Collectors, transformations, and scheduler
docs/                Guides and screenshots
tests/               Platform and feature tests
```
