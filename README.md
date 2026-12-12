# Japan SDG indicators

43 observations from a workbook downloaded manually from the UN SDG Global Database. No automated extraction was used.

| Addition | Description |
|---|---|
| `data.xlsx` | Unmodified input: observation sheets and code dictionary. |
| `data_cleaned.xlsx` | Numeric values and bounds; original rows and source notes retained. |
| `workbook_audit.xlsx` | Missing-year coverage, source notes, conversion log, and numeric tables. |
| `workbook_inspection_cleaning.ipynb` | Executed inspection and cleaning, with reconstructed steps labeled. |
| `visualize_sdg_indicators.ipynb` | Executed code that regenerates both charts. |
| `visualizations/goal3_mortality.png` | Mortality by sex at observed years, with supplied bounds. |
| `visualizations/goal8_injuries.png` | Injury rates separated by severity and source. |
| `requirements.txt` | Packages required to run the notebooks. |

From the repository root, run `python -m pip install -r requirements.txt` and `jupyter notebook`. Run the inspection notebook before the plotting notebook. The audit workbook is an included snapshot.

No gaps are filled, rates summed, or source definitions combined. The Goal 3 bounds have no stated confidence level. Verify applicable redistribution terms before publishing the workbooks publicly.

![Goal 3 chart](visualizations/goal3_mortality.png)

![Goal 8 chart](visualizations/goal8_injuries.png)
