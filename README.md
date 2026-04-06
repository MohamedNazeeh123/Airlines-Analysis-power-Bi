
# ✈️ Airlines Delay Analysis Dashboard
## 📌 Project Overview

As a final step of my Power BI learning journey, I worked on a real-world case study from Kaggle: Airlines Delay Analysis.
This project focuses on analyzing airline performance, delays, and operational efficiency through data cleaning, modeling, and interactive dashboards.

## 🔗 Dataset

## 👉 Dataset Link:
(https://www.kaggle.com/datasets/giovamata/airlinedelaycauses?select-DelayedFlights.csv)]

## 📊 Dashboard Preview

👉 View Dashboard / Screenshots:
<img width="1366" height="728" alt="landing page" src="https://github.com/user-attachments/assets/d1fedfb1-7d8f-4953-a6bd-d6c3fb231e63" />
<img width="1366" height="728" alt="overview" src="https://github.com/user-attachments/assets/08754ecb-d971-4447-bcbc-6c9629cf9ecb" />
<img width="1366" height="728" alt="Delayed page" src="https://github.com/user-attachments/assets/382a3a22-ce43-4ed9-9c1a-e514e4cc5326" />
<img width="1366" height="728" alt="flight page" src="https://github.com/user-attachments/assets/4532c6f1-f25b-488f-a587-a6c39840b5f6" />
<img width="1366" height="728" alt="airport page" src="https://github.com/user-attachments/assets/066ac80b-c985-4d54-bbb6-4cf790582b4e" />






## 🧹 Data Cleaning (Python)

Due to the large size of the dataset, data preprocessing was performed using Python:

Data exploration and understanding the dataset
Removing irrelevant and incorrect columns
Correcting data types
Handling missing values
Removing duplicates
## 📊 Data Modeling & DAX Measures

The following key measures were created using DAX:

AvgArrDelay
AvgDepDelay
Delayed Flights
Total Flights
## 📈 Dashboard Structure & Insights
🟢 Overview Page

Features:

KPI Cards (Total Flights, Delayed Flights, AvgArrDelay, AvgDepDelay)
Slicers: Month, UniqueCarrier

Insights:

Total Flights by Unique Carrier
Average Departure Delay by Origin
Total Flights by Month
🔴 Delayed Analysis Page

Insights:

Average Arrival Delay by Destination
Average Arrival Delay by Month
Average Departure Delay by Origin
Sum of Carrier Delay
Sum of Weather Delay
Sum of NAS Delay by Unique Carrier
🟡 Flight Performance Page

Insights:

Average Arrival Delay by Unique Carrier
Average Arrival Delay by Day of Week
Average Arrival Delay by Month
🔵 Airport Analysis Page

Insights:

Total Flights by Origin
Average Taxi-Out Time by Origin
Total Flights by Day of Week
## 🛠️ Tools & Technologies
Python (Pandas, NumPy)
Power BI
DAX
Data Modeling (Star Schema)
## 🚀 Key Learnings
Handling large datasets using Python
Building an end-to-end data analysis workflow
Designing interactive dashboards in Power BI
Creating efficient DAX measures
Extracting actionable insights from data
