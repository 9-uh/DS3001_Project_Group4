# Project Data

This directory contains the two raw CSV files used to reproduce the analysis in `notebook.ipynb`.

## Data Provenance

- **Provider / Source:** airrio - https://www.airroi.com/data-portal/markets/new-york-united-states
- **Geographic Setting:** New York City, NY
- **Time Period Covered:** August 2025 – July 2026 (12 monthly snapshots)
- **Date Accessed:** October 26, 2026
- **Access Method:** Direct CSV download from source URL and manual deletion of ',' in description section to make sure columns aligned

## Files Included

### 1. `listing_data.csv`
- **Dimensions:** 100 rows × 73 columns (100 unique Airbnb listings; one row per listing)
- **Description:** Static property-level attributes, host details, ratings, and trailing performance metrics for each listing.
- **Key Fields Used:**
  - `listing_id`: Unique listing identifier used to merge with `past_calendar_rates.csv`.
  - Property & location features: `bedrooms`, `guests`, `beds`, `baths`, `latitude`, `longitude`, `room_type`, `listing_type`, `min_nights`, `cleaning_fee`.
  - Host & review features: `num_reviews`, `rating_overall`, `superhost`, `cancellation_policy`.
  - `listing_name` and `description`: Used during cleaning to identify studio listings with missing `bedrooms` values.

### 2. `past_calendar_rates.csv`
- **Dimensions:** 1,174 rows × 14 columns (100 unique listings across 12 monthly dates from `2025-08-01` to `2026-07-01`)
- **Description:** Monthly listing-level calendar pricing, availability, occupancy, and revenue records.
- **Key Fields Used:**
  - `listing_id`: Unique listing identifier.
  - `date`: First day of each monthly observation period.
  - `rate_avg`: Monthly average listed nightly rate in USD (**target variable** and source for 1-, 3-, and 6-month historical lag features).
  - `occupancy`, `revenue`, `vacant_days`, `reserved_days`, `min_nights_avg`: Supporting monthly calendar metrics retained during exploratory analysis.

## Reproducing the Analytic Sample

Running `notebook.ipynb` from top to bottom merges `past_calendar_rates.csv` and `listing_data.csv` on `listing_id` (`1,174` listing-month rows), engineers 1-, 3-, and 6-month lagged rate features, and filters to observations with complete historical windows (`578` listing-month rows across `98` unique listings from February 2026 – July 2026).