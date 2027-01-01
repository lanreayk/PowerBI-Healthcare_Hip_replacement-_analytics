
# Hospital Resource Analytics & Decision-Support Dashboard
## ![](healthcare.png)
# Power BI | DAX | Power Query | Healthcare Analytics

This project explores hospital utilization, patient complexity, hospitalization costs, and scenario-based resource planning through an interactive four-page Power BI dashboard
## Project Overview

This project presents an interactive, four-page Power BI dashboard designed to support exploratory healthcare resource analytics, hospital utilization assessment, case-mix analysis, financial benchmarking, and scenario-based resource planning.

Using a historical dataset obtained from my Datacamp health analytics professional training certification containing 26,594 hip replacement discharge records from New York State hospitals in 2016, the project demonstrates how clinical, operational, and financial information can be transformed into actionable analytical insights.

Healthcare administrators need reliable analytical tools to understand:
Hospital service utilization
Patient complexity and resource consumption
Differences in hospitalization costs
Facility-level performance
Potential opportunities for capacity planning

## Project Objectives

The project addresses five analytical objectives:

1. Analyze hospital discharge volumes and inpatient resource utilization.
2. Benchmark hospital activity and length-of-stay performance.
3. Examine relationships between patient complexity and hospitalization costs.
4. Investigate cost distributions across demographic and severity groups.
5. Develop an interactive scenario model to explore hypothetical reductions
   in inpatient resource requirements.

## Technologies and Analytical Methods

**Business Intelligence**
- Microsoft Power BI
- Interactive dashboards
- Data visualization
- KPI development

**Data Preparation**
- Power Query
- Data cleaning and transformation
- Data categorization
- Data quality assessment

**Quantitative Analytics**
- DAX measures
- Descriptive statistics
- Healthcare utilization analysis
- Case-mix analysis
- Performance benchmarking
- Scenario modelling
- What-if parameters

## Dataset Overview

The dataset contains historical hospital discharge information
associated with hip replacement procedures.

| Dataset Characteristic 
| Reporting year :2016 
| Geographic coverage: New York State, USA 
| Records: 26,594 
| Variables: 30 
| Healthcare facilities= 151 
| Clinical focus: Hip joint replacement

### Key Variables

- Hospital and health service area
- Patient age group
- Length of stay
- Severity of illness
- Risk of mortality
- Patient discharge disposition
- Hospitalization costs
- Hospital charges

The dataset provides opportunities to examine relationships between
clinical complexity, service utilization, and financial resource consumption

## Dashboard Features

Page 1: Executive Overview

![](firstpage.png)

Provides high-level insights into hospital discharges, length of stay, inpatient days, hospitalization costs, and patient severity.
it provides Provides a consolidated overview of:

- Total hospital discharges
- Average length of stay
- Total inpatient days
- Total hospitalization costs
- Average cost per discharge
- Regional discharge distribution
- Patient severity distribution

Page 2: Hospital Utilization

![](page2.png)

Enables comparisons of hospital activity, inpatient resource consumption, and length-of-stay patterns across facilities and regions.

Key features include:

- Hospital-level discharge benchmarking
- Average length-of-stay comparisons
- Total inpatient days by facility and region
- Length-of-stay distribution
- Extended-stay analysis

This page helps identify variation in resource consumption and areas
requiring further investigation.

Page 3: Case-Mix & Cost Analytics

![](page3.png)

Examines relationships between patient severity, length of stay, age groups, and hospitalization costs.
Key features include:

- Average cost versus length of stay by severity
- Average cost per discharge by age group
- Total hospitalization costs by severity
- Hospitalization cost distribution
- High-severity discharge indicators

The analysis demonstrates how clinical and financial information can be
combined to support exploratory healthcare resource assessment.

Page 4: Resource Planning & Scenario Analysis

![](Picture4.png)

Implements an interactive What-if model allowing users to explore hypothetical reductions in length of stay and their potential effects on inpatient-day requirements.
Users can select:

- 0% reduction
- 5% reduction
- 10% reduction
- 15% reduction

The dashboard dynamically recalculates:

- Projected inpatient days
- Potential inpatient days released
- Projected average length of stay
- Estimated daily capacity equivalent
- Regional and facility-level scenario impacts

These scenarios demonstrate how quantitative modelling can support
exploratory resource-planning discussions.


## Technical Implementation

Power Query for data preparation and transformation
DAX for analytical measures and KPIs
Interactive Power BI visualizations
Hospital performance benchmarking
Cost and severity categorization
What-if parameters
Scenario-based resource modelling

## Key Analytical Findings

The following descriptive results were obtained from the unfiltered dataset.

| Indicator | Result |
|---|---:|
| Hospital discharges | 26,594 |
| Average length of stay | 2.67 days |
| Total inpatient days | 71,000 |
| Average cost per discharge | Approximately $20,987 USD |
| High-severity discharges | 1,329 |
| High-severity percentage | Approximately 5.0% |

### Patient Complexity and Resource Consumption

The dashboard enables comparisons of hospitalization duration and costs
across patient severity categories.

These comparisons help investigate whether differences in patient complexity
are associated with differences in resource consumption.

### Hospital Performance Variation

Facility-level benchmarking provides a way to examine differences in
discharge volume, inpatient days, and average length of stay.

Such comparisons can help identify areas for further analysis.

### Resource Planning Scenarios

Under a hypothetical 15% proportional reduction in recorded inpatient days:

- Baseline inpatient days: 71,000
- Projected inpatient days: 60,350
- Hypothetical inpatient days released: 10,650
- Average daily capacity equivalent: approximately 29.2

These results are scenario outputs, not predictions of achievable
clinical improvements or actual available beds.

## Methodology

The analytical workflow consisted of:

1. Importing hospital discharge data into Power BI.
2. Reviewing data quality and variable types.
3. Transforming and categorizing data using Power Query.
4. Developing DAX measures for utilization and financial indicators.
5. Building interactive reports and hospital benchmarking visualizations.
6. Implementing What-if parameters for scenario modelling.
7. Testing filtering interactions and scenario calculations.
8. Designing a consistent corporate reporting interface.

## Data Limitations

The dataset represents historical New York State hip replacement discharges from 2016.
The scenario model is illustrative and does not establish clinically achievable reductions, actual bed availability, staffing requirements, or financial savings. Staffing requirements cannot be directly calculated. Scenario results depend on simplified proportional reduction assumptions. The model does not establish clinical feasibility or financial savings.
## Author

**Yusuf Ahmed**
