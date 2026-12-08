# ClearSkies â€” Django Weather Forecast & Geo-Blog Platform

A full-stack **Django 5** web application that integrates the **OpenWeatherMap API** for real-time city weather forecasts (temperature and humidity dashboards) alongside a location-oriented community blog (`blog` app) and interactive data visualizations.

---

## How It Was Built & Architecture

- **Web Framework (`clearskies/`):** Built with **Django 5.0.4** using modular app separation:
  - `main/`: Handles city weather search queries, API calls to OpenWeatherMap via `requests` with retry resilience (`tenacity`), and dashboard rendering (`templates/main/index.html`, `static/js/main.js`).
  - `blog/`: Django models, views, and URL routing for location-based user blog posts and interaction, managed through Django's built-in admin and ORM.
- **Data Visualization:** Configured with **Plotly** (`5.21.0`) and **Chart.js** (`pyChart.JS`) for rendering weather metrics cleanly in the browser.

---

## Tech Stack

- **Backend:** Python 3.11, Django 5.0.4, SQLite (ORM)
- **External API & Resilience:** OpenWeatherMap API, `requests`, `tenacity`
- **Frontend & Charts:** HTML5, CSS3, JavaScript, Plotly, Chart.js

---

## Running Locally

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Navigate to the Django project root
cd clearskies

# 3. Apply database migrations and create an admin user
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser

# 4. Start the development server
python manage.py runserver
```

Then open `http://127.0.0.1:8000/` in your browser (or `/admin` for the Django admin panel).