# HarmoniQ

A command center for telecom product managers. It puts customer sentiment, outage risk and a to-do list on one screen, with a Gemini assistant that suggests what to work on first.

Built by a team of four at **HackUTD 2025** for the T-Mobile challenge. **Winner, Best Use of Auth0**, and a T-Mobile challenge prize.

## What it does

- **Dashboard** with a Customer Happiness Index, 24-hour sentiment, outage risk by region and a competitor comparison.
- **AI triage.** Gemini reads the dashboard's numbers and returns a prioritized task list with a reason, impact and effort for each task.
- **Assistant** you can ask about outages, feedback and resource allocation.
- **Sentiment feed** of customer comments that can be filtered by positive, negative or neutral.
- **Outage map** of Texas cities.
- **Sign-in** with Auth0: email, Google or Microsoft.

## What is live and what is demo data

This is a hackathon prototype:

- **Live:** Auth0 sign-in, the Gemini assistant, AI triage and the task list.
- **Sample data:** the happiness index, charts, map and comment feed (`Assets/social_media_feedback.json`).
- **Separate from the dashboard:** a Random Forest notebook that predicts network fault severity from event logs (`backend/predictionmodel/`). The dashboard's "Predict by region" button is not connected to it yet.

**Stack:** HTML, CSS and JavaScript, Chart.js, Leaflet, Flask, Gemini, Auth0, scikit-learn

## Run it

You need Python 3.11+ and a [Gemini API key](https://aistudio.google.com/apikey).

AI server, on port 5001:

```bash
cd server
pip install -r requirements.txt
export GEMINI_API_KEY="your-key"     # Windows PowerShell: $env:GEMINI_API_KEY="your-key"
python main.py
```

Website, from the project root in a second terminal:

```bash
python -m http.server 8000
```

Open http://127.0.0.1:8000. Use that address rather than `localhost`, because sign-in redirects back to it. To use your own Auth0 tenant, put its domain and client ID in `auth_config.json`.

## Project layout

```
index.html, login.html, profile.html   Landing page, sign-in, dashboard
profile-auth.js, login-auth.js         Dashboard and sign-in logic
server/                                Flask API for the Gemini features
backend/predictionmodel/               Fault-severity notebook and its predictions
frontend/, backend/app.py              Earlier network-optimizer app; its model files are not in this repo, so it does not run
practice.html, struggle.html,          Left over from the template this project started from; not part of HarmoniQ
HarmoniQ.html
```
