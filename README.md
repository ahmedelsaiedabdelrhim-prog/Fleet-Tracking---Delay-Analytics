# Fleet Tracking & Delay Analytics Dashboard (Power BI)

An end-to-end **Power BI** analytics project examining delivery truck trip performance, GPS tracking coverage, route bottlenecks, and supplier-level delay drivers using real-world logistics operations data.

> **Dashboard Preview**

<img src="Assets/dashboard-preview.png" alt="Dashboard Preview" width="100%">## Project Overview

In fleet operations, raw on-time delivery numbers can be misleading when untracked trips (`No GPS / Unknown`) are silently counted as "On Time" by default. This project models **6,880 truck trips** from a public 3PL logistics dataset to uncover **true delay rates**, **GPS provider reliability**, **high-delay corridors**, and **route distance anomalies** — structured as a clean Star Schema for interactive executive reporting.

* **Data Source:** [Delivery Truck Trips Data — Kaggle](https://www.kaggle.com/datasets/ramakrishnanthiyagu/delivery-truck-trips-data) by Ramakrishnan Thiyagu (License: CC BY-SA 3.0)

* **Tools Used:** Power BI Desktop, Power Query (M), DAX, Star Schema Data Modeling

## Executive KPI Summary

| Metric | Reported (All Trips) | Verified GPS Only | Key Note | 
| ----- | ----- | ----- | ----- | 
| **Total Trips (`COUNTROWS`)** | **6,880** | **5,927** | 6,875 unique `BookingID`s (5 duplicate/blank rows) | 
| **Total Delay** | **4,342** | **4,342** | `"R"` text flag in source `delay` column | 
| **Total On Time** | **2,548** | **1,595** | 953 `No GPS / Unknown` trips auto-flagged On Time | 
| **Delay Rate %** | **63.11%** | **73.3%** | True delay rate jumps **+10.2 pts** excluding untracked trips | 

*Note: 10 rows carry both `Delay` and `On Time` flags simultaneously (`4,342 + 2,548 = 6,890` vs `6,880` total rows), all within `Regular` contracts.*

## Key Analytical Insights

### 1. The Hidden `No GPS` Blind Spot (`Regular` vs. `Market`)

* **`Regular` (Contracted Vendors):** `6,811` trips (`99.0%` of total), `4,327` delays (`63.5%` reported). Once the **953 `No GPS / Unknown`** trips (`0` delays, `953` flagged On Time) are excluded, the verified delay rate rises to **73.9%**.

* **`Market` (Spot Vendors):** `69` trips (`1.0%`), `15` delays (**21.7%** delay rate), `54` verified On Time (**78.3%**), and `0` missing GPS records.

### 2. GPS Provider Reliability Gap

| GPS Provider | Trips | Delays | Delay Rate / Share | 
| ----- | ----- | ----- | ----- | 
| **CONSENT TRACK** | 3,859 | 3,344 | **86.7%** delay rate (**77.0%** of all delays) | 
| **No GPS / Unknown** | 953 | 0 | 100% auto-flagged On Time (reporting gap) | 
| **VAMOSYS** | 788 | 96 | **12.2%** delay rate (strongest tracked performer) | 
| **EKTA** | 322 | 227 | High delay concentration | 
| **JTECH** | 241 | 130 | Moderate delay rate | 
| **MANUAL** | 219 | 210 | **95.9%** delay rate | 

### 3. Destination Performance: Plants vs. Bottleneck Hubs

* **Best-in-Class Plants (<2% Delay):** `DAIMLER INDIA COMMERCIAL VEHICLES, Kanchipuram` (`342` trips / `6` delays = **1.8%**) and `ASHOK LEYLAND PLANT 2-HOSUR` (`116` trips / `1` delay = **0.9%**).

* **High-Delay Hubs (55–78% Delay):** `Jamalpur, Gurgaon` (`171` / `134` = **78.4%**), `Singaperumalkoil, Kanchipuram` (`252` / `186` = **73.8%**), `Lakdaram, Medak` (`171` / `123` = **71.9%**), `Shive, Pune` (`180` / `119` = **66.1%**), and `Pondur, Kanchipuram` (`209` / `137` = **65.6%**).

* **Singaperumalkoil Root Cause:** Two supplier groups account for **59.15%** of the site's delays — `TRANS CARGO` / `TRANS CARGO PVT` (**34.41%**) and `EKTA TRANSPORT` / `EKTA` (**24.74%**).

### 4. The `25 km` Distance Anomaly

* Routes logged at **`25 km`** represent **`384` trips and `380` delays (99.0% delay rate)** — **100% of GPS-tracked `25 km` trips are delayed** across 20+ cities and 4 GPS providers (only 4 `No GPS` trips were not flagged delayed).

* This pattern points to a likely **planned-ETA / buffer-time misconfiguration** for short-haul runs rather than isolated road traffic.

### 5. Customer Concentration & Data Quality Findings

* **Customer Demand:** `Larsen & Toubro Limited` accounts for the largest single share of total fleet demand, followed by `Ford India Private Limited` and `Daimler India Commercial Vehicles`.

* **Unregistered Driver Logs:** `Not Registered` appears on `1,352` delayed trips and `940` on-time trips — highlighting an operational data capture gap. Top verified On-Time drivers include `MANU` (`62`), `MURUGAN` (`56`), and `SUDHAKAR` (`50`).

## Data Model (Star Schema)

The raw 32-column spreadsheet was transformed in Power Query and modeled into a Star Schema to enable clean cross-filtering and scalable DAX calculations:

* **Fact Table:** `Fact_Trips` (trip bookings, ETA/actual dates, distances, delay/on-time flags, GPS provider, contract type)

* **Dimension Tables:**

  * `Dim_Customers` (`customerID`, `customerNameCode`)

  * `Dim_Suppliers` (`supplierID`, `supplierNameCode` — transporter/fleet vendors providing trucks)

  * `Dim_Vehicles` (`vehicle_no`, `vehicleType`)

### Key Data Cleaning Steps (Power Query)

* Converted literal `"NULL"` strings to proper `null` values and trimmed trailing whitespace.

* Standardized `Dim_Vehicles[vehicle_no]` using **UPPERCASE + Trim** to resolve case-sensitivity duplicate key errors in Power Pivot / Power BI relationships.

* Preserved raw `"R"` / `"G"` text status columns (`delay` / `ontime`) rather than attempting numeric counts.

* Added a cleaned `Destination_Short` calculated column to keep bar chart labels readable without truncation.

## Core DAX Measures & Calculated Columns

```
// Core Trip Counts
Total Trips = COUNTROWS('Fact_Trips')

Total Delay = 
CALCULATE(
    COUNTROWS('Fact_Trips'),
    'Fact_Trips'[delay] = "R"
)

Total On Time = 
CALCULATE(
    COUNTROWS('Fact_Trips'),
    'Fact_Trips'[ontime] = "G"
)

// Delay Rate %
Delay Rate % = 
DIVIDE([Total Delay], [Total Trips], 0)

```

```
// GPS Verification Filter Column
GPS_Status = 
IF(
    ISBLANK('Fact_Trips'[GpsProvider]) || 
    TRIM(UPPER('Fact_Trips'[GpsProvider])) IN { "", "UNKNOWN", "NO GPS", "NULL" },
    "No GPS / Unknown",
    "Verified GPS Only"
)






```

## Author

**Ahmed Elsayed** — Tracking Specialist | Fleet Operations & Data Analytics (Power BI, Excel, Power Query, DAX)
Alexandria, Egypt

*If you found this project useful or want to discuss fleet analytics, feel free to connect or open an issue.*