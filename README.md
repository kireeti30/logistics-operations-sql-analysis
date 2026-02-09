# 🚚 Logistics Delivery Performance Analysis (SQL Project)

## 📌 Project Description

This project focuses on analyzing logistics and delivery operations using SQL.
It simulates a real-world courier and supply-chain system where orders move through warehouses, routes, and delivery agents until reaching customers.

The main objective is to clean raw logistics data, analyze delivery performance, and generate insights that help improve operational efficiency and reduce delays.

This project is designed as a portfolio-ready SQL analysis demonstrating data cleaning, performance evaluation, and KPI reporting.

---

## 🗃️ Database & Tables

**Database:** `logistics_hub`

### Tables Used:

* **orders** – Contains order, shipment, and delivery information
* **routes** – Route distance, traffic delays, and travel time
* **warehouse** – Warehouse processing time data
* **agent** – Delivery agent performance metrics
* **shipment** – Shipment checkpoint tracking and delay reasons

---

## 🧹 Data Cleaning & Preparation

Initial data preparation was performed to ensure accurate analysis:

* Removed duplicate order records
* Handled missing traffic delay values using route averages
* Standardized date formats
* Identified incorrect delivery records (delivery before order date)

---

## 📊 Delivery Performance Analysis

Key delivery insights generated:

* Calculated delay between expected and actual delivery dates
* Identified routes with highest average delays
* Ranked delayed orders within each warehouse
* Measured delivery efficiency across routes

---

## 🛣️ Route Optimization Insights

Route-level performance evaluation:

* Calculated route efficiency using distance and travel time
* Analyzed impact of traffic delay on delivery time
* Identified least efficient routes
* Found routes with high percentage of delayed shipments

---

## 🏭 Warehouse Performance Analysis

Warehouse efficiency metrics:

* Warehouses with highest processing time
* Total vs delayed shipments per warehouse
* Bottleneck warehouses with above-average processing time
* Ranking warehouses by on-time delivery percentage

---

## 🚴 Delivery Agent Performance

Agent productivity and efficiency analysis:

* Ranked agents based on on-time delivery percentage
* Identified low-performing agents
* Compared speed of top vs bottom agents
* Route-wise agent performance ranking

---

## 📍 Shipment Tracking Insights

Tracking and delay analysis:

* Latest checkpoint for each order
* Most common delay reasons
* Orders with multiple delay checkpoints

---

## 📈 Key Performance Indicators (KPIs)

* Average delivery delay per region
* Overall on-time delivery percentage
* Average traffic delay per route
* Route and warehouse efficiency metrics

---

## 🛠️ Skills Demonstrated

* SQL Data Cleaning Techniques
* Joins and Aggregations
* Window Functions (RANK, DENSE_RANK)
* Common Table Expressions (CTE)
* KPI and Business Insight Generation
* Logistics and Supply Chain Analysis

---

## 💻 Tools Used

* MySQL / SQL Environment
* SQL Queries for Analysis
* GitHub for version control and portfolio

---

## 🎯 Project Outcome

This project converts raw logistics data into meaningful business insights that help:

* Reduce delivery delays
* Identify inefficient routes
* Improve warehouse performance
* Evaluate delivery agent productivity

It demonstrates how SQL can be used for real-world logistics and operations analysis.

---

## 👨‍💻 Author

SQL Logistics Analysis Project
Created as part of Data Analytics portfolio for learning and practice.
