<div align="center">

<img src="Documentation/assets/airbnb-logo-badge.webp" alt="Airbnb project logo" width="110">

# Airbnb Marketplace Performance Analysis

### An End-to-End Business Intelligence & Data Analytics Project

**Exploring marketplace supply, host performance, geographic dynamics, property pricing and guest experience across international Airbnb markets.**

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/releases/tag/v1.0.0)
[![Power Query](https://img.shields.io/badge/Power%20Query-ETL-5A2D82)](https://learn.microsoft.com/power-query/)
[![DAX](https://img.shields.io/badge/DAX-Data%20Modelling-7656D6)](https://learn.microsoft.com/dax/)
[![Release](https://img.shields.io/badge/Release-v1.0.0-36C6B4)](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/releases/tag/v1.0.0)

[**Explore the Detailed Analytics Report**](https://htmlpreview.github.io/?https://raw.githubusercontent.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/main/Documentation/Airbnb%20Anlytics%20Report.html)
&nbsp; | &nbsp;
[**Download Power BI Dashboard**](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/releases/download/v1.0.0/airbnb.dashboard.pbix)
&nbsp; | &nbsp;
[**Download Source Datasets**](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/releases/download/v1.0.0/Airbnb.Datasets.zip)

</div>

---

## Project Overview


This project analyses Airbnb marketplace data to understand how listings are distributed across cities, how hosts manage their listing portfolios, how property characteristics relate to pricing, and how guest review activity and listing ratings vary across the marketplace.

The work demonstrates an end-to-end analytics workflow: source-data assessment, transformation with Power Query, analytical modelling, DAX calculations, interactive Power BI reporting and business-focused interpretation.

| Project at a glance | Details |
|---|---|
| Business domain | Online accommodation / hospitality marketplace |
| Analytical platform | Microsoft Power BI |
| Data preparation | Power Query (M) |
| Calculations | DAX |
| Core source tables | Listings and Reviews |
| Geographic coverage | Seven cities across international markets |
| Dashboard structure | Five analytical sections |
| Main deliverables | Interactive PBIX, source datasets, technical guide and detailed HTML report |

## 1. Business Context

Airbnb operates a two-sided accommodation marketplace that connects hosts offering short-term stays with guests looking for places to stay. Marketplace performance is influenced by the availability and distribution of listings, host service quality, property and room-type mix, pricing, and guest experience.

Understanding these dimensions helps identify where marketplace supply is concentrated, which host and property characteristics stand out, and where operational or experience improvements may be worth investigating.

This project approaches the data from a business analyst's perspective: translate broad marketplace questions into measurable indicators, examine patterns across relevant dimensions, and communicate findings in a form that supports decisions.

## 2. Project Objectives

- **Understand marketplace supply:** examine listing distribution across cities, neighbourhoods and property categories.
- **Evaluate host performance:** analyse host portfolios, response and acceptance indicators, verification, profile visibility and Superhost status.
- **Explore market dynamics:** compare listing and recorded review activity across geographic markets.
- **Analyse property and pricing patterns:** investigate room types, accommodation capacity and price segments.
- **Assess guest experience:** examine listing-level rating dimensions and recorded review activity.
- **Build an interactive BI solution:** organise the analysis into focused dashboard pages with reusable measures and supporting data models.

## 3. Dataset Overview

The project uses two principal analytical datasets, supported by their respective data dictionaries.

| Source | Rows | Columns | Analytical role |
|---|---:|---:|---|
| Listings | 279,712 | 33 | Listing, host, location, property, price and rating attributes |
| Reviews | 5,373,143 | 4 | Review records associated with listings |
| Data dictionaries | Reference files | — | Field definitions and source context |

**Key fields**

- **Listings:** `listing_id`, `host_id`, `host_since`, `host_response_time`, `host_response_rate`, `host_acceptance_rate`, `host_is_superhost`, `neighbourhood`, `city`, `property_type`, `room_type`, `accommodates`, `bedrooms`, `price`, `minimum_nights`, `maximum_nights`, rating fields and `instant_bookable`.
- **Reviews:** `listing_id`, `review_id`, `date` and `reviewer_id`.

**Download the source data:** [Airbnb.Datasets.zip](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/releases/download/v1.0.0/Airbnb.Datasets.zip) · [View all release assets](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/releases/tag/v1.0.0)

The source archive is hosted in GitHub Releases because of its size; it is not stored as a regular file in the repository.

## 4. Analytical Workflow

The project follows a structured business-to-technical workflow:

```mermaid
flowchart TD
    A["Raw CSV Sources<br/>Listings + Reviews + Dictionaries"] --> B["Power Query Ingestion"]
    B --> C["Data Profiling & Quality Assessment"]
    C --> D["Cleaning and Standardisation"]
    D --> E["Business-Rule Transformations"]
    E --> F["Data Model and Relationships"]
    F --> G["DAX Tables, Columns and Measures"]
    G --> H["Interactive Power BI Dashboards"]
    H --> I["Findings, Interpretation and Recommendations"]

    classDef source fill:#3B3048,color:#fff,stroke:#FF5A5F
    classDef process fill:#263C48,color:#fff,stroke:#36C6B4
    classDef output fill:#44365D,color:#fff,stroke:#A991F2
    class A source
    class B,C,D,E,F,G process
    class H,I output
```

### Tools and techniques

| Component | Application in this project |
|---|---|
| Microsoft Power BI | Interactive dashboards and analytical reporting |
| Power Query (M) | Data ingestion, profiling, cleaning and transformation |
| DAX | Measures, calculated columns and calculated tables for KPIs, growth, segmentation and contribution analysis |
| Data modelling | Relationships and supporting calendar, summary and analytical tables |
| Page Navigator | Buttons placed in dashboard  for easy switching to other dashboards |
| Bookmark Navigator | Enables users to switch between multiple KPIs within a single card area using interactive buttons |

> [!TIP]
> **🛠️ TECHNICAL DOCUMENTATION — DATA, ETL, CLEANING & DAX**
>
> Explore the technical implementation behind this project, including source data, Power Query transformations, data cleaning, modelling architecture and DAX calculations.
>
> **[↗ OPEN THE DATA, ETL, CLEANING & DAX GUIDE](Documentation/Introducing%20data%2C%20ETL%2C%20CLeaning%20%26%20DAX%20Guide.md)**


### Data preparation highlights

- Standardised categorical values and labels for host status, response speed, profile visibility, room type and booking type.
- Converted host response and acceptance rates into percentage representations.
- Applied consistent labels for missing or unavailable categorical values, such as `Unknown` and `No Records`, according to the field transformation.
- Renamed rating attributes into business-readable dimensions, including cleanliness, check-in experience, host communication, location and value for money.

### Data model

The model documentation illustrates the source tables, consolidated analytical table, calendar table and supporting DAX-generated tables used in the report.

[![Airbnb data model architecture](Airbnb%20Data%20Model%20Infographic.png)](Airbnb%20Data%20Model%20Infographic.png)

[Open the data model image](Airbnb%20Data%20Model%20Infographic.png)

## 5. Interactive Dashboard

The Power BI report is organised into five analytical sections. Select any preview to open its full-size image.

### 01 — Executive Overview

![Executive Overview](01-%20Executive%20Overview.png)

A high-level view of marketplace performance, including listing and host activity, recorded review activity, growth patterns and headline KPIs.

[Open full-size dashboard image](01-%20Executive%20Overview.png)

### 02 — Host Performance Analysis

![Host Performance Analysis](02-%20Host%20Performance%20Analysis.png)

Examines host distribution and portfolio size alongside response and acceptance indicators, verification, profile visibility and Superhost-related comparisons.

[Open full-size dashboard image](02-%20Host%20Performance%20Analysis.png)

### 03 — Market & Location Dynamics

![Market and Location Dynamics](03-%20Market%20%26%20Location%20Dynamics.png)

Explores the geographic distribution of listings and recorded review activity, with city and neighbourhood comparisons to understand differences in marketplace structure.

[Open full-size dashboard image](03-%20Market%20%26%20Location%20Dynamics.png)

### 04 — Property & Pricing

![Property and Pricing](04-%20Property%20%26%20pricing.png)

Investigates property and room-type mix, accommodation capacity and price segmentation to understand how listing characteristics vary across the marketplace.

[Open full-size dashboard image](04-%20Property%20%26%20pricing.png)

### 05 — Guest Rating & Experience

![Guest Rating and Experience](05-%20Guest%20Rating%20%26%20Experience.png)

Reviews overall listing ratings and experience dimensions such as accuracy, cleanliness, check-in, communication, location and value for money.

[Open full-size dashboard image](05-%20Guest%20Rating%20%26%20Experience.png)

### Download the interactive Power BI file

The `.pbix` file is distributed through GitHub Releases due to its size.

[**Download airbnb.dashboard.pbix**](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/releases/download/v1.0.0/airbnb.dashboard.pbix) · [Release page and asset details](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/releases/tag/v1.0.0)

To reproduce the report, download the PBIX and dataset archive, extract the source files, open the PBIX in Power BI Desktop, update source paths if prompted, and refresh the model.

## 6. Business Questions Explored

The dashboards are designed around practical marketplace questions:

1. How is listing supply distributed across the cities and neighbourhoods covered by the dataset?
2. How do host portfolio sizes, verification status and Superhost status vary?
3. How do host response and acceptance indicators differ across host groups?
4. How do property type, room type and accommodation capacity relate to listing prices?
5. How does recorded review activity vary across cities and room types?
6. What do listing-level rating attributes suggest about guest experience strengths and improvement areas?

## 7. Key Findings

The detailed report highlights the following patterns:

- **Overall listing rating:** the reported average overall rating is approximately **93.78/100**.
- **Entire-place concentration:** entire-place listings account for approximately **65% of listings** and **73.34% of recorded reviews**.
- **Review activity by room type:** entire places and private rooms together account for approximately **97.15% of recorded review activity**.
- **Smaller room-type segments:** hotel rooms account for approximately **2.10%** and shared rooms approximately **0.76%** of recorded review activity.
- **Room-type ratings:** the report gives average ratings of **94.69** for entire places, **94.51** for private rooms, **92.30** for hotel rooms and **92.73** for shared rooms.
- **Historical pattern:** the report's historical listing analysis identifies a peak around 2015, followed by a decline in later years, including a sharp contraction in 2020.

These figures are drawn from the project's detailed report. They should be interpreted in the context of the available listing and review data, not as direct measures of bookings or occupancy.

> [!IMPORTANT]
> **📊 MAIN PROJECT REPORT — EXPLORE THE COMPLETE ANALYSIS**
>
> Read the full Airbnb Marketplace Performance Report, including the detailed dashboard observations, business insights, key takeaways and recommendations.
>
> **[↗ OPEN THE FULL ANALYTICS REPORT](https://htmlpreview.github.io/?https://raw.githubusercontent.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/main/Documentation/Airbnb%20Anlytics%20Report.html)**


## 8. Data Quality and Interpretation Notes

A sound analysis also makes its data limitations visible.

- The technical guide reports **86,156 review records with missing dates**.
- It also reports **320 repeated `review_id` values across different `listing_id` values**. These records require care when defining review-level counts and uniqueness.
- Review records indicate recorded review activity. They are **not a direct count of bookings, occupied nights or all guests**, because a booking/occupancy fact table is not part of the documented source data.
- Listing-level rating fields represent attributes stored against listings; they should not automatically be interpreted as individual review-level observations.
- Prices are recorded without a documented common currency conversion in the project materials. Cross-city price comparisons should therefore be treated cautiously.
- The technical guide records these data-quality observations; this overview does not assume that the missing dates or repeated review IDs have been fully remediated.

## 9. Detailed Project Documentation

The HTML analytics report is the **main business-facing analytical document** for this project. It brings together the business context, dashboard visuals, observations, key takeaways and recommendations.

- [View the HTML source in the repository](Documentation/Airbnb%20Anlytics%20Report.html)
- [Browse the Documentation folder](Documentation/)

If the HTML preview service does not render in a browser, use the repository source link or download the HTML file and open it locally.

## 10. Repository Guide

| Resource | What it contains |
|---|---|
| `01- Executive Overview.png` | Executive dashboard preview |
| `02- Host Performance Analysis.png` | Host analysis dashboard preview |
| `03- Market & Location Dynamics.png` | Geographic and market dashboard preview |
| `04- Property & pricing.png` | Property and pricing dashboard preview |
| `05- Guest Rating & Experience.png` | Guest experience dashboard preview |
| `Documentation/` | Main analytical report, technical guide and supporting assets |
| `Airbnb Data Model Infographic.png` | Data model architecture image |
| GitHub Release `v1.0.0` | Large PBIX dashboard and source dataset archive |

**Release assets:** [Power BI file and datasets](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis/releases/tag/v1.0.0)

## 11. How to Explore the Project

1. **Start with the dashboards:** review the five dashboard previews above to understand the analytical coverage.
2. **Read the detailed report:** open the HTML analytics report for business questions, observations, findings and recommendations.
3. **Review the technical guide:** understand the source tables, ETL process, transformations, data model and DAX implementation.
4. **Reproduce the analysis:** download the PBIX and dataset ZIP from the release, configure local source paths if needed, and refresh in Power BI Desktop.

---

<div align="center">

### Project Author

**Aditya Raj Singh Gaharwar**

*Aspiring Data Analyst | Business Intelligence | Data Storytelling*

[GitHub Repository](https://github.com/adityarajsinghgaharwar456/airbnb-marketplace-performance-analysis)
&nbsp; · &nbsp;
[GitHub Profile](https://github.com/adityarajsinghgaharwar456)

**Thank you for exploring this project.**

</div>
