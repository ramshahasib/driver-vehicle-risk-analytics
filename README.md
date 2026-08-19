# Driver & Vehicle Risk Analytics

## Project Overview

An end-to-end **Data Analytics / Data Science project** using trip and GPS/IMU telemetry data to analyze driver behaviour and vehicle health.

The project uses **Power BI, DAX, Power Query and Excel** to transform raw telemetry data into actionable risk indicators and interactive dashboards.

## Objectives

### Driver Behaviour
- Identify harsh acceleration and braking.
- Detect high-speed, cornering and instability events.
- Calculate a normalized **Driver Risk Score**.
- Classify drivers as Safe, Moderate, Risky or High Risk.

### Vehicle Health
- Identify unusual vehicle motion patterns.
- Analyze shock, gyroscope and acceleration behaviour.
- Evaluate sensor quality.
- Calculate a **Vehicle Health Risk Score**.
- Identify vehicles requiring maintenance review.

## Methodology

Key analytical thresholds and calculations include:

- Harsh acceleration: `Accel_X_g >= 0.30g`
- Harsh braking: `Accel_X_g <= -0.30g`
- High-speed event: `Speed >= 45 km/h`
- Cornering: `ABS(Accel_Y_g) >= 0.30g`
- Instability: abnormal acceleration + gyroscope magnitude
- Risk scores normalized to a **0–100 scale**
- Vehicle health score based on weighted risk indicators

## Dashboards

### Executive Overview
Provides fleet-level KPIs, driver risk distribution and vehicle health summary.

### Driver Behaviour Dashboard
Provides driver risk scores, event counts, event rates and Top-N risky drivers.

### Vehicle Health Dashboard
Provides vehicle health scores, anomaly indicators and maintenance priorities.

## Key Results

- **30 Drivers**
- **30 Vehicles**
- **450 Trips**
- **16 Safe Drivers**
- **8 Moderate Drivers**
- **6 Risky Drivers**
- **13 Healthy Vehicles**
- **11 Vehicles to Monitor**
- **6 Vehicles requiring Maintenance Review**

## Tools & Technologies

- Power BI
- DAX
- Power Query
- Microsoft Excel
- Data Analytics
- Machine Learning Concepts

## Repository Structure

```text
