# IPL Pressure Analytics Dashboard

## Overview

This repo explores IPL match data with one main question: who performs best when the pressure is highest?

Instead of only tracking runs and wickets, it looks at game situations, chase moments, toss decisions, and venue behavior to highlight the players and teams that stay strong under pressure.

Key outcomes:

* A pressure-based score for batsmen and bowlers
* Insights on how venues and toss results affect match outcomes
* A Power BI dashboard built around decision-making and match context

---

## What’s included

### Data sources

* `Data/raw/matches.csv` – match-level details like teams, venues, results, and toss choices
* `Data/raw/deliveries.csv` – ball-by-ball events, runs, wickets, overs, and match situations

### Analysis flow

1. Clean and merge the raw match and delivery files
2. Tag pressure moments and chase situations
3. Explore team, player, and venue trends
4. Build a custom Pressure Score for players and teams
5. Create a Power BI dashboard for interactive insights

---

## What you’ll find

* A pressure score that separates consistent performers from one-off stars
* Analysis of chases and tight game moments
* Toss and venue insights that go beyond simple win/loss stats
* Venue-level comparisons showing where teams score better or struggle

---

## Notebook structure

* `Python/01_data_understanding.ipynb` – review the datasets and understand the variables
* `Python/02_data_cleaning.ipynb` – clean and prepare the raw data
* `Python/03_eda.ipynb` – explore team, player, and venue patterns
* `Python/04_pressure_kpi.ipynb` – calculate pressure metrics and scores

---

## SQL queries

Use these files to reproduce key summaries and aggregated tables:

* `SQL/match_analytics.sql`
* `SQL/player_analytics.sql`
* `SQL/pressure_analytics.sql`
* `SQL/toss_analytics.sql`
* `SQL/venue_analytics.sql`

---

## Dashboard sections

* Overview – match totals and high-level KPIs
* Team analytics – season performance and win patterns
* Player analytics – top performers and consistency measures
* Pressure analytics – pressure score, chase performance, and clutch moments
* Toss & venue analytics – how tosses and locations change the game

---

## How to explore this project

1. Open the notebooks under `Python/` to follow the analysis step by step.
2. Run the SQL files in `SQL/` to create supporting summaries.
3. Load the cleaned data into Power BI and connect the visuals.
4. Use the pressure metrics to compare players in meaningful match situations.

---

## Author

Manju
