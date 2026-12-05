# Power-BI-Portfolio-Data
# ✈️ Airline Flight Status & Delay Performance Analytics (Power BI)

## 📌 Project Overview
An interactive **Power BI** operational analytics dashboard evaluating flight volumes, on-time reliability, delay bottlenecks across major U.S. airports, and root causes of flight cancellations. Designed to help airline operations and route planners identify high-delay hubs and mitigate cancellation risks.

## 📊 Dashboard Preview
![Flight Status Dashboard Overview](flight_status_dashboard.png)<img width="1369" height="706" alt="Screenshot 2026-12-04 at 6 38 41 PM" src="https://github.com/user-attachments/assets/d6b373bb-8a0f-4260-b6df-4f6978364e1e" />


*(Tip: Save a PNG screenshot of your dashboard as `flight_status_dashboard.png` in the same GitHub repository folder so it renders right here.)*

## 📈 Executive KPI Summary
* **Total Flights Analyzed:** `10,000` (10K)
* **On-Time Performance Rate:** `45%` (`0.45`)
* **Delayed Flights:** `5,000` (5K) — **`52%` (`0.52`)** of total flights
* **Cancelled Flights:** `318` — **`3%` (`0.03`)** of total flights

## 🧮 Data Model & Key DAX Measures
Built in **Power BI Web** using explicit DAX calculations to standardize operational metrics across airports, cities, and days of the week:

```dax
Total Flights = COUNTROWS(Flights)

Delayed Flights = CALCULATE([Total Flights], Flights[Status] = "Delayed")

Cancelled Flights = CALCULATE([Total Flights], Flights[Status] = "Cancelled")

% On-Time = DIVIDE(CALCULATE([Total Flights], Flights[Status] = "On-Time"), [Total Flights], 0)

% Delayed = DIVIDE([Delayed Flights], [Total Flights], 0)

% Cancelled = DIVIDE([Cancelled Flights], [Total Flights], 0)
