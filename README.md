
# When Medical Deliveries Miss the Schedule

### A Data Story from the SCMS Delivery History Dataset (2006–2015)

**Author:** Tejaswini Patil
**University:** Constructor University
**Module:** Visual Communication and Data Storytelling

---

## About the Project

Reliable delivery schedules are important in medical supply chains. Healthcare organizations, procurement teams, and logistics managers depend on knowing when medical products are expected to arrive.

But what can historical delivery records tell us about delivery timing?

This project analyzes **10,324 product line-item records** from the Supply Chain Management System (SCMS) Delivery History Dataset, covering 2006–2015.

Using Python and data visualization, we explore differences in recorded delivery timing and communicate the findings through a narrative Data Story.

The intended audience includes supply-chain managers, procurement professionals, and logistics analysts.

## Research Question

**How did recorded delivery timing differ across fulfillment methods, destination countries, and line-item values?**

We also examine how these patterns changed across years.

The project focuses on four main questions:

1. Did recorded delivery timing differ between Direct Drop and Regional Distribution Centers (RDCs)?
2. How did late-record percentages change over time?
3. Which destination countries had higher recorded late percentages?
4. Were higher-value line items more frequently recorded as late?

## Dataset

**Dataset:** SCMS Delivery History Dataset
**Original data provider:** United States Agency for International Development (USAID)
**File:** `SCMS_Delivery_History_Dataset_20150929.csv`
**Records:** 10,324 product line items
**Period:** 2006–2015

Public dataset reference:

[Supply Chain Shipment Pricing Data — Kaggle](https://www.kaggle.com/datasets/apoorvwatsky/supply-chain-shipment-pricing-data)

The dataset contains information about medical products, fulfillment methods, destination countries, scheduled and actual delivery dates, and line-item values.

**Important:** Each row represents a product line item, not necessarily an independent physical shipment.

## Key Findings

### 1. Delivery Methods Showed Different Late Rates

The overall recorded late percentage differed considerably between fulfillment methods.

| Fulfillment method | Late records |
|---|---:|
| Direct Drop | 5.26% |
| From RDC | 17.15% |

RDC had more than three times the recorded late percentage of Direct Drop.

However, the fulfillment methods may differ in their products, destinations, and scheduling practices. This comparison does not establish that RDC caused delays.

### 2. Delivery Timing Patterns Changed Over Time

The difference between fulfillment methods was not constant.

In 2014:

- **Direct Drop:** 1.99% late
- **From RDC:** 37.37% late

The dataset also shows a sharp change in the percentage of RDC records with matching scheduled and actual delivery dates around 2010.

This raises questions about possible changes in delivery scheduling or data-recording practices.

### 3. Recorded Late Rates Varied Across Countries

Among countries with at least 100 line-item records:

| Country | Recorded late rate |
|---|---:|
| Congo, DRC | 24.92% |
| Mozambique | 18.38% |
| Zambia | 15.81% |

These differences can help identify destinations for further investigation. They should not be interpreted as definitive country-level performance rankings.

### 4. Higher-Value Line Items Were More Often Recorded Late

Line-item values were divided into four approximately equal-sized groups using positive values.

Across both fulfillment methods:

- **Lowest-value group:** 6.79% late
- **Highest-value group:** 16.61% late

Higher-value groups had higher recorded late percentages.

This is an association, not evidence that line-item value caused delivery delays.

## Data Visualizations

Four visualizations communicate the main findings.

| Visualization | Purpose |
|---|---|
| Delivery timing by method | Compare early, on-time, and late records for Direct Drop and RDC |
| Late records over time | Explore yearly changes by fulfillment method |
| Country comparison | Identify countries with higher recorded late percentages |
| Line-item value comparison | Explore the relationship between value groups and recorded late rates |

### Visualization 1: Fulfillment Methods

![Comparison of recorded delivery timing by fulfillment method](figures/delivery_methods.png)

The other three visualizations are available in the `figures/` folder and in the main Data Story report.

## Methodology

The analysis was developed using:

- **Python:** Data analysis
- **pandas and NumPy:** Data cleaning, transformation, and aggregation
- **Matplotlib:** Data visualization
- **Quarto:** Reproducible HTML report and RevealJS presentation

### Delivery Timing Classification

Delivery timing was calculated as:

**Recorded actual delivery date − scheduled delivery date**

Each record was classified as:

- **Early:** Actual date before the scheduled date
- **On time:** Actual and scheduled dates match
- **Late:** Actual date after the scheduled date

### Additional Analysis Decisions

- Country comparisons include countries with at least 100 line-item records.
- The line-item value analysis uses four groups based on positive values.
- Seventeen records with nonpositive line-item values were excluded from the value comparison.
- Delivery-document numbers were examined to identify repeated line items.

Grouping records by fulfillment method and delivery-document number produced **7,030 document groups**. These groups are not assumed to represent unique physical shipments.

## Repository Structure

```text
DataStory_ProcurementSupplierAnalysis/
|
|-- README.md
|-- _quarto.yml
|-- .gitignore
|
|-- index.qmd
|-- 01_data_exploration.qmd
|-- presentation.qmd
|-- presentation-theme.css
|
|-- data/
|   |-- SCMS_Delivery_History_Dataset_20150929.csv
|
|-- figures/
|   |-- delivery_methods.png
|   |-- late_deliveries_over_time.png
|   |-- country_late_delivery_rates.png
|   |-- product_value_late_delivery.png
```

### Main Project Files

- **`index.qmd`** — Final written Data Story in article format.
- **`01_data_exploration.qmd`** — Data preparation, calculations, validation, and visualization code.
- **`presentation.qmd`** — Eight-minute narrative slide deck.
- **`presentation-theme.css`** — Custom presentation styling.
- **`_quarto.yml`** — Quarto website configuration.
- **`figures/`** — Four saved visualizations used by the report and slides.

## How to Reproduce the Project

### Requirements

The project requires:

- Python 3
- Quarto
- Jupyter support for Python
- pandas
- NumPy
- Matplotlib
- IPython

Install the Python packages using:

```bash
python -m pip install pandas numpy matplotlib ipython ipykernel
```

### 1. Clone the Repository

```bash
git clone https://github.com/teju98tawade-ops/DataStory_ProcurementSupplierAnalysis.git

cd DataStory_ProcurementSupplierAnalysis
```

### 2. Check the Dataset

The analysis expects the following file:

```text
data/SCMS_Delivery_History_Dataset_20150929.csv
```

If the CSV is not included in the repository, obtain the dataset from the public source and place it in the `data/` folder with this filename.

### 3. Reproduce the Analysis and Charts

Run:

```bash
quarto render 01_data_exploration.qmd --to html
```

This executes the Python analysis and generates the four visualizations in the `figures/` folder.

### 4. Render the Complete Project

Run:

```bash
quarto render
```

This builds the Quarto website, including the report, analysis page, and slide deck.

### 5. Open the Results

After rendering, open the following generated files in a browser:

| File | Description |
|---|---|
| `_site/index.html` | Main Data Story report |
| `_site/01_data_exploration.html` | Analysis and calculations |
| `_site/presentation.html` | Narrative presentation |

The presentation uses Quarto RevealJS and includes speaker notes.

## Limitations

The findings are descriptive and should be interpreted carefully.

- The dataset contains product line items rather than independent physical shipments.
- Differences between scheduled and actual dates do not establish the reasons for delays.
- Scheduling and date-recording practices may have changed over time.
- Countries and fulfillment methods may have different product mixes, routes, and order characteristics.
- The available actual-delivery records for 2015 cover only part of the year.
- The relationships identified in the analysis do not establish causation.

The original dataset documentation also cautions against using the records to calculate definitive product- or country-level lead times.

The visualizations therefore describe **recorded scheduled-versus-actual delivery-date differences**, rather than independently verified operational performance.

## Conclusion

The analysis found an overall recorded late rate of **11.49%**, but this average hides important differences across fulfillment methods, years, countries, and line-item values.

The central message is:

**One overall percentage does not tell the complete story. Data visualization helps identify where to investigate, while additional operational evidence is needed to understand why the differences occurred.**

## Project Deliverables

This repository contains the two essential deliverables for the Visual Communication and Data Storytelling module:

1. **Written Data Story:** `index.qmd` — Quarto HTML report
2. **Narrative slide deck:** `presentation.qmd` — Quarto RevealJS presentation

The supporting analysis and reproducible chart code are provided in `01_data_exploration.qmd`.

## Data Attribution

United States Agency for International Development (USAID). (2015). *PEPFAR Supply Chain Management System (SCMS) Delivery History* [Dataset].

Public dataset copy: [Supply Chain Shipment Pricing Data on Kaggle](https://www.kaggle.com/datasets/apoorvwatsky/supply-chain-shipment-pricing-data).
