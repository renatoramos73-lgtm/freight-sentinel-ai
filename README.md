# Cargo Sentinel AI

Final project for the Building AI course

## Summary

An Artificial Intelligence predictive system designed to identify high-risk routes, schedules, and cargo profiles for theft or tampering in road transport, optimizing security escorts, preventive monitoring, and overall logistics efficiency.

## Background

Cargo theft and tampering in road transport cause billions in financial losses, delivery delays, and severe safety risks for drivers. This is a recurring issue along long-distance logistics corridors and critical urban areas.

My personal motivation comes from hands-on experience analyzing incidents and operational claims in the transportation sector. Currently, most security actions are reactive (taken after an incident occurs). Using AI to anticipate risk patterns transforms historical data into genuine prevention.

## How is it used

The solution is designed to be used by **corporate security analysts, risk management companies, and logistics operations managers** before dispatching a trip.

- **Input:** The operator enters planned trip details (origin, destination, departure time, cargo type, shipment value, and route profile).
- **Processing:** The model evaluates historical incident data alongside external variables (such as day of the week and high-risk road segments).
- **Output:** The system generates a **Risk Index (Low, Medium, or High)** and recommends proportional preventive measures (e.g., adjusting departure windows, intensive tracking, or deploying security escorts).

## Data sources and AI methods

To train and operate effectively, the project relies on structured and georeferenced data:

| Data Source | Information Type | Purpose in the Model |
| :--- | :--- | :--- |
| Incident History | Date, time, coordinates, incident type | Identify spatial and temporal patterns |
| Operational Data | Route, vehicle type, cargo value | Assess shipment vulnerability |
| Public Data (Highway Police / Public Safety) | Highway crime statistics | Enrich external risk context |

**AI Methods:**
- **Supervised Learning (Classification):** Algorithms such as *Random Forest* or *XGBoost* to calculate incident probabilities based on historical variables.
- **Time Series Analysis and Clustering:** To map dynamic crime hotspots over time.

## Challenges

- **Data quality and bias:** Underreporting of minor tampering incidents or incomplete records can distort predictions.
- **Criminal dynamics:** Organized groups rapidly change routes and *modus operandi*, requiring continuous model retraining.
- **Privacy and confidentiality:** Operational and cargo data are sensitive, requiring strict anonymization (data protection laws) and access control.
- **What the project does NOT solve:** AI supports decision-making, but it does not replace physical security infrastructure, law enforcement action, or human judgment in emergency situations.

## What next

1. **Prototype with synthetic data:** Create a simulated dataset to validate the classification algorithm in Python.
2. **Visual dashboard:** Develop a simple interface with heatmaps to make risk insights easy for operators to read.
3. **API integration:** Connect the model directly to Transportation Management Systems (TMS) and fleet tracking tools.

## Acknowledgments

- Inspired by the concepts learned in the **Building AI** course (University of Helsinki and Reaktor).
- Methodological references based on best practices in open road safety and logistics data analysis.
