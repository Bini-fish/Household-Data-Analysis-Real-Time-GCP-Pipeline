# Household-Data-Analysis-Real-Time-GCP-Pipeline

This project implements an automated, real-time data pipeline on **Google Cloud Platform (GCP)** to analyze household income and expenditure patterns. Specifically focused on regions in Eastern Europe and the former Soviet Union, the pipeline helps identify the effectiveness of social assistance programs and trends in income inequality.

---

# Build a Real-Time GCP Pipeline for Household Data Analysis

##  Quick Links & Demonstration

- **📺 Video Walkthrough:** [Real Time GCP Pipeline for Household Data Analysis Project Demonstration](https://youtu.be/5YD2PrZMgC8)
- **📊 Live Interactive Dashboard:** [Household-ETL Looker Studio Report](https://lookerstudio.google.com/reporting/fbb59039-792e-4fa8-a121-eab53fe26b92)

[![Project Demonstration Video](https://img.youtube.com/vi/5YD2PrZMgC8/0.jpg)](https://youtu.be/5YD2PrZMgC8)

---

##  Project Overview

This project implements an automated, event-driven data pipeline on **Google Cloud Platform (GCP)** designed to analyze household income and expenditure patterns.  

In regions transitioning to market economies (like Eastern Europe and the former Soviet Union), tracking these metrics is vital for evaluating social assistance programs and identifying poverty trends.

This pipeline automates the ingestion of raw CSV data, transforms it using serverless functions, and loads it into a data warehouse for advanced SQL analytics and Machine Learning.

---

##  Architecture



The pipeline follows a modern cloud-native architecture:

- **Data Ingestion:** Raw CSV files are uploaded to a Google Cloud Storage (GCS) bucket.  
- **Transformation (ETL):** A GCS `"Finalize"` event triggers a Cloud Function (Python).  
  - Cleans the data  
  - Renames columns for readability  
  - Handles missing values  
- **Data Loading:** The transformed data is streamed into Google BigQuery.  
- **Analytics & ML:**
  - **SQL Analytics:** Aggregations for expenditure and income trends  
  - **BigQuery ML:** A K-means clustering model segments households into wealth tiers based on spending habits  
- **Visualization:** Looker Studio connects to BigQuery to provide real-time interactive dashboards  

---

##  Tech Stack

**Language:**
- Python (Transformation)
- SQL (Analytics & ML)

**GCP Services:**
- Cloud Storage — Raw data lake  
- Cloud Functions — Serverless ETL logic  
- BigQuery — Data warehousing and Machine Learning  
- Looker Studio — Business Intelligence and Visualizations  

**Libraries:**
- `google-cloud-bigquery`
- `google-cloud-storage`
- `pandas` (conceptually)
- `functions-framework`

---

##  Data Features & Analytics

The pipeline processes several key dimensions of household welfare:

### Expenditures
- Food  
- Health  
- Rent  
- Transportation  
- Education  
- Clothing  

### Income Streams
- Monthly Wages  
- Pensions  
- Family Support  
- Social Assistance  

### Derived Metrics

- **Income to Expenditure Ratio:**

  $$
  \text{Ratio} = \frac{\text{Total Income}}{\text{Total Expenditure}}
  $$

- **Per Capita Income (PCI):**

  $$
  \text{PCI} = \frac{\text{Total Income}}{\text{Household Size}}
  $$

### Machine Learning

Utilizes the `ML.KMEANS` algorithm in BigQuery to cluster households into Socio-Economic groups based on financial behavior.

---

##  Getting Started

### 1. Prerequisites
- A GCP Account and Project  
- BigQuery API and Cloud Functions API enabled  

### 2. Setup BigQuery
Create:
- A dataset named `household_dataset`  
- A table `household_table` using the schema provided in the SQL files  

### 3. Deploy Cloud Function
1. Navigate to Cloud Functions in the GCP Console  
2. Create a new function triggered by your GCS bucket  
   - Event type: `google.storage.object.finalize`  
3. Upload:
   - `Cloud_Function_Code.py`  
   - `requirements.txt`  

### 4. Run Analytics
Execute the queries in `data-analysis-household.sql` within the BigQuery console to generate insights and train the K-means model.

---

##  Project Structure

```text
├── Code/
│   ├── Cloud_Function_Code.py       # Python script for GCS-triggered ETL
│   ├── data-analysis-household.sql  # BigQuery SQL for analytics & ML models
│   └── requirements.txt             # Python dependencies
├── Data/
│   ├── census.csv                   # Historical household data
│   └── New_Data.csv                 # Sample batch data for ingestion 
├── Documentation/
│   ├── Architecture_Diagram.jpg     # Visual flow of the GCP pipeline
│   └── Solution_Methodology.pdf     # Detailed project walkthrough
└── README.md                        # Project documentation
