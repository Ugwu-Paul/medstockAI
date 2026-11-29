# MedStock AI — Regional Health System Triage & Near-Expiry Medication Rescue

**Team MedStock AI:** [Emmanuella](https://emmanuellaadio.vercel.app/), Paul, Ramadan  
**Event:** 10Alytics Global Hackathon 2026 | Track 1: Health  
**Interactive Prototype:** [View MedStock AI Figma Prototype](https://www.figma.com/proto/REzvdaNFCkh8Z1WrSUxLpQ/MedStock-AI?node-id=88-61&p=f&t=4FoYSF6Ayk24jwbA-1&scaling=contain&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=88%3A61&show-proto-sidebar=1)

Explore the prototype across three flows:
  - **Board:** For health board members. See how many of the 212 regions are
    under high strain, browse every region's strain, recovery and efficiency,
    open a region's history from 2018 to 2024, follow suggested rescues of
    expiring medicine, and see the money and waste saved.
  - **Pharmacist Mobile:** For the pharmacist, on a phone. Check stock and
    expiry dates, get alerts and notifications, review a rescue suggestion and
    approve or decline it, and add new stock by scanning a medicine box.
  - **Pharmacist Desktop:** The same pharmacist tools as the mobile flow, laid
    out for a larger screen.

---

## Overview

**MedStock AI** helps health boards identify which health regions remain under acute post-pandemic strain and safely redistributes near-expiry medication batches from low-strain regions to high-strain, slow-recovery priority regions before stock expires.

> **Data Disclaimer:** All regional performance figures come from the official 10Alytics Challenge dataset (simulated). SKU-level inventory, expiry windows, procurement savings, and waste metrics are a separate **Simulated example** built on top of our official 2024 region scores and are never presented as empirical findings.

---

## Key Findings & Simulation Results

### 1. Regional Health System Analysis (212 Regions, 2018 Q1–2024 Q4)
* **Asymmetric Recovery:** Average ICU occupancy has returned to pre-pandemic levels (**72.2%** in 2023–2024 vs. **72.3%** pre-pandemic), but elective waiting times remain elevated (**12.2 weeks** vs. **9.2 weeks**) and 4-hour emergency care performance lags (**70.3%** vs. **81.1%**).
* **Composite Scoring:** Each region is scored on **2024 Strain** (tertile cutoffs: `43.0` and `56.2`), **Pandemic Recovery** (share of peak damage undone), and **Resource Efficiency** (OLS regression residuals controlling for log spend, staff, beds, and disease prevalence; $R^2 = 0.44$).
* **34 Priority Regions:** Regions with **High Strain (> 56.2)** and **Weakest-Third Recovery ($\le 65.32$)** are flagged `Priority == TRUE` to receive medication transfers first (led by the United Kingdom with 12 regions).

### 2. Simulated MedStock Rescue Impact (75% Transfer Rule)
* **Inventory Monitored:** 20,350 units across 12 medication batches (**5,100 Red** under 30 days, **10,700 Amber** 30–60 days, **4,550 Green** over 60 days).
* **Urgent Transfers Executed:** Moving **75%** of Red batches (**3,825 units**, retaining 25% as a local sender safety buffer) from Low-strain regions to High-strain priority regions (`GBR-R04`, `GBR-R07`, `GBR-R02`, `GBR-R05`) with mandatory pharmacist approval:
  * **Procurement Cost Avoided:** **$31,020 USD** *(Simulated example)*
  * **Clinical & Packaging Waste Avoided:** **172.1 kg** *(exact: 172.125 kg; Simulated example)*

---

## Visualizations & Prototype

* **Interactive UI Flow:** [MedStock AI Figma Prototype](https://www.figma.com/proto/REzvdaNFCkh8Z1WrSUxLpQ/MedStock-AI?node-id=88-61&p=f&t=4FoYSF6Ayk24jwbA-1&scaling=contain&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=88%3A61&show-proto-sidebar=1)

![Average Across 212 Regions — Quarterly Health Trends](visuals/chart_quarterly_health_trends.jpg)

![Simulated MedStock Inventory by Expiry Window](visuals/chart_medstock_inventory_expiry.png)

![Simulated MedStock Rescue Impact](visuals/chart_medstock_rescue_impact.png)

---

## Repository Structure

```text
MedStock-AI/
├── README.md
├── requirements.txt
│
├── data/
│   ├── raw/
│   │   ├── CHALLENGE_BRIEF.docx
│   │   ├── DATA_DICTIONARY.md
│   │   ├── country.csv
│   │   ├── date.csv
│   │   ├── fact_health_performance.csv
│   │   ├── health_system.csv
│   │   └── workforce.csv
│   │
│   ├── processed/
│   │   ├── master_table.xls
│   │   └── region_scores.xlsx
│   │
│   └── simulated/
│       ├── medstock_simulated_inventory.csv
│       └── medstock_rescue_matches.csv
│
├── notebooks/
│   ├── 01_build_master_and_scores.ipynb
│   └── 02_medstock_rescue_simulation.ipynb
│
├── visuals/
│   ├── chart_quarterly_health_trends.jpg
│   ├── chart_medstock_inventory_expiry.png
│   └── chart_medstock_rescue_impact.png
│
└── report/
    ├── MedStock AI Methods and Results Report.pdf
    └── MedStock AI Methods and Results Report.docx
