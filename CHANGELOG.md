# Changelog

All notable changes to this project are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Known issues
- The pull cell still passes `season_nullable="2026-27"`. The computed `SEASON` variable isn't used yet, so the notebook won't roll over to next season on its own.
- `nba_games.csv` is written to the repo root instead of `data/clean/`, and the Tableau workbook points at an absolute Windows path (`C:/Users/alexh/...`).
- The Tableau data source is a local CSV, so a published Tableau Public version won't refresh automatically. Tableau Public only auto-refreshes Google Sheets sources.
- `.ipynb_checkpoints/` is committed to the repo.
- A raw snapshot and a repair log are written on every run (six of each from 2026-12-03). Consider pruning old snapshots or keeping only one per day.
- Minor: the "Game Type" markdown still lists the old label "comfortable"; the "Feature Engineering" markdown lists the GAME_DATE conversion, which now happens in the cleaning step.

## [0.2.0] - 2026-12-03

Rebuilt the notebook into a repeatable pipeline with validation, and added the Tableau dashboard.

### Added
- **Raw snapshots:** each pull is saved unmodified to `data/raw/games_raw_<timestamp>.csv` before any cleaning.
- **Run parameters:** `current_season()` computes the season string from today's date, plus a `PULLED_AT` timestamp and `data/raw` / `data/clean` folders.
- **Removal of unfinished games:** rows with no `WL` (games still in progress) are dropped, and the count is printed.
- **Deterministic ordering:** rows are sorted by `GAME_DATE`, `GAME_ID`, `TEAM_ABBREVIATION`.
- **Opponent columns:** `OPP_ABBR` and `OPP_PTS`, from a self-join on `GAME_ID`.
- **`Opp Conference`** column.
- **`Game Type`** column: `Close` (margin 1–6), `Competitive` (7–14), `Blowout` (15+), based on the absolute margin.
- **`repair_matchups()`:** a rule-based repair for rows whose `MATCHUP` is written from the opponent's point of view. It rebuilds `MATCHUP` and `Home or Away` from the correct row in the same game and logs each change to `data/raw/repairs_<timestamp>.csv`.
- **Validation step:** 14 blocking integrity checks (game pairing, duplicates, team coverage, home/away and W/L consistency, margin sign, conference mapping, box-score arithmetic, final minutes). The notebook stops before export if any check fails.
- **Inspection cells:** total null and duplicate counts on the final table.
- **Tableau workbook** `nba_2026_2027_data_dashboard.twb`: wins per team (overall and by month), win % by home/away, points histogram, FG% by game type, FGM vs. FG% by home/road, and a Boston Celtics dashboard.

### Changed
- **Opponent** now comes from the other row of the same game (self-join on `GAME_ID`) instead of parsing the last token of `MATCHUP` and mapping it through a hard-coded dictionary.
- **`Home or Away`** now uses `np.select` with explicit `" vs. "` and `" @ "` matches (`regex=False`). Anything unexpected becomes null instead of defaulting to "Away".
- **`Conference`** is now looked up by `TEAM_ABBREVIATION`, so an unknown team becomes null instead of defaulting to "Western".
- **`PLUS_MINUS`** is recomputed as `PTS − OPP_PTS` and stored as an integer.
- **`GAME_ID`, `TEAM_ID` and `TEAM_ABBREVIATION` are kept** (previously dropped). `GAME_ID` is the key for pairing games and validating them.
- The `GAME_DATE` conversion moved into the cleaning step, before feature engineering.
- The CSV export uses `index=False`.

### Fixed
- **A game in progress (UTA at POR, 2026-12-03) was included** with partial stats and no result. Unfinished games are now dropped.
- **Mislabeled source row, game `0022600189` (DEN at IND, 2026-11-07):** Indiana's row read `DEN @ IND` / Away, which made Indiana its own opponent and left the game with two away teams. It's now repaired to `IND vs. DEN` / Home by `repair_matchups()`.
- **A non-integer margin in an earlier export** (TOR vs. MEM, 2026-11-09, `PLUS_MINUS = -17.6`, actual −16). Fixed by recomputing the margin from points.
- **Bug in `repair_matchups()`:** `s.unique() == 1` corrected to `s.nunique() == 1`. Before the fix, no home team was found for the repaired game, leaving `Home or Away` empty for both rows (visible in `repairs_2026-12-03_2049.csv`).
- **An extra `Unnamed: 0` index column in the exported CSV** (fixed with `index=False`).

### Removed
- The hard-coded `nba_teams` abbreviation-to-name dictionary.
- The `eastern_teams` name list (replaced by the abbreviation lookup).
- The `SEASON_ID` column.
- Unused `matplotlib` and `seaborn` imports.

## [0.1.0] - 2026-12-03

### Added
- First notebook: pull 2026-27 regular-season team game logs with `nba_api` `LeagueGameFinder`.
- Feature engineering: `Month Year`, `Day of Week`, `Weekend`, `Home or Away`, `Opponent` (parsed from `MATCHUP`), `Conference`.
- Export to `nba_games.csv`.
