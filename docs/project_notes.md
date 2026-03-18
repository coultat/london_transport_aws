# AWS Project Notes
## Account Information
- **AWS Account Number:** `736839847758`  
## Identity Information (from get-caller-identity)
- **AWS ARN:** `arn:aws:iam::736839847758:user/felipe`
## Region
- **Chosen Region:** `eu-central-1`
## Access Keys
- **Used existing access keys or created new ones:** `Created new access keys` 
## Bucket Name
- **bucket_name:** `london-transport-days-felipe-2026`
## Folders
- **Folders Created:** `london-transport-days-felipe-2026/raw, london-transport-days-felipe-2026/processed and london-transport-days-felipe-2026/curated`
## How all 10 raw files were used
- First downloaded directly from aws using spark, then sanitized and finally updloaded. Everything with Spark. It's magic!!!
-PRocessed outputs created:
    `stations_df, lines_df, journeys_df, vehicle_types_df, operators_df, zones_df, disruptions_df, fares_df, boroughs_df, schedules_df`
-Curated reports created:
    `transport_report_df, line_operations_report_df, disruptions_by_line_df,
    fares_report_df, schedule_coverage_df, top_stations_df, line_delay_df, borough_passengers_df`
- What felt different from day 2:
No DB were harmed nor involved.

- why Day 3 feels more like real cloud data engineering
More data sanitizing I guess and managing everything directly from PySpark



