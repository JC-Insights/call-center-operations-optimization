# Call Center Operations | KPI Analysis & Process Improvement

**Academic analytics project | Business Operations & Analytics**

> **Status:** Revised exploratory analysis. Results are descriptive, not a production deployment, an employee performance assessment, or evidence of realized savings.

## Executive summary

This project explores call center activity records to understand call volumes, missed-call indicators, missing operator identifiers, and potential opportunities for operational investigation. The revised analysis distinguishes **data records** from **calls represented by those records**, uses volume-weighted indicators, and documents data quality limitations before proposing follow-up actions.

**Key takeaway:** Reliable operational decisions depend on defining KPIs correctly and understanding the underlying data. Missing operator identifiers and variation in call-related metrics warrant further investigation; they do not, by themselves, establish routing failures, staffing gaps, or individual skill deficiencies.

## Business question

How can a call center use available activity data to improve operational visibility and identify process questions worth investigating, without confusing descriptive patterns with proven root causes?

## Data and scope

The original academic dataset contains **53,902 rows**. Each row may represent multiple calls through `calls_count`.

| Data quality / scope measure | Revised result |
| --- | ---: |
| Activity records | 53,902 |
| Calls represented by `calls_count` | 886,755 |
| Exact duplicate rows retained for review | 4,900 |
| Distinct nonmissing operator IDs | 1,092 |
| Rows with missing operator ID | 8,172 |
| Call volume represented by those rows | 113,716 |
| Missed-flagged volume in those rows | 112,668 |

**Caution:** Exact duplicate rows were not automatically deleted: without an event-level identifier, it is not possible to establish whether they are accidental duplicates or legitimate records. Missing operator IDs are not evidence, by themselves, that a call was never routed.

## Methodology

1. **Validate the input schema** and review missing values, duplicates, and call counts.
2. **Define measurement units.** Distinguish record counts from `calls_count` volume. Calculate `missed_volume = calls_count × is_missed_call`.
3. **Preserve original calendar dates.** The source timestamp is at midnight `+03:00`; converting to UTC creates a misleading 21:00 reading on the previous day. No hourly staffing recommendation is supported.
4. **Compute volume-weighted direction KPIs.** Divide missed-flagged call volume by total reported call volume for each direction.
5. **Calculate exploratory operator-level indicators.** Apply minimum volume (10 calls) and activity (3 distinct local calendar days) criteria. For operators with inbound call volume, calculate inbound missed-call rate and hold seconds per call.
6. **Screen patterns, not people.** Flag combinations above the 70th percentile of both metrics for *contextual process review*. Thresholds are illustrative and not validated industry standards.
7. **Interpret correlations descriptively.** Do not infer skills, staffing causes, or operational effectiveness from association alone.

## Revised findings

### 1. Call volume and missed-call indicators

| Direction | Reported call volume | Missed-flagged volume | Volume-weighted rate |
| --- | ---: | ---: | ---: |
| Inbound | 216,863 | 113,464 | 52.32% |
| Outbound | 669,892 | 298,841 | 44.61% |
| **Total** | **886,755** | **412,305** | **46.50%** |

These rates **assume** that `is_missed_call` applies to every call counted in its record. The source data dictionary should confirm this assumption before the percentages are used as production KPIs. In particular, the operational meaning of a missed *outbound* call needs confirmation.

### 2. Missing operator identifiers

**8,172 records** lack an operator identifier and represent **113,716 reported calls**. This is a data completeness and process-mapping question. The dataset does not establish whether the missing identifiers arise from routing behavior, call status, system design, or data capture.

### 3. Exploratory screening

| Screening step | Result |
| --- | ---: |
| Distinct operator IDs | 1,092 |
| Eligible under ≥10 calls and ≥3 active days | 792 |
| Eligible with inbound call volume | 567 |
| Meeting both illustrative 70th-percentile screening criteria | 60 |

**Sensitivity:** The same two-metric rule identifies **91** cases at the 60th percentile and **29** at the 80th percentile. The count is threshold-dependent, not a definitive classification of individuals or their abilities.

### 4. Correlation and statistical interpretation

The revised Pearson correlation between total call volume and volume-weighted inbound missed-call rate among assessable operator IDs is approximately **r = -0.016**. This is close to zero as a linear association, but does **not** show that workload is irrelevant or that skills explain the observed patterns.

The original ANOVA comparison is not used as independent confirmation because the groups were defined using the same metrics being tested. A valid inferential study would require independently defined groups or outcomes and additional operational context.

## Operational follow-up opportunities

These are **questions and proposed investigations**, not implemented improvements:

- **Data quality:** Determine why operator IDs are missing and whether record-level call counts and missed flags are consistently defined.
- **KPI governance:** Agree on denominators, direction-specific definitions, and treatment of duplicate records before creating a reporting dashboard.
- **Process review:** Investigate unusual combinations of missed-call indicators and hold times alongside routing rules, call types, schedules, and system logs.
- **Measurement:** If a process change is tested, compare predefined KPIs before and after the intervention with an appropriate evaluation design.

No savings, return on investment, reduction in missed calls, or staffing optimization was demonstrated by this academic dataset.

## Limitations

- Aggregated records are not individual call events; `calls_count` and `is_missed_call` semantics need source confirmation.
- Hold seconds per call assumes duration fields are cumulative within each record.
- The source timestamp appears to be a date marker, not a reliable call hour.
- Duplicates may affect counts; no unique event ID is available to resolve them.
- Missing identifiers cannot establish root cause.
- Exploratory thresholds are arbitrary and sensitive to selection.
- Observational correlations do not support causal or individual-performance claims.

## Notebook and reproducibility

- **Revised notebook:** [`call_center_performance_analysis_revised.ipynb`](call_center_performance_analysis_revised.ipynb)
- **Original academic notebook:** [`call_center_performance_analysis.ipynb`](call_center_performance_analysis.ipynb), retained for learning history; its older findings and recommendations are superseded by this revision.
- **Input required to rerun:** `telecom_dataset_new.csv` in the same directory as the notebook. Python packages: `pandas`, `numpy`, and Jupyter/IPython.

**Public repository privacy:** Do not publish the raw CSVs, individual operator identifiers, per-operator outputs, or identifiable client information unless the data license and disclosure authorization permit it. Pseudonymization alone does not guarantee anonymity. The notebook prints aggregate summaries and avoids displaying raw rows.

## Tools and skills demonstrated

Python · pandas · NumPy · Exploratory Data Analysis · Data Quality · KPI Definition · Operational Reporting · Process Analysis · Analytical Interpretation

## Author

**Juan Carlos Vértiz Millán**  
Business Operations & Analytics | Process Improvement | Data Analysis & Reporting

*This README describes the revised analysis, not the original bootcamp findings. All numerical results are conditional on the documented data definitions and assumptions.*


Juan Carlos Vértiz Millán  
Data Analyst | Python • SQL • Power BI
