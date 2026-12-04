# NBA Live Data: Repeatable Pull, Clean, Validate and Dashboard

An end-to-end practice project. It pulls live NBA team game logs for the current season, cleans and repairs them, validates them, and feeds the result to a Tableau dashboard.

The goal is **repeatability**: the same notebook can be re-run today, next week or next season, and either it produces a clean, validated dataset or it stops before overwriting the last good one.

## Pipeline

```
nba_api (stats.nba.com)
   │  LeagueGameFinder: one row per team per game
   ▼
1. Extract        → data/raw/games_raw_<timestamp>.csv   (untouched snapshot)
2. Clean          → drop games still in progress, fix types, sort
3. Features       → date parts, home/away, opponent, margin, conference, game type
4. Repair         → rule-based MATCHUP fixes, logged to data/raw/repairs_<timestamp>.csv
5. Validate       → 14 integrity checks; any failure stops the run
6. Load           → nba_games.csv
   ▼
Tableau workbook (nba_2026_2027_data_dashboard.twb)
```

## Repository structure

| Path | What it is |
|---|---|
| `nba_2026_2027_data_cleaning.ipynb` | The pipeline: pull, clean, feature engineering, repair, validation, export |
| `nba_games.csv` | Clean, validated output (one row per team per game) |
| `data/raw/games_raw_*.csv` | Timestamped raw snapshots of each pull, unmodified |
| `data/raw/repairs_*.csv` | Log of every row the repair step changed in each run |
| `nba_2026_2027_data_dashboard.twb` | Tableau workbook built on `nba_games.csv` |
| `CHANGELOG.md` | History of changes to the pipeline and data |

## How to run

```bash
pip install nba_api pandas numpy
jupyter notebook nba_2026_2027_data_cleaning.ipynb   # then Run All
```

- **Run it locally.** stats.nba.com often throttles or blocks requests from cloud servers (GitHub Actions, hosted notebooks), so the pull is designed to run on a personal machine.
- **If validation fails, the notebook stops** at the assert and `nba_games.csv` is not overwritten. Check the FAIL lines and the latest `repairs_*.csv` to see what changed.
- **Read `GAME_ID` as text** when loading the output, or the leading zeros are lost:
  ```python
  pd.read_csv("nba_games.csv", dtype={"GAME_ID": str}, parse_dates=["GAME_DATE"])
  ```

## Data dictionary

Each row is **one team's box score for one game**. Every game appears twice, once from each team's point of view.

| Column | Description |
|---|---|
| `TEAM_ID`, `TEAM_ABBREVIATION`, `TEAM_NAME` | The team this row describes |
| `GAME_ID` | NBA game identifier (text, with leading zeros); shared by both rows of a game |
| `GAME_DATE` | Game date |
| `MATCHUP` | `TEAM vs. OPP` (home) or `TEAM @ OPP` (away), from this team's point of view |
| `WL` | `W` or `L` for this team |
| `MIN` | Team minutes played (about 240 for regulation; +25 per overtime period) |
| `PTS` | Points scored **by this team** |
| `FGM`, `FGA`, `FG_PCT` | Field goals made, attempted, percentage |
| `FG3M`, `FG3A`, `FG3_PCT` | Three-pointers made, attempted, percentage |
| `FTM`, `FTA`, `FT_PCT` | Free throws made, attempted, percentage |
| `OREB`, `DREB`, `REB` | Offensive, defensive and total rebounds |
| `AST`, `STL`, `BLK`, `TOV`, `PF` | Assists, steals, blocks, turnovers, personal fouls |
| `PLUS_MINUS` | Final margin: `PTS − OPP_PTS` (recomputed, whole number) |
| `Month Year` | e.g. `November 2026` |
| `Day of Week` | e.g. `Saturday` |
| `Weekend` | `True` for Saturday or Sunday games |
| `Home or Away` | `Home` or `Away` |
| `Opponent`, `OPP_ABBR` | Opponent's full name and abbreviation |
| `OPP_PTS` | Points scored by the opponent |
| `Conference`, `Opp Conference` | `Eastern` or `Western` for the team and the opponent |
| `Game Type` | By absolute margin: `Close` (1–6), `Competitive` (7–14), `Blowout` (15+) |

## Data quality: cleaning, repairs and validation

**Cleaning**
- **Games still in progress are dropped.** A pull taken during game hours returns games with no `WL` and partial stats.
- Rows are sorted by date, game and team, so every run produces the same order.

**Opponent and margin**
- **Opponent comes from the other row of the same game** (a self-join on `GAME_ID`), not from parsing the `MATCHUP` text. This can't produce a team playing itself, and it needs no hard-coded team dictionary.
- **`PLUS_MINUS` is recomputed** from both teams' points, so it's always a whole number and the two rows of a game are always exact opposites.

**Rule-based repair: `repair_matchups()`**
- Finds rows whose `MATCHUP` is written from the opponent's point of view (it doesn't start with the team's own abbreviation).
- Uses the correct row in the same game to work out who was home, then rebuilds `MATCHUP` and `Home or Away` for that game.
- Never guesses: if a game can't be resolved, the values are left empty and validation stops the run.
- Every change is written to `data/raw/repairs_<timestamp>.csv`.
- Known case: game `0022600189` (DEN at IND, 2026-11-07), where the source's Indiana row reads `DEN @ IND`.

**Validation (blocking)**
- Row count unchanged by the opponent merge
- Every game has exactly 2 rows
- No duplicate team-game rows
- All 30 teams present
- `MATCHUP` starts with the team's own abbreviation
- `Home or Away` filled in for every row
- One home and one away team per game
- One W and one L per game
- Winning rows have a positive margin
- Conference mapped for every team and opponent
- `PTS = 2×FGM + FG3M + FTM`
- `REB = OREB + DREB`
- Makes never exceed attempts
- Minutes look final (at least 237)

## Dashboard

The Tableau workbook `nba_2026_2027_data_dashboard.twb` connects to `nba_games.csv` and includes:

- Total wins per team, overall and by month
- Percentage of wins by home and away
- Histogram of points scored
- Average field goal percentage by game type
- Average FGM vs. FG% by home and road splits
- A Boston Celtics team dashboard

## Current snapshot

Through **2026-12-03**: 324 completed games (648 team rows) from the 2026-27 regular season. By game type: 188 Close, 254 Competitive, 206 Blowout rows.

## Roadmap

- Use the computed `SEASON` in the pull instead of the hard-coded `"2026-27"`
- Write the clean file to `data/clean/` and point Tableau at a relative path
- Move the clean output to Google Sheets so Tableau Public can refresh it daily
- Schedule the notebook to run weekly on a local machine
- Add a `.gitignore` for `.ipynb_checkpoints/`

See [CHANGELOG.md](CHANGELOG.md) for the full change history.
