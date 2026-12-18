
# When Medical Deliveries Miss the Schedule

### A Data Story from the SCMS Delivery History Dataset (2006–2015)

**Author:** Tejaswini Patil  
**University:** Constructor University  
**Program:** M.Sc. Data Science for Society and Business  
**Module:** Visual Communication and Data Storytelling  
**Semester:** Fall 2026

---

## About the Project

Reliable delivery schedules are important in medical supply chains. Healthcare organizations, procurement teams, and logistics managers depend on timely deliveries of essential medical products.

This project analyzes 10,324 product line-item records from the Supply Chain Management System (SCMS) Delivery History Dataset, covering 2006–2015.

Using Python, descriptive analysis, and visual storytelling, the project explores differences in recorded delivery timing across fulfillment methods, years, destination countries, and line-item values.

The intended audience includes procurement professionals, supply chain managers, logistics analysts, and readers without a technical data science background.

## Research Question

**How did recorded delivery timing differ across fulfillment methods, years, destination countries, and line-item values between 2006 and 2015?**

The project examines four supporting questions:

1. How did delivery timing differ between Direct Drop and Regional Distribution Centers (RDCs)?
2. How did recorded late percentages change over time?
3. Which destination countries had higher recorded late percentages?
4. Were higher-value line items more frequently recorded as late?

## Dataset

| Attribute | Description |
|---|---|
| Dataset | SCMS Delivery History Dataset |
| Original data provider | USAID |
| Records | 10,324 |
| Original variables | 33 |
| Period | 2006–2015 |
| File format | CSV |
| Unit of analysis | Product line item |

**Public dataset source:**  
[Supply Chain Shipment Pricing Data — Kaggle](https://www.kaggle.com/datasets/apoorvwatsky/supply-chain-shipment-pricing-data)

The dataset contains information about medical products, fulfillment methods, destination countries, scheduled and actual delivery dates, and line-item values.

Each record represents a product line item, not necessarily an independent physical shipment.

## Key Findings

### 1. Overall Delivery Timing

Across all 10,324 records:

| Delivery status | Records | Percentage |
|---|---:|---:|
| Early | 2,814 | 27.26% |
| On time | 6,324 | 61.26% |
| Late | 1,186 | 11.49% |

The overall late percentage provides a useful starting point but hides important differences across delivery categories.

### 2. Fulfillment Methods Showed Different Late Rates

| Fulfillment method | Recorded late percentage |
|---|---:|
| Direct Drop | 5.26% |
| From RDC | 17.15% |

RDC records had more than three times the recorded late percentage of Direct Drop records.

![Delivery timing by fulfillment method](figures/delivery_methods.png)

### 3. Delivery Timing Patterns Changed Over Time

The difference between fulfillment methods was not constant.

In 2014:

- Direct Drop: 1.99% late
- From RDC: 37.37% late

Changes in exact delivery-date matches also raise questions about scheduling and data-recording practices.

### 4. Recorded Late Rates Varied Across Countries

Among countries with at least 100 line-item records:

| Country | Recorded late percentage |
|---|---:|
| Congo, DRC | 24.92% |
| Mozambique | 18.38% |
| Zambia | 15.81% |

These differences identify potential areas for further investigation rather than definitive country-level performance rankings.

### 5. Higher-Value Line Items Were More Often Recorded Late

- Lowest-value group: 6.79% late
- Highest-value group: 16.61% late

Higher-value line items were associated with higher recorded late percentages. This relationship does not establish causation.

### 6. Document-Level Comparison

An additional analysis grouped related line items into 7,030 document groups.

The recorded difference between fulfillment methods remained visible under this alternative measurement approach.

## Data Visualizations

The written report contains seven visualizations. The presentation focuses on four primary visualizations to communicate the central narrative.

| Visualization | Purpose |
|---|---|
| Overall delivery status | Establish the overall delivery timing pattern |
| Delivery timing by method | Compare Direct Drop and RDC |
| Late deliveries over time | Identify yearly changes |
| Exact delivery-date matches | Explore changes in recorded date agreement |
| Country comparison | Identify differences across destinations |
| Line-item value comparison | Examine the relationship between value and delivery timing |
| Document-group comparison | Examine whether differences remain after grouping related records |

All visualization files are stored in the `figures/` directory.

## Methodology

The analytical workflow includes:

1. Dataset loading and structural inspection.
2. Data quality and missing-value assessment.
3. Conversion of scheduled and actual delivery dates.
4. Calculation of delivery timing differences.
5. Classification of early, on-time, and late records.
6. Descriptive analysis across fulfillment methods, years, countries, and value groups.
7. Additional validation using delivery-document groups.
8. Visualization generation and interpretation.

### Delivery Timing Classification

Delivery timing was calculated as:

**Recorded actual delivery date − Scheduled delivery date**

- Early: Actual date before the scheduled date.
- On time: Actual and scheduled dates match.
- Late: Actual date after the scheduled date.

### Analytical Decisions

- Country comparisons include destinations with at least 100 records.
- Positive line-item values were divided into four approximately equal-sized groups.
- Seventeen nonpositive line-item values were excluded from the value-group analysis.
- Related records were grouped using fulfillment method and delivery-document number for additional validation.
- Document groups are not assumed to represent independently verified physical shipments.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Python 3.12 | Data analysis |
| pandas | Data preparation and transformation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Jupyter | Python code execution |
| Quarto | Reproducible website and written report |
| RevealJS | Narrative presentation |
| Git and GitHub | Version control and project delivery |

## Repository Structure

```text
DataStory_ProcurementSupplierAnalysis/
│
├── README.md
├── _quarto.yml
├── .gitignore
├── index.qmd
├── 01_data_exploration.qmd
├── presentation.qmd
├── presentation-theme.css
│
├── data/
│   └── SCMS_Delivery_History_Dataset_20150929.csv
│
├── figures/
│   ├── overall_delivery_status.png
│   ├── delivery_methods.png
│   ├── late_deliveries_over_time.png
│   ├── exact_date_matches_over_time.png
│   ├── country_late_delivery_rates.png
│   ├── product_value_late_delivery.png
│   └── document_group_comparison.png
│
└── _site/
    ├── index.html
    ├── 01_data_exploration.html
    ├── presentation.html
    └── Supporting website resources
```

The `_site/` directory is generated when the Quarto project is rendered.

## Main Project Files

| File | Description |
|---|---|
| `index.qmd` | Final written data story in article format |
| `01_data_exploration.qmd` | Technical appendix containing data preparation, calculations, validation, and visualization code |
| `presentation.qmd` | Narrative RevealJS slide deck |
| `presentation-theme.css` | Custom presentation styling |
| `_quarto.yml` | Website configuration and navigation |
| `data/` | Original dataset |
| `figures/` | Seven reproducible visualizations |
| `_site/` | Rendered HTML website and supporting resources |

## How to Reproduce the Project

### Requirements

- Python 3.12 recommended
- Quarto
- Git
- Jupyter
- pandas
- NumPy
- Matplotlib
- IPython

Install the required Python packages:

```bash
python -m pip install pandas numpy matplotlib ipython jupyter ipykernel
```

### Step 1: Clone the Repository

```bash
git clone https://github.com/teju98tawade-ops/DataStory_ProcurementSupplierAnalysis.git

cd DataStory_ProcurementSupplierAnalysis
```

### Step 2: Check the Dataset

Ensure the following dataset is available:

```text
data/SCMS_Delivery_History_Dataset_20150929.csv
```

If necessary, download the dataset from the public source listed above and place it inside the `data/` directory.

### Step 3: Reproduce the Analysis

```bash
quarto render 01_data_exploration.qmd --no-execute-daemon
```

This executes the analytical workflow and generates all seven visualization files.

### Step 4: Render the Complete Website

```bash
quarto render --no-execute-daemon
```

This generates the written report, technical appendix, and presentation.

### Step 5: Open the Results

| Generated file | Description |
|---|---|
| `_site/index.html` | Final written report |
| `_site/01_data_exploration.html` | Technical appendix and reproducible analysis |
| `_site/presentation.html` | Narrative presentation |

Alternatively, launch the website locally:

```bash
quarto preview --no-execute-daemon
```

## Reproducibility

The project separates the narrative report from the technical analysis.

The written report communicates the findings without displaying programming code. The technical appendix provides the underlying calculations, data preparation procedures, validation checks, and visualization code in collapsible code sections.

All seven visualizations can be regenerated from the original dataset.

## Limitations

- Records represent product line items rather than independent physical shipments.
- Recorded delivery-date differences do not explain the causes of delays.
- Scheduling and data-recording practices may have changed over time.
- Fulfillment methods and countries may differ in product mixes, routes, and order characteristics.
- The available records for 2015 cover only part of the year.
- The findings are descriptive and do not establish causal relationships.

The results describe recorded scheduled-versus-actual delivery-date differences rather than independently verified operational performance.

## Conclusion

The overall recorded late percentage of 11.49% hides substantial differences across fulfillment methods, years, destinations, and line-item values.

The central message is that one overall percentage does not tell the complete story. Visual analysis helps identify patterns and areas for further investigation, while additional operational evidence is required to understand their causes.

## Project Deliverables

The project includes:

1. **Written Report:** A detailed, nontechnical data story.
2. **Presentation:** A narrative RevealJS slide deck.
3. **Technical Appendix:** Reproducible data analysis and visualization code.
4. **Supporting Resources:** Original dataset and seven generated visualizations.

## AI Assistance

Generative AI was used as a supporting tool for project planning, report structuring, language refinement, and selected technical tasks.

The analytical findings are based on the original dataset, with the methodology and source code documented in the technical appendix.

## Data Attribution

United States Agency for International Development (USAID). (2015). *PEPFAR Supply Chain Management System (SCMS) Delivery History* [Dataset].

Public dataset copy: [Supply Chain Shipment Pricing Data — Kaggle](https://www.kaggle.com/datasets/apoorvwatsky/supply-chain-shipment-pricing-data).

---

Academic project developed for the Visual Communication and Data Storytelling module at Constructor University.
