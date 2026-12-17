# NFL_prediction

NFL game winner prediction model

This project builds a machine learning pipeline that predicts the outcome of NFL regular season games, framed as a binary question: did the home team win? It uses game schedules and team statistics from the 2014 through 2025 seasons, sourced from the nflverse datasets.

The pipeline cleans and merges the raw data, keeps only regular season games, and maps relocated franchises to consistent team identifiers. Feature engineering covers scoring margin, offensive efficiency, expected points added (EPA), turnovers, and defensive performance. Each feature is computed as a season-to-date average, a rolling average over recent games, and a prior season average, so that early season games still have meaningful inputs.

To reflect real forecasting conditions, the data is split chronologically: 2015 to 2022 for training, 2023 to 2024 for validation, and 2025 for testing.

## Getting Started

1. Clone repo
2. create virtual env:
   `python -m venv .venv`
   `source .venv/bin/activate`
3. install requirements
   `python -m pip install --upgrade pip`
   `python -m pip install -r requirements.txt`
