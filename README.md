# dbt on Snowflake cricket project: the finished dbt project + step-by-step build files

**The complete `cricket_dbt` project from the "dbt Projects on Snowflake" build: a cricket league's ball-by-ball data turned into a batting leaderboard with staging views, a seed, a dimension, an incremental fact, tests, a deployed `DBT PROJECT` and a nightly task.** Same build as [dbt-on-snowflake](https://github.com/deept-agl/dbt-on-snowflake), plus the finished project folder so you can skip ahead.

[![Watch the build on YouTube](https://img.youtube.com/vi/U6aLYDri1Qs/maxresdefault.jpg)](https://youtu.be/U6aLYDri1Qs)

▶️ **Video walkthrough:** [Build a dbt Project from Zero Inside Snowflake: Step-by-Step](https://youtu.be/U6aLYDri1Qs)

---

## What's different from dbt-on-snowflake

| Folder | What it is |
|---|---|
| `build_steps/` | The project split into 8 steps. Copy one step at a time into an empty workspace and run it. |
| `cricket_dbt/` | **The finished project**: `dbt_project.yml`, `profiles.yml`, models, sources and the seed, ready to run in one go. |

Everything else (`00_setup.sql` to `04_cleanup.sql`) is the same. For the full walkthrough, see the [dbt-on-snowflake README](https://github.com/deept-agl/dbt-on-snowflake#readme).

## Architecture

```mermaid
flowchart LR
    RAW[("LEAGUE_DB.RAW<br/>teams · players · matches · balls")] --> STG["staging views<br/>stg_teams · stg_players · stg_matches · stg_balls"]
    SEED[["seed player_roles"]] --> D[dim_players]
    STG --> D
    STG --> F["fct_balls<br/>incremental"]
    F --> L[batting_leaderboard]
    D --> L
    TASK["Task NIGHTLY_LEADERBOARD<br/>EXECUTE DBT PROJECT build --target prod"] -.-> L
```

## Prerequisites

- A Snowflake account (free trial works) and `ACCOUNTADMIN` once, to grant `EXECUTE TASK` to `SYSADMIN`.
- Snowsight Workspaces with dbt Projects on Snowflake. Nothing to install locally.

## Quick start (finished project)

```bash
git clone https://github.com/deept-agl/snowflake-dbt-cricketproject.git
```

| # | Step | What happens |
|---|---|---|
| 1 | Run `00_setup.sql` in a worksheet | `LEAGUE_WH`, `LEAGUE_DB` with `RAW`, `DEV`, `PROD`, and 8 teams, 88 players, 28 matches, 6,720 balls. |
| 2 | Snowsight > Projects > Workspaces > **From Git repository** (or upload `cricket_dbt/`) | Opens the finished dbt project. |
| 3 | In the workspace, target `dev`: `seed`, then `build` | Builds every model and runs every test in `LEAGUE_DB.DEV`. |
| 4 | `01_new_match_incremental.sql`, then `run` | Adds match 29, and the incremental fact goes from 6,720 to 6,960 rows with a `MERGE`. |
| 5 | `02_deploy_and_schedule.sql` | Deploy as `LEAGUE_DB.PROD.CRICKET_DBT`, run it against prod, and schedule it nightly at 23:30 IST. |
| 6 | *(optional)* `03_scoreboard_goes_backwards.sql` | Shows why `build` beats `run` then `test`. |

Prefer to learn it piece by piece? Follow [`build_steps/README.md`](build_steps/README.md) instead of step 2.

**Config and secrets:** none. `profiles.yml` has `account: 'not needed'` because dbt runs inside your Snowflake session.

The `cricket_dbt/logs/` and `cricket_dbt/target/` folders are leftovers from a run and can be ignored.

## Expected output

- `DEV.BATTING_LEADERBOARD`: one row per batter with matches, runs, balls faced, strike rate, fours, sixes and times out.
- All tests pass on `build`. `SHOW DBT PROJECTS IN SCHEMA LEAGUE_DB.PROD` lists `CRICKET_DBT`, and the nightly task shows in `TASK_HISTORY`.

## Troubleshooting

| Problem | Fix |
|---|---|
| Task can't be created or resumed | Grant `EXECUTE TASK ON ACCOUNT TO ROLE SYSADMIN` as `ACCOUNTADMIN` (first lines of `00_setup.sql`). |
| `player_roles` not found | Run `seed` before `build`. |
| Package or `dbt deps` errors | This project uses no packages, on purpose. Trial accounts can't reach the internet for `dbt deps`. |

## Cleanup

Run `04_cleanup.sql` (suspends the task, drops `LEAGUE_DB` and `LEAGUE_WH`). Delete the workspace if you don't need it.

## What you'll learn

- A complete dbt project layout on Snowflake: sources, staging, seeds, marts and tests
- Incremental models with `unique_key`
- Deploying and scheduling dbt with `DBT PROJECT` objects and tasks
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
