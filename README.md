# 📞 Call Center Operations Optimization

### KPI Analysis • Data Quality • Process Improvement

**Academic portfolio project | Business Operations & Analytics**

> 📌 **Project at a glance:** Revisited an academic call center dataset to distinguish activity records from actual call volumes, improve KPI Definitions, investigate missing operator identifiers, and identify questions for operational follow-up. **No operational intervention, individual performance assessment, or financial impact was demonstrated.**

---

## ⚡ Executive Summary

| Metric | Revised result |
|:--|--:|
| Activity records analyzed | **53,902** |
| Calls represented by `calls_count` | **886,755** |
| Exact duplicate rows retained for review | **4,900** |
| Distinct nonmissing operator IDs | **1,092** |
| Records without an operator ID | **8,172** |
| Call volume represented by those records | **113,716** |
| Operator IDs meeting exploratory screening criteria | **60** |

**💡 Key insight:** Reliable operational decisions begin with correct measurement. A record is not necessarily one call, and a missing operator identifier is not automatically a routing failure.

## 🎯 Business Problem & Objective

Call center teams need dependable indicators to monitor activity and identify process issues. This project asks:

**How can operational call records be analyzed to improve KPI visibility and identify patterns worth investigating without claiming unsupported root causes?**

The revised analysis focuses on:
- Defining consistent denominators for missed-call indicators.
- Assessing data quality, duplicates, and missing identifiers.
- Examining aggregate inbound/outbound patterns.
- Identifying exploratory patterns that warrant contextual process review.

## 🧠 Analytical Approach

**01 | Data Understanding & Quality**  
Reviewed schema, missing values, duplicate rows and units of measurement. Exact duplicates were retained because the source has no event-level identifier that proves they are erroneous.

**02 | KPI Definition**  
Calculated volume-weighted indicators using `calls_count` instead of treating each row as a single call. This assumes the row-level `is_missed_call` flag applies to all calls represented by that row; the source data dictionary must confirm this.

**03 | Date Handling**  
Preserved the original local calendar date. Source timestamps occur at midnight `+03:00`, so converting to UTC would create a misleading 21:00 pattern on the previous day. No hourly staffing recommendation is supported.

**04 | Exploratory Operational Screening**  
Calculated inbound missed-call rate and hold seconds per call for operator IDs with sufficient data (at least 10 calls and three distinct active calendar days). Applied illustrative 70th-percentile thresholds to **both** metrics to identify records for contextual review, not to rate people.

**05 | Interpretation & Limitations**  
Checked threshold sensitivity and descriptive correlation. Avoided circular statistical confirmation and causal claims.

## 📊 Key Findings

### 1. Volume-weighted call indicators

| Direction | Reported call volume | Missed-flagged volume | Weighted rate |
|:--|--:|--:|--:|
| Inbound | 216,863 | 113,464 | **52.32%** |
| Outbound | 669,892 | 298,841 | **44.61%** |
| **Total** | **886,755** | **412,305** | **46.50%** |

> ⚠️ **Interpretation:** These are rates *under the stated row-level flag assumption*. In particular, the business meaning of a missed **outbound** call requires confirmation. Do not compare these rates with external benchmarks without matching definitions.

### 2. Missing operator identifiers

- **8,172 records** have no `operator_id`.
- They represent **113,716 calls** according to `calls_count`.
- **112,668** of that call volume is associated with missed-flagged records.

These results indicate a **data completeness and process-mapping question**, not proof of an unassigned-call routing failure.

### 3. Exploratory screening, not employee scoring

| Screening stage | Operator IDs |
|:--|--:|
| Distinct IDs in data | 1,092 |
| Eligible: ≥10 calls and ≥3 active days | 792 |
| Eligible with inbound volume | 567 |
| Above both illustrative 70th-percentile thresholds | **60** |

**Threshold sensitivity:** 91 at the 60th percentile, 60 at the 70th, and 29 at the 80th. The result is threshold-dependent and does not establish any person's competence or cause of operational variation.

### 4. Correlation and statistical caution

The Pearson correlation between total call volume and weighted inbound missed-call rate for assessable IDs is approximately **r = −0.016**. This indicates little *linear association in this sample*, but does **not** establish that workload is irrelevant or that skills explain the results.

The original ANOVA comparison is **not** used as independent validation because the groups were defined using the same metrics being tested.

## 💡 Operational Recommendations

These are **proposed investigations**, not implemented changes:

1. **Improve data definitions:** confirm `calls_count`, `is_missed_call`, and duration-field semantics.
2. **Investigate missing IDs:** reconcile call statuses, system logging and routing documentation before assigning a cause.
3. **Establish KPI governance:** define denominators and duplicate-handling rules for future reporting.
4. **Review process context:** examine call types, routing rules, schedules and system logs alongside aggregate KPI variation.
5. **Measure interventions properly:** if changes are implemented later, evaluate outcomes against a baseline with a defined comparison approach.

**Business value:** The analysis demonstrates how clearer metrics can guide operational investigation. It does **not** quantify realized savings, service improvements or return on investment.

## ⚠️ Limitations & Methodology Note

- One row may represent multiple calls; source field definitions remain to be confirmed.
- Hold time per call assumes durations are cumulative within each record.
- Identical rows cannot be safely deleted without a unique event ID.
- Date values are not reliable call-hour timestamps.
- Missing identifiers do not prove a routing problem.
- Screening thresholds are exploratory and sensitive to selection.
- Observational data and correlations do not establish causality.

> **Methodology Note:** This project presents a revised exploratory analysis based on the available dataset. Findings should be interpreted within the documented assumptions and data limitations.

## 🛠️ Tools & Skills

`Python` · `pandas` · `NumPy` · `Exploratory Data Analysis` · `Data Quality` · `KPI Definition` · `Operational Reporting` · `Process Analysis`

## 📁 Project Files & Reproducibility

| File | Purpose |
|:--|:--|
| [`call_center_performance_analysis_revised.ipynb`](call_center_performance_analysis_revised.ipynb) | **Current revised methodology** and aggregate outputs |
| [`call_center_performance_analysis.ipynb`](call_center_performance_analysis.ipynb) | Original academic notebook, retained to document learning; earlier conclusions are superseded |

To rerun the revised notebook, place `telecom_dataset_new.csv` beside it and use a Python environment with `pandas`, `numpy` and Jupyter/IPython. The notebook does not display raw records in its public outputs.

**🔐 Data privacy:** Do not upload raw call/client CSVs or individual operator-level results to a public repository without verifying publication rights and disclosure authorization. Replacing IDs with pseudonyms alone does not guarantee anonymity. Share aggregated findings only where permitted.

---

### 👤 Author

**Juan Carlos Vértiz Millán**  
*Business Operations & Analytics | Process Improvement | Data Analysis & Reporting*

*Part of JC Insights | Personal Analytics Portfolio*
