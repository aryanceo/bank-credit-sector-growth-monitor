# Bank Credit Sector Growth Monitor (RBI Data)

An AI-assisted financial analytics project built in Python and Google Colab to track, compare and visualise sector-wise bank credit growth in India using Reserve Bank of India (RBI) sectoral lending data.

Developed as part of the **MBA Applied Finance (2026–27) Generative AI & Data Analytics Industry Capstone Project** at **Chitkara Business School**.

## Project Overview

This project monitors how Indian bank credit grows across agriculture, industry, services and personal loans. It goes beyond raw numbers, with a focus on data quality checks, verification against RBI figures and clear findings for decision-makers.

## Key Objectives

- **Sector-Wise Credit Analysis:** Track outstanding bank lending across the four main sectors and their sub-sectors.
- **Year-on-Year (YoY) Comparisons:** Calculate annual growth and check it against RBI's reported rates.
- **Shift & Momentum Detection:** Identify sectors where credit growth is speeding up or slowing down.
- **Percentage-Point Change Analysis:** Measure how growth rates changed between October 2025 and October 2026 (in the report).
- **Credit Monitoring Dashboard:** Present size, share and growth in one four-chart view.

## Key Findings (year to 31 May 2026)

- Non-food bank credit reached **₹213.79 lakh crore**, up **17.4%**.
- **Services** grew fastest (**20.4%**) and added the most new credit (**₹10.25 lakh crore**).
- **Personal loans** remained the largest sector (**₹70.15 lakh crore**, up 15.4%).
- Lending to **NBFCs** made up **51%** of the services increase.
- **Loans against gold jewellery** grew **105.5%**.

## Data Source

- **Source:** Reserve Bank of India (RBI), Sectoral Deployment of Bank Credit (Handbook Table 168 and Bulletin Table 15)
- **Domain:** Banking & Credit Analytics (India)
- **Coverage:** 451 rows, 41 categories, 11 reporting dates from 25 July 2025 to 31 May 2026
- **Unit:** ₹ crore (provisional figures)

## Tech Stack & Methodology

- **Environment:** Google Colab / Jupyter Notebook (`.ipynb`)
- **Language:** Python (Pandas, NumPy, Matplotlib, Seaborn)
- **Core Workflow:** Data loading & cleaning → Growth and share calculations → Verification against RBI → Visualisation & dashboard → Insights
- **AI Assistance:** Generative AI (Google Gemini, ChatGPT, Perplexity, NotebookLM and Claude) used for code, research, checking and drafting. Growth rates were recalculated and matched RBI's reported rates to within 0.05 percentage points for the four main sectors.

## Repository Contents

```
├── data/
│   ├── RBI_Credit_Monitor_Consolidated_Final.csv    # Main dataset used by the notebook
│   ├── RBI_Sectoral_Credit_Monthly_Long.csv         # One row per category and date
│   ├── RBI_Sectoral_Credit_Monthly_Wide.csv         # One column per date
│   ├── RBI_Sectoral_Bank_Credit_Monitor.xlsx        # Table 15, October 2026 rates and method notes
│   └── rbi_dbie_sectoral_handbook_data.csv          # Register of RBI sources
├── notebooks/
│   └── Bank_Credit_Sector_Growth_Monitor.ipynb      # Main analysis & dashboard notebook
├── report/
│   └── 2620982538_Aryan_Assessment_2.docx           # Research brief with prompt log
├── visuals/                                         # Charts
├── requirements.txt                                 # Python libraries
└── README.md                                        # Project documentation
```

## Limitations

- Sector data covers selected banks with about 95% of non-food credit, so the four sectors do not add up to the total.
- Reporting dates are not evenly spaced, so changes between dates are not monthly growth.
- Priority-sector rows overlap the main sectors and should not be added to them.
- Credit growth does not measure bad-loan risk.

## Disclaimer

This is an academic project. It is not an official RBI publication or lending advice.
