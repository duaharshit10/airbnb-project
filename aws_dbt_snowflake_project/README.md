# Airbnb dbt Project

This directory contains the dbt project used to transform Airbnb source data in Snowflake.

## Project Structure

- `models/bronze/` – Raw data models.
- `models/silver/` – Data cleaning and transformation.
- `models/gold/` – Business-ready analytical models.
- `macros/` – Reusable SQL macros.
- `snapshots/` – Historical tracking of data changes.
- `tests/` – Custom data quality tests.
- `analyses/` – Standalone SQL analyses.

## Technologies
- dbt Core
- dbt-snowflake
- Snowflake SQL
- Jinja

## Running the Project

From this directory:

```bash
dbt deps
dbt debug
dbt run
dbt test
```

Make sure your Snowflake connection is configured in `~/.dbt/profiles.yml` before running the commands.