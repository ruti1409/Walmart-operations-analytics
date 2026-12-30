# Operational \& Asset Management Analytics: Snowflake SQL Project



Note: This is an independently created learning project using synthetic data and is not actual Walmart data, an internal Walmart system, or confidential business information. The Walmart-style naming is used only to describe the fictional retail operations scenario.

## Project overview

This project demonstrates how operational and asset-management data can be profiled, cleaned, prepared for reporting, and monitored through automated data-quality checks in Snowflake.

The business scenario contains stores, vendors, assets, work orders, incidents, and maintenance costs. The objective is to create reliable reporting-ready tables and a repeatable process for identifying data-quality issues.

## Technology

* Snowflake SQL
* Snowflake stored procedures
* Snowflake scheduled tasks
* SQL data profiling, transformation, joins, and validation
* Git and GitHub for version control and portfolio presentation

## Data model and architecture

The project uses a three-layer structure:


Synthetic CSV source files
          |
          v
       RAW schema
          |
          v
     CLEANED schema
  - standardised values
  - duplicate handling
  - missing-value treatment
  - validated relationships
          |
          v
     ANALYTICS schema
  - reporting-ready tables
  - typed dates and numeric values
  - raw-value and quality-status fields
          |
          v
 Automated data-quality monitoring on reporting ready datasets
  - primary-key checks
  - business-rule validation
  - referential-integrity checks
          |
          v
 Results stored in CLEANED.DATA\_QUALITY\_AUDIT
```

### Snowflake objects

**Database:** `WALMART\_ANALYTICS`

**Schemas:**

* `RAW` — Source data loaded from synthetic CSV files. Examined source date for duplicates, missing values, inconsistent formats, invalid dates and costs
* `CLEANED` — Handled duplicates, standardised values, treated missing values and checked relationships.
* `ANALYTICS` — Created six reporting tables from CLEANED tables, adding typed fields and quality status columns.

&#x09;	Our automated procedures then check these reporting tables for:

&#x09;	Primary-key completeness and uniqueness.

&#x09;	Referential integrity.

&#x09;	Maintenance-cost reconciliation.

&#x09;	The results are inserted into CLEANED.DATA\_QUALITY\_AUDIT.

**Reporting tables:**

* `STORES\_REPORTING`
* `VENDORS\_REPORTING`
* `ASSETS\_REPORTING`
* `WORKORDERS\_REPORTING`
* `INCIDENTS\_REPORTING`
* `MAINTENANCE\_COSTS\_REPORTING`

## Data-quality work

The synthetic source data intentionally includes common operational-data issues such as duplicate identifiers, missing values, inconsistent text, mixed date formats, currency-formatted values, invalid values, unmatched references, and cost inconsistencies.

Examples of the handling approach:

* Removed duplicate store, vendor, asset, work-order, incident, and maintenance-cost records using identifier-based deduplication.
* Standardised text fields using `TRIM` and `UPPER`.
* Used `TRY\_TO\_DATE`, `TRY\_TO\_DECIMAL`, and `TRY\_TO\_NUMBER` to safely convert values.
* Preserved raw values alongside typed reporting fields where conversion and traceability matter.
* Retained unresolved or ambiguous relationships as missing rather than inventing foreign-key mappings.
* Flagged negative maintenance costs and cost reconciliation differences for investigation rather than silently changing them.

## 

## Automated monitoring

The monitoring framework contains **13 configured checks**:

|Category|Checks|Purpose|
|-|-:|-|
|Primary-key quality|6|Check missing and duplicate primary-key values across the six reporting tables|
|Business-rule validation|1|Compare total maintenance cost with labour plus material cost|
|Referential integrity|6|Check foreign-key relationships between reporting tables|
|**Total**|**13**||



The referential-integrity relationships are:

1. Work orders → assets (`ASSETID`)
2. Assets → stores (`STOREID`)
3. Incidents → assets (`ASSETID`)
4. Work orders → vendors (`VENDORID`)
5. Maintenance costs → work orders (`WORKORDERID`)
6. Incidents → work orders (`WORKORDERID`)

Missing foreign keys are treated separately from non-null values that fail to match a parent record. This avoids describing missing values as invalid references.

### 

### Stored procedures and task

* `REFRESH\_REPORTING\_TABLES()` rebuilds the six reporting tables from the CLEANED layer using the reporting transformations.
* `CHECK\_TABLE\_QUALITY()` performs primary-key completeness and uniqueness checks.
* `CHECK\_COST\_RECONCILIATION()` checks the maintenance-cost business rule.
* Six referential-integrity procedures check the relationships listed above.
* `RUN\_ALL\_QUALITY\_CHECKS()` runs the reporting refresh first, then all 13 checks.
* `DAILY\_DATA\_QUALITY\_TASK` calls the master procedure on a daily CRON schedule.

The task schedule configured in the project is `USING CRON 0 7 \* \* \* UTC` (07:00 UTC daily). The task was manually executed and Snowflake Task History showed a `SUCCEEDED` run. The task was then resumed and its state showed `STARTED`.

> Note: A scheduled task runs only when its warehouse and task are available and the schedule is active. Check Task History for each scheduled execution rather than assuming a future run has completed.

## 

## Observed findings

The project identified several useful data-quality findings during profiling and validation:

* 500 asset records after deduplication.
* 1,200 work orders after deduplication.
* 450 incidents after deduplication.
* 1,200 maintenance-cost records after deduplication.
* 20 stores and 15 vendors.
* 19 maintenance-cost reconciliation discrepancies were found among 1,182 records with all three cost components populated in the recorded audit run.
* Six work orders contained an `Unknown` AssetID placeholder; these are missing/unknown values, not necessarily invalid references.
* Some incident-to-work-order relationships could not be reliably inferred and were left unresolved.

Audit results are appended to `CLEANED.DATA\_QUALITY\_AUDIT`. Repeated executions therefore create additional history rows. Failed-record counts across separate checks or executions should not be added together and interpreted as unique affected records.



