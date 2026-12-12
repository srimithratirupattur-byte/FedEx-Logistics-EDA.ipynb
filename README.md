# FedEx Logistics – Shipment Delivery Performance & Cost Analysis (EDA)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/srimithratirupattur-byte/FedEx-Logistics-EDA.ipynb/blob/main/FedEx_Logistics_EDA%20Final.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Type](https://img.shields.io/badge/Project-EDA-orange)

Exploratory Data Analysis of **10,324 shipment line items** across **43 countries**, **73 vendors** and the years **2006–2015** (about **USD 1.63 billion** of goods). The project finds out *how reliably shipments arrive*, *what causes delays* and *where freight and insurance money goes*, using Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy).

---

## Table of Contents
1. [Business Context](#business-context)
2. [Problem Statement & Objectives](#problem-statement--objectives)
3. [Dataset](#dataset)
4. [Approach](#approach)
5. [Key Findings](#key-findings)
6. [Hypotheses Tested](#hypotheses-tested)
7. [Recommendations](#recommendations)
8. [Visualisations](#visualisations)
9. [Repository Structure](#repository-structure)
10. [How to Run](#how-to-run)
11. [Limitations](#limitations)
12. [Video Presentation](#video-presentation)
13. [Author](#author)

---

## Business Context
FedEx Logistics manages a complex global supply chain across many regions and countries. Effective management of purchase orders, shipment methods, vendor agreements (INCO terms) and delivery schedules ensures timely delivery, minimises freight costs and improves customer satisfaction. This analysis looks for bottlenecks and delays so that delivery timelines improve and costs fall.

## Problem Statement & Objectives
Delays and high freight or insurance costs hurt customer satisfaction and margins, but it is unclear **where** delays come from and **which factors** drive cost.

**Objectives**
- Improve on-time delivery: find the routes, modes, countries, vendors and contract terms with the highest late-delivery rate.
- Reduce cost: understand what drives freight and insurance cost.
- Check whether planned lead times and schedule dates are realistic.
- Identify data-capture gaps (weight, freight, PO dates).
- Answer the project's questions on team, shipment mode, country, lead time, INCO term and weight vs insurance with statistical evidence.

## Dataset
| Item | Detail |
|---|---|
| File | `SCMS_Delivery_History_Dataset.csv` |
| Size | 10,324 rows × 33 columns (one row = one shipment line item) |
| Period | 2006 – 2015 |
| Coverage | 43 destination countries, 73 vendors, 5 product groups (ARV medicines, HRDT test kits, etc.) |
| Duplicates | 0 |

**Main column groups**
- **Where / who:** Country, Managed By, Fulfill Via (Direct Drop / From RDC), Vendor, Manufacturing Site
- **Contract & transport:** Vendor INCO Term, Shipment Mode
- **Dates:** PQ First Sent, PO Sent to Vendor, Scheduled Delivery, Delivered to Client, Delivery Recorded
- **Product:** Product Group, Sub Classification, Item Description, Brand, Dosage, Dosage Form
- **Money & size:** Line Item Quantity, Line Item Value, Pack/Unit Price, Weight (kg), Freight Cost (USD), Line Item Insurance (USD)

**Engineered features:** `Delay_Days`, `Delivery_Status` (Early / On Time / Delayed), `Is_Delayed`, `Lead_Time_Days`, `Lead_Time_Bucket`, `Weight_kg`, `Freight_USD`, `Freight_per_Kg`, `Insurance_Pct_of_Value`, `Delivery_Year`, `Managed_By_Group`.

## Approach
1. **Know the data:** head, tail, shape, info, describe, duplicates, missing values, data dictionary.
2. **Clean (data wrangling):**
   - Parsed two different date formats; text placeholders (`Date Not Captured`, `Pre-PQ Process`, `N/A - From RDC`) became proper nulls.
   - Weight and Freight contained notes such as `See DN-304` – split into a numeric column plus a note column (not treated as zero).
   - Missing categories labelled, not deleted: Dosage → "Not Applicable" (missing exactly for test kits), Shipment Mode → "Unknown".
   - 4 impossible lead times (PO sent after delivery date) set to NaN.
3. **Visualise (UBM rule):** Univariate → Bivariate → Multivariate charts, each with *why this chart*, *insight* and *business impact*.
4. **Test statistically:** chi-square, Fisher exact, Mann-Whitney U and Spearman tests, plus a check that mode and INCO effects are not caused by route or year.
5. **Conclude:** findings, assumptions vs results, recommendations.

## Key Findings
| Area | Finding |
|---|---|
| Overall | **61.3%** of shipments arrive exactly on the scheduled date, **27.3%** early and **11.5%** late (median delay 12 days, worst 192 days) |
| Route | Shipments **From RDC** are late **17.2%** of the time vs **5.3%** for Direct Drop. RDC is 52% of volume but **78% of all late deliveries** |
| Trend | Late rate rose from **2.4% (2007–09)** to **15.8% (2010–14)**, almost entirely on the RDC route |
| Countries | Worst: Congo DRC 24.9%, Mozambique 18.4%, Zambia 15.8%, Zimbabwe 14.3% (Burundi 38.8% on a small sample). Best: Vietnam 0.9% |
| Vendors | Aurobindo, Cipla and Orgenics are late 13–14%; seven other major vendors are below 1.6% |
| Shipment mode | Air 9.6% late, Air Charter 11.5%, Truck 16.1%, Ocean 17.5%. Within Direct Drop orders Ocean is clearly worst (17.8% vs Air 5.1%) |
| INCO terms | FCA 1.0% and CIP 0.4% most reliable; EXW 5.0%; DDP 8.0% |
| Lead time | Delayed orders had *longer* planned lead time (median 107 vs 92 days); orders of 0–60 days are best (3.1% late) |
| Freight | Median freight per kg: Air ≈ USD 10, Air Charter 4.3, Truck 2.5, Ocean 1.7 |
| Insurance | About **0.16% of line value** (Spearman ρ = 0.99); weight matters only indirectly (ρ = 0.78) |
| What doesn't explain delay | Shipment size, value, weight and cost (all correlations with delay between −0.05 and 0.13) |

## Hypotheses Tested
| # | Question | Assumption | Result | Verdict |
|---|---|---|---|---|
| H1 | PMO-US vs field offices | PMO-US more punctual | 11.5% vs 1.7% late, but only 59 field shipments | Not supported |
| H2 | Shipment mode vs on-time delivery | Air most reliable | Air best overall, but Ocean worst and Truck's problem is the RDC leg | Partly right |
| H3 | Country vs delay | Some countries worse | 0.9% to 24.9% late (p < 0.001) | Supported |
| H4 | INCO term vs performance | DDP better than EXW | DDP 8.0% vs EXW 5.0% | Not supported |
| H5 | Lead time vs delay | Longer lead time = fewer delays | Delayed orders had longer lead times | Not supported |
| H6 | Weight vs insurance | Heavier = higher insurance | ρ = 0.78, but value is the real driver (ρ = 0.99) | Supported |

## Recommendations
1. **Fix the RDC route first** – matching the Direct Drop late rate (5.3%) would roughly halve late shipments overall.
2. **Run corridor programmes** for Congo DRC, Burundi, Mozambique, Zambia and Zimbabwe.
3. **Introduce vendor on-time scorecards** with targets and penalties.
4. **Prefer FCA / CIP terms** where cost allows; review DDP last-mile execution.
5. **Right-size modes and promise dates:** tighten padded Air Charter/Truck schedules; move heavy non-urgent cargo from Air to Truck/Ocean (about 75–83% cheaper per kg) with earlier ordering.
6. **Monitor orders with 61–90 day and 100+ day lead times** for early warning.
7. **Budget insurance at about 0.16% of line value.**
8. **Improve data capture** for weight, freight and PO dates.

## Visualisations
The notebook contains 20+ charts (bar, donut, histogram, line, stacked bar, box, scatter, heatmap, pair plot and an interactive Plotly treemap), grouped as:
- **Univariate:** transport mode, top countries, fulfilment route, value distribution, delay distribution, shipments per year
- **Bivariate:** delivery outcome by mode, INCO term, managing team, country, vendor, mode × route, delay by mode, freight by mode, lead time vs outcome, weight/value vs insurance, weight vs freight, late rate by year and route
- **Multivariate:** country × mode heatmap, correlation heatmap, pair plot, interactive treemap

## Repository Structure
```
FedEx-Logistics-EDA.ipynb/
├── FedEx_Logistics_EDA Final.ipynb   # Main analysis notebook (Google Colab)
├── SCMS_Delivery_History_Dataset.csv # Dataset
├── Fed-Ex.pdf                        # Project brief and evaluation criteria
├── Fedex Logistics EDA Video.mp4     # Video presentation
└── README.md                         # This file
```

## How to Run
**Option 1 – Google Colab (recommended)**
1. Click the *Open In Colab* badge at the top.
2. Choose **Runtime → Run all**.
3. If the CSV is not found, click *Choose files* in the upload box and select `SCMS_Delivery_History_Dataset.csv`.

**Option 2 – Locally**
```bash
git clone https://github.com/srimithratirupattur-byte/FedEx-Logistics-EDA.ipynb.git
cd FedEx-Logistics-EDA.ipynb
pip install pandas numpy matplotlib seaborn plotly scipy jupyter
jupyter notebook
```
Open the notebook and run all cells (keep the CSV in the same folder).

**Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy

## Limitations
- Each row is a shipment *line item*, not a whole consignment.
- Weight, freight and lead time are available for only 6,372, 6,198 and 4,588 rows, so those analyses describe those subsets.
- Statistical tests show association, not cause; mode, route and year are linked.
- Field offices have only 59 shipments (57 in 2013), so conclusions about them are tentative.
- Part of the 2010 jump in late deliveries may reflect how scheduled dates were recorded.

## Video Presentation
▶️ **Watch here:** [Fedex Logistics EDA Video](Fedex%20Logistics%20EDA%20Video.mp4)

## Author
Srimithra S
**Srimithra S**
GitHub: [@srimithratirupattur-byte](https://github.com/srimithratirupattur-byte)
