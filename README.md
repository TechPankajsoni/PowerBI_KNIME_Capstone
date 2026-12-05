\# 🏨 HOTEL BOOKING INTELLIGENCE AND PREDICTIVE ANALYTICS



\## Power BI \& KNIME Capstone Project



!\[Power BI](https://img.shields.io/badge/Power\_BI-Business\_Intelligence-yellow)

!\[KNIME](https://img.shields.io/badge/KNIME-Machine\_Learning-orange)

!\[GitHub](https://img.shields.io/badge/GitHub-Repository-black)

!\[Status](https://img.shields.io/badge/Project-Implemented-green)



\---



\## 👨‍💻 ABOUT ME



| Information | Details |

|---|---|

| Name | PANKAJ SONI |

| Roll Number | 2601940058 |

| University | K.R. Mangalam University |

| Programme | MCA (Artificial Intelligence \& Machine Learning) |

| Semester | I |

| Section | A |

| Subject | Data Analysis with Power BI \& KNIME |

| Subject Code | SECSE001 |

| Instructor | Jyoti Yadav |

| Coordinator | Ritu Devi |

| Academic Year | 2026–2027 |



\---



\## 📌 PROJECT OVERVIEW



The Hotel Booking Intelligence and Predictive Analytics project

is designed to analyse hotel booking patterns, customer behaviour,

booking cancellations, estimated revenue and future booking demand.



This project integrates Microsoft Power BI and KNIME Analytics

Platform to transform raw hotel booking data into meaningful

business insights using interactive dashboards, statistical analysis,

forecasting and machine learning techniques.



This repository represents my academic work as part of a team

capstone project at K.R. Mangalam University.



\---



\## 🎯 PROJECT OBJECTIVES



\- Clean and transform real-world hotel booking data.

\- Perform data preprocessing and validation.

\- Develop interactive Power BI dashboards.

\- Create business intelligence KPIs using DAX.

\- Analyse hotel booking cancellation patterns.

\- Compare City Hotel and Resort Hotel performance.

\- Forecast future hotel booking demand.

\- Perform exploratory data analysis using KNIME.

\- Predict booking cancellations using Decision Tree.

\- Perform customer booking segmentation using K-Means.

\- Automate analytical workflows.

\- Generate meaningful business recommendations.



\---



\## ❓ BUSINESS QUESTIONS



1\. What are the major booking trends and cancellation patterns

&#x20;  across City Hotels and Resort Hotels?



2\. How can machine learning predict whether a hotel booking

&#x20;  will be cancelled?



3\. How can forecasting and customer segmentation help hotel

&#x20;  management improve business planning and decision-making?



\---



\## 🛠️ TOOLS AND TECHNOLOGIES



| Tool | Purpose |

|---|---|

| Microsoft Power BI Desktop | Interactive dashboard development |

| Power Query | Data cleaning and transformation |

| DAX | Measures and business calculations |

| DAX Studio | Cleaned dataset export |

| KNIME Analytics Platform | Data analytics and machine learning |

| Decision Tree | Classification |

| K-Means | Clustering |

| CSV | Dataset and result storage |

| Git | Version control |

| GitHub | Project hosting |



\---



\## 📊 DATASET INFORMATION



The project uses the Hotel Booking Demand dataset containing

historical booking information for City Hotels and Resort Hotels.



| Attribute | Details |

|---|---|

| Dataset | Hotel Booking Demand |

| Cleaned Records | 87,396 |

| Cleaned Columns | 38 |

| Historical Period | 2015–2017 |

| Hotel Types | City Hotel and Resort Hotel |

| Classification Target | is\_canceled |

| Dataset Format | CSV |



\### Important Dataset Attributes



\- Hotel Type

\- Booking Cancellation Status

\- Lead Time

\- Arrival Date

\- Adults

\- Children

\- Babies

\- Market Segment

\- Distribution Channel

\- Average Daily Rate

\- Previous Cancellations

\- Booking Changes

\- Special Requests

\- Total Guests

\- Total Nights



\---



\## 📂 PROJECT STRUCTURE



```text

PowerBI\_KNIME\_Capstone/

│

├── 2601940058\_Capstone\_Report.pdf

├── Cleaned\_Data.csv

├── Clusters.csv

├── hotel\_bookings(uncleaned).csv

├── Hotel\_Bookings\_Cleaned.csv

├── KNIME-CAPSTONE-2601940058.knwf

├── POWER\_BI\_TEAM\_CAPSTONE.pbix

├── Predictions.csv

├── Query1.dax

└── README.md

```



\---



\## 🔄 PROJECT WORKFLOW



```text

Raw Hotel Booking Dataset

&#x20;           |

&#x20;           v

Power Query Data Cleaning

&#x20;           |

&#x20;           v

Data Transformation

&#x20;           |

&#x20;           v

Power BI Data Modelling

&#x20;           |

&#x20;           v

DAX Measures and KPIs

&#x20;           |

&#x20;           v

Interactive Dashboards

&#x20;           |

&#x20;           v

Booking Demand Forecasting

&#x20;           |

&#x20;           v

Cleaned Dataset Export

&#x20;           |

&#x20;           v

KNIME Data Preparation

&#x20;           |

&#x20;           v

Exploratory Data Analysis

&#x20;           |

&#x20;           +----------------------+

&#x20;           |                      |

&#x20;           v                      v

&#x20;     Decision Tree             K-Means

&#x20;           |                      |

&#x20;           v                      v

&#x20;     Predictions.csv          Clusters.csv

&#x20;           |                      |

&#x20;           +----------+-----------+

&#x20;                      |

&#x20;                      v

&#x20;       Business Insights and Recommendations

```



\---



\## 📚 UNIT 1 — DATA PREPARATION



Data cleaning and transformation were performed using

Power Query and KNIME Analytics Platform.



\### Operations Performed



\- Imported the original hotel booking dataset.

\- Examined dataset structure.

\- Identified missing values.

\- Handled missing values.

\- Removed duplicate records.

\- Corrected data types.

\- Created calculated columns.

\- Created arrival date columns.

\- Calculated total guests.

\- Calculated total nights.

\- Created hotel lookup information.

\- Established data model relationships.

\- Exported the cleaned dataset using DAX Studio.



\### Final Dataset



\- Total Records: 87,396

\- Total Columns: 38

\- Format: CSV



\---



\## 📈 UNIT 2 — POWER BI DASHBOARDS



Three interactive dashboard pages were developed using

Microsoft Power BI Desktop.



\### Dashboard 1 — Hotel Booking Overview



\- Total Bookings

\- Confirmed Bookings

\- Cancelled Bookings

\- Cancellation Rate

\- Estimated Revenue

\- Monthly Booking Trends

\- Booking Status Distribution

\- Hotel-wise Booking Analysis

\- Market Segment Analysis

\- Interactive Slicers



\### Dashboard 2 — Hotel Performance Analysis



\- Total Guests

\- Average Daily Rate

\- Total Nights

\- Average Lead Time

\- Average Length of Stay

\- Estimated Revenue Trends

\- Hotel Performance Comparison

\- Market Segment Analysis

\- Synchronized Slicers



\### Dashboard 3 — Forecast and Insights



\- Historical Monthly Booking Trends

\- Future Booking Demand Forecasting

\- Forecast Confidence Intervals

\- Business Insights

\- Management Recommendations



\---



\## 🧮 DAX MEASURES



| Measure | Purpose |

|---|---|

| Total Bookings | Counts total booking records |

| Confirmed Bookings | Counts non-cancelled bookings |

| Cancelled Bookings | Counts cancelled bookings |

| Cancellation Rate % | Calculates cancellation percentage |

| Total Guests | Calculates total guests |

| Average Daily Rate | Calculates average room rate |

| Total Nights | Calculates booked nights |

| Estimated Revenue | Estimates non-cancelled booking revenue |

| Average Lead Time | Calculates advance booking period |

| Average Length of Stay | Calculates average booked nights |



\### Total Bookings



```dax

Total Bookings =

COUNTROWS('Hotel\_Bookings\_Raw')

```



\### Cancelled Bookings



```dax

Cancelled Bookings =

CALCULATE(

&#x20;   \[Total Bookings],

&#x20;   'Hotel\_Bookings\_Raw'\[is\_canceled] = 1

)

```



\### Confirmed Bookings



```dax

Confirmed Bookings =

CALCULATE(

&#x20;   \[Total Bookings],

&#x20;   'Hotel\_Bookings\_Raw'\[is\_canceled] = 0

)

```



\### Cancellation Rate



```dax

Cancellation Rate % =

DIVIDE(

&#x20;   \[Cancelled Bookings],

&#x20;   \[Total Bookings],

&#x20;   0

)

```



\### Average Length of Stay



```dax

Average Length of Stay =

DIVIDE(

&#x20;   \[Total Nights],

&#x20;   \[Total Bookings],

&#x20;   0

)

```



\---



\## 🔍 UNIT 3 — EXPLORATORY DATA ANALYSIS



KNIME Analytics Platform was used to perform exploratory

data analysis, statistical calculations and workflow automation.



\### KNIME Nodes Used



| Node | Purpose |

|---|---|

| CSV Reader | Import dataset |

| Missing Value | Handle missing values |

| Duplicate Row Filter | Remove duplicate records |

| Column Filter | Select required columns |

| Statistics | Generate descriptive statistics |

| GroupBy | Perform grouped calculations |

| Bar Chart | Visualize comparisons |

| Pie Chart | Visualize distributions |

| Linear Correlation | Analyse relationships |

| CSV Writer | Export results |



\### Hotel Booking Analysis



| Hotel Type | Bookings | Cancellations |

|---|---:|---:|

| City Hotel | 53,428 | 16,049 |

| Resort Hotel | 33,968 | 7,976 |

| Total | 87,396 | 24,025 |



\### Key Findings



\- City Hotels received more bookings than Resort Hotels.

\- City Hotels experienced a higher cancellation rate.

\- Overall cancellation rate was approximately 27.49%.

\- Average booking lead time was approximately 79.89 days.

\- Lead time showed a weak positive correlation with cancellations.



\### Workflow Automation



Data preparation nodes were grouped into a reusable workflow

section. KNIME's Execute All functionality allows the complete

analytical workflow to run automatically.



\---



\## 🤖 UNIT 4 — PREDICTIVE ANALYTICS



\### 1. BOOKING DEMAND FORECASTING



Power BI forecasting was implemented to estimate future

hotel booking demand using historical monthly booking data.



Features:



\- Time-series analysis

\- Monthly booking trends

\- Automatic seasonality

\- 95% confidence interval

\- Future booking demand estimation



Forecasting can support hotel staffing, resource allocation

and room availability planning.



\---



\### 2. DECISION TREE CLASSIFICATION



Decision Tree classification was implemented to predict

whether a hotel booking would be cancelled.



\### Target Variable



```text

is\_canceled



0 = Not Cancelled

1 = Cancelled

```



\### Classification Workflow



```text

Column Filter

&#x20;     |

Number to String

&#x20;     |

Table Partitioner

&#x20;     |

&#x20;     +-------------------+

&#x20;     |                   |

Training Data        Testing Data

&#x20;     |                   |

Decision Tree             |

Learner                   |

&#x20;     |                   |

&#x20;     +-------------------+

&#x20;             |

Decision Tree Predictor

&#x20;             |

&#x20;           Scorer

```



\### Model Configuration



| Parameter | Value |

|---|---|

| Algorithm | Decision Tree |

| Training Ratio | 80% |

| Testing Ratio | 20% |

| Training Records | 69,916 |

| Testing Records | 17,480 |

| Sampling | Stratified |

| Random Seed | 42 |



\### Confusion Matrix



| Actual / Predicted | Not Cancelled | Cancelled |

|---|---:|---:|

| Not Cancelled | 11,679 | 996 |

| Cancelled | 3,415 | 1,390 |



\### Model Performance



| Metric | Result |

|---|---:|

| Accuracy | 74.77% |

| Cancellation Precision | 58.26% |

| Cancellation Recall | 28.93% |

| Majority-Class Baseline | 72.51% |



The Decision Tree achieved approximately 74.77% accuracy.

However, cancellation recall requires further improvement.



Prediction results are exported to Predictions.csv.



\---



\### 3. K-MEANS CLUSTERING



K-Means clustering was implemented to group hotel booking

records based on similar numerical characteristics.



\### Features Used



\- Lead Time

\- Previous Cancellations

\- Average Daily Rate

\- Total Special Requests

\- Total Guests

\- Total Nights



\### Clustering Workflow



```text

Column Filter

&#x20;     |

Normalizer

&#x20;     |

K-Means

&#x20;     |

&#x20;     +----------------+

&#x20;     |                |

Scatter Plot       CSV Writer

&#x20;                      |

&#x20;                 Clusters.csv

```



\### Model Configuration



| Parameter | Value |

|---|---|

| Algorithm | K-Means |

| Number of Clusters | 3 |

| Normalization | Min-Max |

| Normalization Range | 0–1 |

| Maximum Iterations | 100 |

| Random Seed | 0 |

| Records Processed | 87,396 |



Clustering can support customer segmentation, targeted

marketing and hotel service planning.



\---



\## 📊 FINAL PROJECT RESULTS



| Business Metric | Result |

|---|---:|

| Total Bookings | 87,396 |

| Confirmed Bookings | 63,371 |

| Cancelled Bookings | 24,025 |

| Cancellation Rate | 27.49% |

| City Hotel Bookings | 53,428 |

| Resort Hotel Bookings | 33,968 |

| Total Guests | 176,999 |

| Total Booked Nights | 317,305 |

| Power BI Dashboard Pages | 3 |

| DAX Measures | 10 |

| Decision Tree Accuracy | 74.77% |

| K-Means Clusters | 3 |



\---



\## 💡 BUSINESS RECOMMENDATIONS



\- Monitor bookings with longer lead times.

\- Improve cancellation management for City Hotels.

\- Use forecasting for staffing and resource planning.

\- Develop targeted marketing using booking segments.

\- Improve machine learning cancellation recall.

\- Use interactive dashboards for business decision-making.

\- Monitor booking trends and estimated revenue regularly.



\---



\## 📁 OUTPUT FILES



| File | Description |

|---|---|

| POWER\_BI\_TEAM\_CAPSTONE.pbix | Interactive Power BI dashboards |

| KNIME-CAPSTONE-2601940058.knwf | Complete KNIME workflow |

| hotel\_bookings(uncleaned).csv | Original dataset |

| Hotel\_Bookings\_Cleaned.csv | Cleaned Power BI dataset |

| Cleaned\_Data.csv | Final processed dataset |

| Predictions.csv | Decision Tree predictions |

| Clusters.csv | K-Means cluster assignments |

| Query1.dax | DAX dataset export query |

| 2601940058\_Capstone\_Report.pdf | Academic project report |

| README.md | Project documentation |



\---



\## 🚀 HOW TO RUN THE PROJECT



\### Step 1 — Clone Repository



```bash

git clone https://github.com/TechPankajsoni/PowerBI\_KNIME\_Capstone.git

```



\### Step 2 — Open Power BI



1\. Install Microsoft Power BI Desktop.

2\. Open POWER\_BI\_TEAM\_CAPSTONE.pbix.

3\. Update dataset paths if required.

4\. Refresh the dataset.

5\. Explore all three dashboard pages.

6\. Use interactive slicers and filters.



\### Step 3 — Open KNIME



1\. Install KNIME Analytics Platform.

2\. Import KNIME-CAPSTONE-2601940058.knwf.

3\. Configure CSV Reader with Hotel\_Bookings\_Cleaned.csv.

4\. Configure CSV Writer output paths.

5\. Reset the workflow.

6\. Select Execute All.

7\. Examine the generated results.



\### Step 4 — View Project Report



Open 2601940058\_Capstone\_Report.pdf to understand the

project methodology, implementation and results.



\---



\## ⚠️ PROJECT LIMITATIONS



\- Historical data may not represent current booking behaviour.

\- Estimated revenue is not actual audited hotel revenue.

\- Decision Tree cancellation recall requires improvement.

\- Cluster profiles require further business interpretation.

\- Forecasting depends on historical booking trends.

\- Dataset paths may require updating on another computer.



\---



\## 🔮 FUTURE SCOPE



\- Random Forest Classification

\- Logistic Regression

\- Advanced Machine Learning Models

\- Hyperparameter Tuning

\- Real-Time Hotel Booking Analytics

\- Automated Data Refresh

\- Advanced Customer Segmentation

\- Cloud-Based Dashboard Deployment

\- Improved Cancellation Prediction

\- Advanced Revenue Forecasting



\---



\## 🎓 LEARNING OUTCOMES



Through this capstone project, I developed practical knowledge of:



\- Data Cleaning

\- Data Preprocessing

\- Data Transformation

\- Data Modelling

\- Power Query

\- DAX Calculations

\- Business Intelligence

\- Data Visualization

\- Interactive Dashboard Development

\- Exploratory Data Analysis

\- Statistical Analysis

\- Workflow Automation

\- Time-Series Forecasting

\- Supervised Machine Learning

\- Unsupervised Machine Learning

\- Model Evaluation

\- Git and GitHub



\---



\## 📝 CONCLUSION



The Hotel Booking Intelligence and Predictive Analytics project

demonstrates the integration of Business Intelligence, Data

Analytics and Machine Learning using Power BI and KNIME.



The project transforms raw hotel booking records into meaningful

business insights through data cleaning, interactive dashboards,

statistical analysis, forecasting, classification and clustering.



The developed analytical system demonstrates how data-driven

technologies can support hotel management, business planning

and operational decision-making.



\---



\## 📖 REFERENCES



\- Microsoft Power BI Documentation:

&#x20; https://learn.microsoft.com/en-us/power-bi/



\- KNIME Documentation:

&#x20; https://docs.knime.com/



\- DAX Documentation:

&#x20; https://learn.microsoft.com/en-us/dax/



\- DAX Studio:

&#x20; https://daxstudio.org/



\- Hotel Booking Demand Datasets:

&#x20; Antonio, Almeida and Nunes.



\---



\## 🏫 ACADEMIC INFORMATION



This project was developed for academic learning and capstone

project submission under the subject Data Analysis with Power BI

\& KNIME (SECSE001) at K.R. Mangalam University.



\---



\## 👨‍💻 REPOSITORY OWNER



\*\*Name:\*\* PANKAJ SONI



\*\*Roll Number:\*\* 2601940058



\*\*Programme:\*\* MCA (Artificial Intelligence \& Machine Learning)



\*\*University:\*\* K.R. Mangalam University



\*\*GitHub Profile:\*\*

https://github.com/TechPankajsoni



\*\*Project Repository:\*\*

https://github.com/TechPankajsoni/PowerBI\_KNIME\_Capstone



\---



\## ⭐ SUPPORT



If you find this project informative, consider giving

this repository a star.



\---



© 2026 PANKAJ SONI | Academic Capstone Project

