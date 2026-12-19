# Healthcare Analytics Dashboard

NTI Advanced Data Analytics (2026) graduation project, built by a team of five on Synthea synthetic healthcare data.

The dataset simulates patients, encounters, claims, medications, procedures, providers and payers. We cleaned and modelled the data into a star schema, then built a Power BI report, two Tableau dashboards with a story, and a Python analysis notebook on top of it.

## Team and roles

| Team member | Work |
| --- | --- |
| Malak Youssif and Nourhan Ahmed | Data cleaning, data modelling, and the four Power BI dashboards |
| Dareen Elsayed and Clara Ehab | The Python analysis |
| Basnt Ibrahim | The two Tableau dashboards and the story |

## What is in the repo

| Folder | Contents |
| --- | --- |
| `powerbi/` | Screenshots of the Power BI report |
| `tableau/` | Screenshots of the two Tableau dashboards and the Tableau workbook (`.twb`) |
| `python/` | The Python analysis notebook |
| `data-model/` | The star schema used by the Power BI report |

## The data model

The Power BI report uses a star schema built from the Synthea CSV export. `encounters`, `claims`, `claims_transactions` and `procedures` are the fact tables. `patients`, `providers`, `organizations`, `payers`, `conditions` and a `Calendar` date table are the dimensions.

![Star schema](data-model/star-schema.jpeg)

## Power BI report

The report is called *Healthcare Enterprise System* and opens on a home page that links to each section. Screenshots of the pages are below.

### Home

![Home page](powerbi/01-home.jpeg)

Navigation page for the report.

### Cost Overview

![Cost overview](powerbi/02-cost-overview.jpeg)

Cost over time, cost by encounter class, financial exposure per encounter class, and the relationship between risk score and cost. Headline figures on the page: 16.81M total cost, 6K encounters, 3K average cost per encounter, 74% coverage rate and 4.35M uncovered cost.

### Claims and Insurance

![Claims and insurance](powerbi/03-claims-and-insurance.jpeg)

Claims financial flow, the split of claims by status, and payer coverage against financial exposure. Headline figures: 9K claims, 16M in charges, 16M in payments, 100% payment realization rate.

### Patients and Conditions

![Patients and conditions](powerbi/04-patients-and-conditions.jpeg)

Disease cost ranking, patients by age and county, and a breakdown of medical reviews and vitals. Headline figures: 94.44% chronic patients, 143.26K average out-of-pocket cost, 1.69 average conditions per patient.

The report also has a Provider and Organization page.

## Tableau dashboards

### Provider Utilization and Workforce Productivity

![Provider utilization](tableau/01-provider-utilization-and-workforce-productivity.jpeg)

Encounter demand forecast, provider workload and stress, cost differences between specialties, and providers grouped by workload category.

### Facility Capacity and Regional Coverage

![Facility capacity](tableau/02-facility-capacity-and-regional-coverage.jpeg)

Geographic coverage of encounters, encounters against claim cost per hospital, a seasonal workload heatmap, the most strained hospitals and the distribution of encounter classes.

The Tableau workbook is `tableau/healthcare-dashboards.twb`.

## Python analysis

`python/healthcare-analysis.ipynb` covers descriptive statistics, outlier analysis with the IQR method, payer performance, correlation analysis, time series forecasting, classification, regression, clustering and NLP.

The notebook reads the Synthea CSV export from a local folder. The export is not included here because of its size; it is available from [Synthea](https://synthea.mitre.org/).

## Tools

Power BI (Power Query, DAX), Tableau, Python (pandas, NumPy, matplotlib, seaborn, scikit-learn), SQL.
