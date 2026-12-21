# Reconciliation and revision record • 9 December 2026

The PDF has 29 physical pages. The executive summary is page 2 and the analytical text occupies pages 3–22 inclusive. References start on page 23 and Appendix A starts on page 27. The PDF and Word file each contain seven figures. The rendered PDF is the pagination reference.

## Inventory reconciliation

| Year | Combustion CO₂ | Process CO₂ | Combustion CH₄ | Combustion N₂O | Process CH₄ | Gross covered total |
|---|---:|---:|---:|---:|---:|---:|
| 2022 | 34.290761 | 14.743187 | 0.071244 | 0.093317 | 0.005090 | 49.203600 |
| 2023 | 33.300295 | 14.930114 | 0.064354 | 0.089825 | 0.004912 | 48.389500 |
| 2024 | 33.166230 | 16.386424 | 0.063728 | 0.088332 | 0.005041 | 49.709757 |

Values are Mt. Methane and nitrous oxide are already expressed in CO₂ equivalent. The total is Mt CO₂e. All 35 years use DEU-CRT-2026-V1.0, submitted 15 April 2026. Category labels were checked in each annual file. The workbook CRT2026 sheet contains source filenames, SHA-256 digests and raw reported quantities. History contains unit and warming-potential conversions and the difference against the published totals. The CSV ledger gives every year and the change from the previous historical estimate. Blank prior process totals indicate missing observations in the preceding edition.

Sources: https://unfccc.int/documents/656483 and https://unfccc.int/sites/default/files/resource/NID2026_Germany.pdf (Table 178). For every year the raw combustion gases reproduce Table1!J17 and process gases reproduce Table2(I)!O28 within 0.0001 kt CO₂e. For 14 of the 15 NID observations, the component sum agrees with unrounded CRT process CO₂ within two tonnes. In 1990 the CRT aggregate and its detailed table both report 22.810293 Mt, while NID26 Table 178 reports 18.295436 Mt. The 4.514857 Mt discrepancy is disclosed on PDF page 5 and in History!P2. Its cause could not be established. The CRT is used consistently for the historical series. The included process CH₄ adds 0.005041 Mt CO₂e in 2024. The separately classified 2.C.7 steel N₂O is shown as a memo and excluded from both category totals. All historical inputs before 2024 are outside the budget debit period. Using the full precision 2024 CO₂ anchor leaves the 383.0 Mt accelerated cumulative result unchanged at one decimal place.

## Budget and procurement revision

Pages 2, 8 and 19–21 compare historical and updated national budgets and distinguish industrial delivery from climate compatibility. Page 17 ties the 2030 demand and capacity targets to buyer and mill decisions. Figure 4 includes the accelerated gross GHG pathway. The Evidence sheet calculates the alternative allocations, demand delivery stress, engineering and project comparisons and two hydrogen break-even prices.

## Arithmetic and file checks

All 10,776 Excel formula caches contain finite numbers. Six reconciliation differences are below 1e-8. Independent Python arithmetic reproduced 42 core scenario-year observations and all 19 accelerated annual direct CO₂ results. The fixed-ceiling and reallocation balances close. Resetting the acceleration and demand inputs reproduces the original target. The tests also check annual gross emissions and conditional removals, energy intensity, price-threshold differences and demand-savings attribution. 

Microsoft Excel desktop rebuilt the calculation dependencies and saved a validation copy initially containing no cached formula results. All 10,866 recalculated formula cells matched independent Python values within absolute tolerance 1e-8 or relative tolerance 1e-10. Maximum absolute difference across mixed units was 3.18e-12. All six Audit residuals were below 1e-8. The supplied workbook is the Excel-saved file. PDF page 5 compares the historical trend under both 1990 sources, page 10 tests joint private cost exposure and page 18 tests the 2030 requirement against three announced projects. Delivery!B2:B13 reproduces the results. Capacity is conditional on availability, yield and utilisation. The joint price cases are scenarios, not confidence intervals. Page 21 and Commissioning / OperatingCases now distinguish announced milestones, assumed ramp rates, a two-year Duisburg delay and gas use. Physical source records must be qualified before authorising furnace closures.
