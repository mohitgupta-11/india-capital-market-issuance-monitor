# India Capital Market Issuance Monitor (FY2024–25 & FY2025–26)

An end-to-end, SEBI-reconciled primary market tracker quantifying how Indian corporates raised **₹13.62 lakh crore** in FY2025–26 compared to FY2024–25 across equity and debt routes. Built as an MBA Applied Finance capstone project, this repository combines a reproducible **Google Colab (Python)** data pipeline, **NotebookLM** source grounding, and a transparent **AI & Data Auditing Log** to deliver investment-banking-grade capital markets intelligence.

## Core Research Question
How much capital did India's primary market raise in FY2025–26 vs. FY2024–25, and did Indian corporates genuinely shift from debt to equity once overlapping subtotals, label-swapped bulletin rows, and mega-deal distortions are removed?

## Key Analytical Findings
* **Debt vs. Equity Shift:** Total primary market mobilization reached **₹13.62 lakh crore** in FY2025–26 (**-4.4% YoY**). Equity grew **+4.9%** to **₹4.51 lakh crore**, while Debt contracted **-8.4%** to **₹9.11 lakh crore**—signaling a relative tilt toward equity rather than an across-the-board fundraising boom.
* **Internal Route Switching:** Preferential Allotments surged **+76.3%** and Rights Issues jumped **+134.2%**, while Qualified Institutional Placements (QIPs) fell **-50.0%**.
* **Issue Count vs. Amount Divergence:** Deal activity expanded even as average ticket sizes shrank—Public Equity issue counts rose **+14.0%** while total amount edged down **-0.9%**; Private Debt placements grew **+16.0%** in count while total amount fell **-8.8%**.
* **Adani Enterprises Rights Issue Distortion:** Adani Enterprises' **₹24,930 crore** partly paid rights issue alone accounted for **54.0%** of total FY2025–26 rights volume. Excluding this single promoter-anchored transaction (**73.97% promoter holding**) drops headline rights issue growth from **+134.2%** to just **+7.7%**.

## Data Pipeline & AI Auditing Highlights
* **Reproducible Python Workflow (`SEBI_Basic_Analysis.ipynb`):** Loads raw regulatory data as text to prevent silent formatting coercion, flags missing cells as `not found` without estimating, runs `assert` reconciliation checks, and exports audit-ready CSVs (`sebi_clean.csv`, `correction_log.csv`, `chart_summary.csv`).
* **Audited Corrections Log:** Documented and resolved real errors in both source tables and AI outputs—including swapped QIP/Preferential row labels in SEBI's March/July 2026 bulletins, an overstated deal-count wording in NotebookLM, a QIP vs. Debt driver misattribution in Claude, and the FY2024–25 public debt gap (reconciled via SEBI Annual Report 2025–26 at **43 issues, ₹8,149 crore**).

## Repository Contents
* `Capital_Market_Issuance_Monitor_2620982646.docx` — Full industry-ready capstone report, reconciliation tables, prompt evolution log, and source quality assessment.
* `SEBI_Basic_Analysis.ipynb` — Google Colab notebook containing the cleaning, verification, and assertion pipeline.
* `sebi_clean.csv` / `correction_log.csv` / `chart_summary.csv` — Cleaned and audited data outputs *(add if uploading raw CSVs)*.

## Sources & References
* **Primary Regulatory:** SEBI Annual Report 2025–26 (Chapters 1 & 3), SEBI Monthly Bulletins (2025–2026).
* **Statutory Filings:** Adani Enterprises Rights Issue Filings & FAQs.

## Author
* **Mohit Gupta** (Roll No: `2620982646`, Group 7)
* **Program:** MBA in Applied Finance (2026), Chitkara Business School, Punjab — Track 9: Capital Market Activity Tracker
