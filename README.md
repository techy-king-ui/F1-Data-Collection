# F1 Data

Pulls Formula 1 schedule and race-winner data (2000–2025) from the
[F1 Motorsport Data API](https://rapidapi.com/) on RapidAPI, and exports it
to a CSV.

## Setup

1. Install dependencies:
   ```bash
   pip install pandas requests python-dotenv
   ```
2. Get a RapidAPI key for the "F1 Motorsport Data" API.
3. Copy `.env.example` to `.env` and add your key:
   ```bash
   cp .env.example .env
   ```
   Then edit `.env`:
   ```
   RAPIDAPI_KEY=your_actual_key_here
   ```
4. Run the notebook (`f1_data.ipynb`).

The `.env` file is git-ignored, so your key is never committed.

## Output

Produces `f1_schedule_2000_2025.csv` with columns: Start Date, End Date,
Grand Prix, Circuit, Winner ID, Winner, Flag, Country, Event Link, Completed.
