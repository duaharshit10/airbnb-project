# Airbnb Data Engineering Project

An end-to-end data engineering project using **AWS, Snowflake, and dbt** to transform Airbnb data into structured, analytics-ready datasets.

## Tech Stack
- AWS
- Snowflake
- dbt
- SQL
- Python

## Project Structure
- `sourcedata/` – Original Airbnb source CSV files (bookings, hosts, listings).
- `aws_dbt_snowflake_project/` – dbt project containing models, macros, snapshots, and tests.

## Data Pipeline
- **Bronze:** Loads raw source data into Snowflake.
- **Silver:** Cleans and transforms data.
- **Gold:** Builds analytics-ready fact tables and other models.
- **Snapshots:** Tracks changes in source records over time.
- **Tests:** Validates data quality and integrity.

## Getting Started
1. Clone this repository.
2. Configure your Snowflake credentials in your local dbt profile.
3. Navigate to the dbt project directory.
4. Run `dbt deps`.
5. Run `dbt run`.
6. Run `dbt test`.

## Data
The project uses publicly available Airbnb sample data stored in the `sourcedata/` directory.