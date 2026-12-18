# Medical Centre Operations Intelligence

**Healthcare operations analytics · Revenue intelligence · Business intelligence**

A healthcare analytics portfolio project developed by Moremogolo Tsatsi through Grow Den Health. It brings billing, appointment activity, operational capacity and revenue leakage into a single management view for the owners and practice manager of a fictional three-site medical centre group.

> **Synthetic demonstration:** The group, practitioner records, activity and financial results are fictional. Figures illustrate designed scenarios, not actual client results, industry benchmarks or realised savings.

| Business scope | Reporting period | Technical delivery |
|---|---|---|
| 3 Gauteng sites and 13 fictional practitioners | 36 closed months, December 2023–November 2026 | Python, Power Query, DAX and Power BI |

## Explore the report

**[Open the interactive Power BI report](https://app.powerbi.com/view?r=eyJrIjoiZjAzNmIzOTYtNTlmYS00MGU1LWI0YzEtMjU3ZWQwMTRlYzE5IiwidCI6IjlhOTU2NzJjLTYyNTItNGUyZS04ZTliLWRlNWYxZDkzMjlmOCJ9)** · [View the complete report (PDF)](assets/medical-centre-operations-intelligence-v1.pdf)

The PDF and screenshots provide a static alternative to the interactive report. All views use fictional, synthetic operational data.

## Owner's Intelligence Overview

![Owner's Intelligence Overview — synthetic billed revenue, visits, surplus, identified leakage and site comparisons](assets/overview.png)

The executive view brings billed revenue, attended visits, operating surplus and identified leakage into one management perspective. Site comparisons connect financial outcomes with waiting time and utilisation.

## Revenue Leakage Intelligence

![Revenue Leakage Intelligence — synthetic missed appointments, write-offs, consumables and separate opportunity estimates](assets/leakage.png)

The report separates four components of identified leakage and forgone billing value: missed appointments, claims written off, patient accounts written off and consumables used but not billed. Unused capacity and missed follow-ups are shown separately because opportunity estimates can overlap.

## Operational Performance Intelligence

![Operational Performance Intelligence — synthetic utilisation, waiting times, missed appointments, capacity and feedback](assets/operations.png)

Operational comparisons examine appointment attendance, rostered and attended minutes, waiting time and feedback. The intent is to guide investigation of service and session patterns, not rank practitioners by raw revenue.

## Illustrative management findings

| Metric | Synthetic result |
|---|---:|
| Billed revenue | R101.17 million |
| Attended visits | Approximately 143,000 |
| Operating surplus before partner drawings | Approximately R24 million |
| Identified leakage and forgone billing value | Approximately R12 million (11.9% of billed revenue) |
| Missed appointment share of identified value | 50.3% |
| Utilisation | 81.2% |
| Missed appointment rate | 8.9% |

These findings are properties of a generated dataset. The identified value is not a verified recoverable loss or a forecast of savings. The project distinguishes recorded write-offs from estimated forgone billing and overlapping opportunities.

## Engineering and quality assurance

A seeded synthetic data generator feeds typed model tables. Independent Python calculations provide reference results for DAX reconciliation. The accepted model contains 23 tables (including a measures table), 47 relationships and 78 measures.

[Read the technical architecture and validation summary](docs/architecture-and-validation.md) · [Read the metric definitions and limitations](docs/methodology.md)

**Portfolio edition:** The three images and PDF are static report exports; the interactive report is hosted separately in Power BI. The underlying synthetic dataset and editable project files are not included in this repository. Static Desktop acceptance and public interactive behaviour are separate validation scopes.

[Source and ownership notices](THIRD_PARTY_NOTICES.md)
