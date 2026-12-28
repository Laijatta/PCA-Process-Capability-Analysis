# Process Capability Analysis — PCA-001

**Quality Engineering | Statistical Process Control | Microsoft Excel**

## Project Overview

This project presents a comprehensive Process Capability Analysis (PCA) of a simulated CNC turning process producing shafts with a nominal outside diameter of 20.000 mm.

The objective is to evaluate statistical stability, determine process capability against engineering specifications, estimate non-conformance and identify opportunities for process improvement.

## Executive Dashboard

![Process Capability Analysis Dashboard](images/PCA-001_Dashboard.png)

## Study Design

| Parameter | Specification |
|---|---|
| Manufacturing process | CNC Turning |
| Quality characteristic | Shaft Outside Diameter |
| Nominal diameter | 20.000 mm |
| Lower specification limit | 19.950 mm |
| Upper specification limit | 20.050 mm |
| Total tolerance | 0.100 mm |
| Number of subgroups | 25 |
| Subgroup size | 5 |
| Total measurements | 125 |
| Capability target | Cpk and Ppk ≥ 1.33 |
| Analytical software | Microsoft Excel |

## Analytical Methodology

- Exploratory data analysis
- Rational subgrouping
- X-bar and R control charts
- Special-cause signal identification
- Original and revised dataset comparison
- Frequency distributions and histograms
- Normal Q-Q plots
- Anderson-Darling normality testing
- Within-subgroup and overall variation estimation
- Process capability and performance indices
- Estimated process non-conformance
- Quantitative process improvement modelling
- Engineering assessment and corrective action planning

## Key Results

| Performance Metric | Original | Revised |
|---|---:|---:|
| Number of measurements | 125 | 120 |
| Process mean (mm) | 20.009592 | 20.008633 |
| Cp | 1.4865 | 1.4745 |
| Cpk | 1.2013 | 1.2199 |
| Pp | 1.3978 | 1.5092 |
| Ppk | 1.1296 | 1.2487 |
| Observed PPM | 0 | 0 |
| Estimated PPM | 351.25 | 89.91 |
| Statistical stability | Unstable | Provisionally stable |

## Engineering Findings

- The R chart revealed no control limit violations.
- The original X-bar chart identified a special-cause signal at subgroup 17.
- Excluding subgroup 17 established a provisional analytical baseline for further investigation.
- Normality testing did not provide sufficient evidence to reject the normal distribution assumption.
- Neither the revised Cpk nor Ppk satisfies the preferred capability requirement of 1.33.
- Process off-centring towards the upper specification limit is the primary factor restricting capability.
- Estimated non-conformance decreased theoretically by 74.4% following the exclusion of subgroup 17.
- All sampled components conformed to engineering specifications.

## Process Improvement Opportunity

The analysis demonstrates that improved process centring could achieve the preferred capability requirement without an immediate reduction in existing process variation, assuming the revised variation levels remain unchanged.

| Capability Index | Revised Baseline | Projected After Centring |
|---|---:|---:|
| Cpk | 1.2199 | 1.4745 |
| Ppk | 1.2487 | 1.5092 |

The recommended improvement strategy is to investigate and resolve the special cause associated with subgroup 17, establish statistical stability, centre the process towards the nominal diameter and verify improvement through a follow-up capability study.

## Engineering Decision

**Capability requirement not met — improvement required.**

Although observed product conformance was 100%, the original process demonstrated statistical instability and the revised capability indices remain below the preferred target.

The revised dataset represents a provisional baseline rather than verified production improvement.

## Project Deliverables

| Deliverable | File |
|---|---|
| Raw measurement data | [Download Dataset](data/PCA-001_Raw_Data.csv) |
| Complete Excel analysis | [Excel Workbook](analysis/PCA-001_Process_Capability_Analysis.xlsx) |
| Executive report | [Executive Report](reports/PCA-001_Executive_Report.pdf) |
| Technical report | [Technical Report](reports/PCA-001_Technical_Report.pdf) |
| Executive dashboard | [Dashboard](images/PCA-001_Dashboard.png) |

## Technical Skills Demonstrated

- Statistical Process Control (SPC)
- Process Capability Analysis
- Statistical hypothesis testing
- Quality engineering
- Manufacturing process improvement
- Root cause investigation planning
- Microsoft Excel and Power Query
- PivotTables and data visualisation
- Technical reporting
- Data-driven engineering decision-making

## Project Context

This project forms part of a quality engineering portfolio exploring industrial statistical methods and manufacturing process improvement.

The dataset is simulated for educational purposes. The study does not represent an actual production qualification, and the proposed improvements require physical verification.

---

PCA-001 | Simulated Engineering Case Study | Rev. 01
