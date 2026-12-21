# German steel sector decarbonization roadmap (to 2045)

A quantitative modeling study evaluating decarbonization pathways for Germany's steel sector toward 2045 climate neutrality. The work started as a Master's seminar paper and combines a formula-driven Excel workbook, historical emissions decomposition, marginal abatement cost modeling, and reconciliation checks against public institutional sources such as UBA and IEA.

> Status note: All pathway outputs, costs, and timelines in this repository are modeled projections built from secondary/public datasets for academic analysis. They do not represent verified commitments or realized emissions cuts by individual producers.

## Headline results

Before publishing, replace these lines with verified outputs from `Steel_roadmap_commissioning.pdf`:

- Baseline year and emissions: `[e.g., YYYY, XX MtCO2e]`
- Projected 2045 emissions under main transition scenario: `[XX MtCO2e]`
- Primary levers driving historical change (LMDI): `[Activity / Structure / Intensity effects]`
- Modeled abatement cost range (MACC): `[EUR XX to EUR XX per tCO2]`

## Model and methods

- **Excel quantification workbook (`model/Steel_model_commissioning.xlsx`):** 27 worksheets containing 10,866 formula cells. Over 80% of the formulas live on the `Calculations` tab, alongside dedicated `MACC` and `Scenarios` sheets plus static reference tabs.
- **Process routes modeled:** Blast furnace (BF), direct reduced iron including hydrogen-based DRI (H2-DRI), and electric arc furnace (EAF).
- **Emissions driver decomposition:** Additive Logarithmic Mean Divisia Index (LMDI) decomposition applied to historical steel-sector emissions.
- **Cost-benefit analysis:** Marginal Abatement Cost Curve (MACC) evaluation measured in EUR/tCO2 across competing abatement options.
- **Sensitivity testing:** Scenario blocks varying assumptions such as production output and scrap availability to test how DRI and EAF pathways respond.
- **Data reconciliation:** Cross-checks and evidence logs comparing model inputs and comparative literature sources.

## Repository structure

```text
.
├── model/
│   └── Steel_model_commissioning.xlsx      # 27-tab workbook, 10,866 formula cells
├── report/
│   └── Steel_roadmap_commissioning.pdf     # Full roadmap report
├── docs/
│   ├── Inventory_reconciliation.csv        # Structured inventory check
│   ├── Reconciliation.md                   # Accounting boundary and reconciliation notes
│   ├── Comparative_review.md               # Cross-study comparison
│   └── Steel_review_evidence.md            # Source verification log
├── figures/
│   ├── Figure_1.png
│   ├── Figure_2.png
│   ├── Figure_3.png
│   ├── Figure_4.png
│   ├── Figure_5.png
│   ├── Figure_6.png
│   └── Figure_7.png
├── scripts/                                # Add Python plotting scripts + requirements.txt
└── README.md
