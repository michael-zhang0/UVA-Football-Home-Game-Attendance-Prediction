# UVA Football Attendance Dataset

## File

`uva_football_home_attendance_2001_2025.csv` is the analysis-ready game-level dataset used by [`02_notebook.ipynb`](02_notebook.ipynb). It contains 159 completed regular-season UVA home games from 2001–2019 and 2021–2025, with 27 columns. The 2020 season is excluded. One neutral-site game (UVA–Ohio in Nashville in 2018) is excluded from the home-at-Scott-Stadium analysis.

The collection and processing workflow is documented in [`01_UVA_FB_Dataset_Creation.ipynb`](01_UVA_FB_Dataset_Creation.ipynb).

## Sources and construction

- **Schedule and attendance:** SportsDataverse season schedules; attendance values are ESPN-reported values carried in the schedule data. The creation notebook supplements missing or zero values from UVA season-stat PDFs where available.
- **Pregame records and conference standing:** calculated from completed games before each UVA home game's kickoff, using the schedule data.
- **Weather:** Open-Meteo historical weather for Charlottesville, matched by local game date. Temperature is the day's maximum; precipitation is the day's total.
- **Enrollment:** UVA fall headcount. The creation notebook uses IPEDS for seasons with available data and the SCHEV headcount for 2025.
- **Previous quarterback statistics:** prior-season statistics for UVA's leading passer, as described in the creation notebook.

The dataset is an educational project artifact. Check the linked source providers' current terms before redistributing the source data or using it commercially.

## Data dictionary

| Column | Type | Description |
|---|---|---|
| `game_id` | Integer | Source schedule identifier for the game; unique in this file. |
| `season` | Integer | Football season year. The 2020 season is not included. |
| `game_datetime_local` | Text / datetime | Local game date and kickoff timestamp, including its UTC offset when present. |
| `game_date` | Date | Local calendar date of the game. |
| `kickoff_local_time` | Text (`HH:MM`) | Local kickoff time. `00:00` is a missing-time sentinel for one historical game; the analysis notebook imputes its model feature from the training-set median. |
| `day_of_week` | Category | Local weekday name. |
| `month` | Integer | Calendar month of the game (1–12). |
| `opponent` | Text | UVA's opponent. |
| `opponent_conference` | Text | Opponent conference label in the source schedule. |
| `opponent_rank` | Number, nullable | Opponent rank recorded in the schedule data. Blank means no rank value was recorded; do not assume it means unranked without checking the source definition. |
| `conference_game` | Boolean | Whether the game is identified as a conference game in the schedule. |
| `attendance` | Integer | ESPN-reported / announced attendance used as the prediction target. Not necessarily a turnstile count. |
| `pregame_wins` | Integer | UVA wins before this game in the season. |
| `pregame_losses` | Integer | UVA losses before this game in the season. |
| `pregame_games` | Integer | UVA games completed before this game in the season. |
| `pregame_win_pct` | Number (0–1) | UVA overall pregame win percentage. For a season opener, the data workflow uses 0.5 when no games have been played. |
| `pregame_conference_wins` | Integer | UVA conference wins before this game. |
| `pregame_conference_losses` | Integer | UVA conference losses before this game. |
| `pregame_conference_games` | Integer | UVA conference games completed before this game. |
| `pregame_conference_win_pct` | Number (0–1), nullable | UVA conference win percentage before this game. Missing when no conference game has been played; the analysis notebook fills this with 0.5. |
| `pregame_conference_rank` | Number, nullable | UVA's conference standing before the game, as calculated in the data workflow. Missing when not applicable or unavailable. |
| `daily_max_temp_f` | Number (°F) | Maximum daily temperature in Fahrenheit on the local game date. |
| `rain_in` | Number (inches) | Total daily precipitation in inches on the local game date. |
| `total_enrollment` | Integer (students) | UVA fall headcount for the season; 2025 uses the SCHEV figure noted above. |
| `prev_qb_cmp_pct` | Number (percentage points) | Prior-season completion percentage for UVA's leading passer. Stored on a 0–100 scale (for example, 60.2 means 60.2%). |
| `prev_qb_ypa` | Number (yards/attempt) | Prior-season passing yards per attempt for UVA's leading passer. |
| `is_virginia_tech_game` | Integer flag (0/1) | 1 if the opponent is Virginia Tech; otherwise 0. |

## Missing values and derived features

In the raw CSV, `opponent_rank` is missing for 131 games; `pregame_conference_win_pct` and `pregame_conference_rank` are missing for 44 games, primarily when conference results are not yet available. The analysis notebook imputes the conference win percentage to 0.5 for modeling and leaves the raw rank field unchanged. It derives additional model features, including kickoff hour, game number, weekday indicators, and a project-defined major-conference-opponent indicator. Those derived features are documented in the analysis notebook rather than stored in this CSV.
