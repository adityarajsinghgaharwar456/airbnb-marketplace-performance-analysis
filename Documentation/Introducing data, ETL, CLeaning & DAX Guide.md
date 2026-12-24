<div align="center">

# Airbnb Marketplace Performance Analysis
### Data Foundation · ETL · Data Quality · Data Modelling · DAX Catalogue

**Technical documentation | Power Query · Power BI · DAX**

</div>

---

> [!NOTE]
> This document reorganises the original *Introducing data, ETL, Cleaning & DAX Guide* into a GitHub-readable technical reference. The original business rules, dataset descriptions, metric definitions, caveats and DAX logic are retained. Original embedded DAX screenshots are included in `assets/source-dax/` as visual source evidence.

## Contents

- [1. Project purpose and scope](#1-project-purpose-and-scope)
- [2. Source data and ingestion](#2-source-data-and-ingestion)
- [3. Dataset inventory](#3-dataset-inventory)
- [4. Data dictionary](#4-data-dictionary)
- [5. Data model](#5-data-model)
- [6. ETL and standardisation rules](#6-etl-and-standardisation-rules)
- [7. Data-quality observations](#7-data-quality-observations)
- [8. DAX catalogue and KPI configuration](#8-dax-catalogue-and-kpi-configuration)
  - [8.1 Executive overview — growth calculations](#81-executive-overview--growth-calculations)
  - [8.2 Room-type cumulative contribution](#82-room-type-cumulative-contribution)
  - [8.3 Host listing segments and Pareto analysis](#83-host-listing-segments-and-pareto-analysis)
  - [8.4 Superhost share by city](#84-superhost-share-by-city)
  - [8.5 Host performance analysis](#85-host-performance-analysis)
  - [8.6 Property and pricing](#86-property-and-pricing)
  - [8.7 Historical listing trends and market lifecycle](#87-historical-listing-trends-and-market-lifecycle)
  - [8.8 Guest reviews and experiences](#88-guest-reviews-and-experiences)
- [9. Implementation notes and validation checklist](#9-implementation-notes-and-validation-checklist)
- [10. Original visual/code references](#10-original-visualcode-references)

---

## 1. Project purpose and scope

This section documents the technical work that happens between importing the source data and presenting the final Power BI dashboard. It acts as a record of the behind-the-scenes processing, transformations, modelling decisions and calculations used to produce the analytical output.

### Objectives

| Workstream | Scope |
|---|---|
| Data ingestion | Import all source tables into Power Query. |
| Dataset introduction | Document table names, row and column counts, field names and data types. |
| ETL | Clean, transform, normalise and standardise source data. |
| Business-friendly presentation | Rename columns and recode field values so that report users can understand them. |
| Data modelling | Combine listing and review information into the analytical model. |
| DAX catalogue | Record calculated tables, calculated columns and measures used by KPIs and visuals. |

### End-to-end processing overview

```mermaid
flowchart TD
    A["CSV source files"] --> B["Power Query ingestion"]
    B --> C["Data profiling and dictionary review"]
    C --> D["Cleaning and null handling"]
    D --> E["Business-rule transformations"]
    E --> F["Standardised listing and review tables"]
    F --> G["Data modelling / master table"]
    G --> H["DAX calculated tables, columns and measures"]
    H --> I["KPI cards and analytical visuals"]
    I --> J["Power BI dashboard"]
```

## 2. Source data and ingestion

The source file is in CSV format. Four tables are imported:

1. `Listings`
2. `Listings_data_dictionary`
3. `Reviews`
4. `Reviews_data_dictionary`

Only `Listings` and `Reviews` continue into the ETL and analysis process. The two data-dictionary tables are reference material used to understand the meaning of the source columns; they are not part of the analytical fact data.

<details>
<summary><strong>Why retain the data dictionaries during preparation?</strong></summary>

The dictionaries provide definitions for source fields. They help interpret columns correctly before applying transformations and assigning business-friendly names. They are documentation/reference inputs, not analysis tables in the final model.

</details>

## 3. Dataset inventory

| Attribute | Listing table | Review table |
|---|---:|---:|
| Columns | 33 | 4 |
| Rows | 279,712 | 5,373,143 |
| Key role | `listing_id` — primary key | `listing_id` — foreign key |
| Duplicate observation | No duplicate listing rows reported | 320 duplicate `review_id` values reported |

> [!WARNING]
> The source document reports 320 repeated `review_id` values associated with different `listing_id` values. It flags this for investigation rather than treating `review_id` as a confirmed primary key. See [Data-quality observations](#7-data-quality-observations).

## 4. Data dictionary

### 4.1 Listing table

| Source field | Data type | Meaning |
|---|---|---|
| `listing_id` | Whole number | Listing ID |
| `name` | Text | Listing name |
| `host_id` | Whole number | Host ID |
| `host_since` | Date | Date the host joined Airbnb |
| `host_location` | Text | Location where the host is based |
| `host_response_time` | Text | Estimate of how long the host takes to respond |
| `host_response_rate` | Percentage | Percentage of times the host responds |
| `host_acceptance_rate` | Percentage | Percentage of booking requests accepted by the host |
| `host_is_superhost` | Text | Binary field indicating whether the host is a Superhost |
| `host_total_listings_count` | Whole number | Total listings the host has on Airbnb |
| `host_has_profile_pic` | Text | Binary field indicating whether the host has a profile picture |
| `host_identity_verified` | Text | Binary field indicating whether the host identity is verified |
| `neighbourhood` | Text | Neighbourhood containing the listing |
| `district` | Text | District containing the listing |
| `city` | Text | City containing the listing |
| `latitude` | Decimal number | Listing latitude |
| `longitude` | Decimal number | Listing longitude |
| `property_type` | Text | Type of property |
| `room_type` | Text | Airbnb room type |
| `accommodates` | Whole number | Number of guests the listing accommodates |
| `bedrooms` | Whole number | Number of bedrooms |
| `amenities` | Text | Amenities included in the listing |
| `price` | Whole number | Listing price in the respective country's currency |
| `minimum_nights` | Whole number | Minimum nights per booking |
| `maximum_nights` | Whole number | Maximum nights per booking |
| `review_scores_rating` | Whole number | Overall listing rating, out of 100 |
| `review_scores_accuracy` | Whole number | Accuracy score based on what is promoted on Airbnb, out of 10 |
| `review_scores_cleanliness` | Whole number | Listing cleanliness score, out of 10 |
| `review_scores_checkin` | Whole number | Check-in experience score, out of 10 |
| `review_scores_communication` | Whole number | Host communication score, out of 10 |
| `review_scores_location` | Whole number | Listing location score within the city, out of 10 |
| `review_scores_value` | Whole number | Value-for-money score relative to the price, out of 10 |
| `instant_bookable` | Text | Binary field indicating whether the listing can be booked instantly |

### 4.2 Review table

| Source field | Data type | Meaning |
|---|---|---|
| `listing_id` | Whole number | Listing ID; foreign key |
| `review_id` | Whole number | Review ID |
| `date` | Date | Review date |
| `reviewer_id` | Whole number | ID of the customer who submitted the review |

> **Naming note:** Column names changed during ETL. Use the transformed names described in this document when interpreting later DAX formulas.

## 5. Data Modelling

The following architecture diagram presents the complete Power BI model in one view, including the two original source tables, the consolidated Airbnb master table, the calendar table, DAX-generated growth tables, and the segmentation and summary tables used throughout the analysis.

![Airbnb Power BI data model architecture](assets/model/airbnb-data-model-architecture.png)


## 6. ETL and standardisation rules

The transformations are intended to make the data easier to understand and present without changing the intended meaning of the source fields.

### 6.1 Null handling

Blank/null values across columns are replaced with a descriptive placeholder such as `No Records` or `Unknown`, depending on the field.

### 6.2 Host status

The source field `host_is_superhost` is renamed to `host_status`.

| Original value | Standardised value |
|---|---|
| `t` | Superhost |
| `f` | Regular Host |
| `null` | Unknown |

### 6.3 Host response speed

The source field `host_response_time` is renamed to `host_response_speed`.

| Original value | Dashboard-friendly value |
|---|---|
| `within an hour` | Within Hour |
| `within a few hours` | + 1 Hour |
| `within a day` | Same day delivery |
| `a few days or more` | Delayed |
| `null` | Unknown |

### 6.4 Response and acceptance rates

- `host_response_rate`: convert the value into percentage form.
- `host_acceptance_rate`: convert the value into percentage form.

### 6.5 Profile visibility

The source field `host_has_profile_pic` (also referred to in the source notes as `host_has_profile_picture`) is renamed to `Profile visibility`.

| Original value | Standardised value |
|---|---|
| `t` | Visible Profile |
| `f` | Hidden Profile |
| `null` | Unknown |

### 6.6 Property type and room type

The source document lists **Property Type** as a transformation heading but does not specify a mapping rule beneath it.

For `room_type`, null values are filled with `No Records`. The listed room types are:

- Entire place
- Hotel room
- Private room
- Shared room

### 6.7 Districts

The distinct district values documented are:

- Bronx
- Brooklyn
- Manhattan
- No Records
- Queens
- Staten Island

### 6.8 Cities

Seven distinct cities are documented:

1. Bangkok
2. Cape Town
3. Hong Kong
4. Istanbul
5. Mexico City
6. New York
7. Paris

### 6.9 Rating-field renaming

These are customer/listing rating columns whose names are changed for report readability.

| Original column | Standardised name |
|---|---|
| `review_scores_rating` | Overall Rating |
| `review_scores_accuracy` | Listing Accuracy Rating |
| `review_scores_cleanliness` | Cleanliness Rating |
| `review_scores_checkin` | Check-in Experience Rating |
| `review_scores_communication` | Host Communication Rating |
| `review_scores_location` | Location Rating |
| `review_scores_value` | Value for Money Rating |

### 6.10 Booking method

The source field `instant_bookable` is renamed to `booking types`.

| Original value | Standardised value |
|---|---|
| `t` | Instant Booking |
| `f` | Approval Required |
| `null` | No Records |

## 7. Data-quality observations

| Issue | Recorded observation | Analytical implication |
|---|---|---|
| Missing review dates | 86,156 rows have no date | Time-based analysis and growth calculations may be affected. |
| Repeated review IDs | 320 `review_id` values are duplicated across different `listing_id` values | Review-key uniqueness is not established; investigate before treating `review_id` as a primary key. |

> [!IMPORTANT]
> The source document records these issues but does not document a final remediation for either one. This README therefore preserves them as open data-quality observations rather than inventing a resolution.

## 8. DAX catalogue and KPI configuration

This section records the DAX logic described in the source documentation. DAX code is placed in fenced `dax` blocks so that GitHub can apply language-aware code presentation where supported. Original screenshots are also retained under `assets/source-dax/` because they preserve the source code's original dark-editor colour treatment and visual formatting.

> [!NOTE]
> GitHub controls the colours used for Markdown code blocks; a README cannot force the exact Power BI editor theme. The `dax` fence is retained as a semantic language label, but GitHub syntax-colour support depends on GitHub Linguist's available grammar. For exact source colours and token appearance, the original screenshots in `assets/source-dax/` are preserved alongside the editable code text.

> The source document contains some formulas only as embedded screenshots. The text transcriptions below preserve the readable logic; where OCR may not reliably distinguish a character or the screenshot is the only complete record, use the linked original screenshot as the visual authority. Do not silently treat an uncertain OCR transcription as a verified production formula.

### 8.1 Executive overview — growth calculations

The executive overview uses year-on-year (YoY) and month-on-month (MoM) growth calculations. The intent is to display the appropriate growth result dynamically in a single KPI card, depending on whether a month filter is applied.

#### 8.1.1 Listing YoY growth table

A calculated table groups listing counts by calendar year.

```dax
Listing YoY Growth =
SUMMARIZE(
    calender,
    calender[year],
    "Listing", DISTINCTCOUNT('airbnb master table'[listing_id])
)
```

**Annual growth rate** — current-year listing count compared with the previous year.

```dax
Annual_growth_rate =
VAR current_listing =
    'Listing yoy growth'[Listing]
VAR previous_listing =
    LOOKUPVALUE(
        'Listing yoy growth'[Listing],
        'Listing yoy growth'[year],
        'Listing yoy growth'[year] - 1
    )
RETURN
    DIVIDE(current_listing - previous_listing, previous_listing)
```

**YoY growth display** — creates a positive/negative display string and identifies the partial 2008 baseline.

```dax
YoY growth display =
VAR growth =
    'Listing yoy growth'[Annual_growth_rate] * 100
VAR current_year =
    'Listing yoy growth'[year]
RETURN
    IF(
        current_year = 2009,
        "partial 2008 data",
        IF(
            growth > 0,
            "▲ " & FORMAT(growth, "##0.0") & "% YoY",
            IF(
                growth = 0 || ISBLANK(growth),
                "--",
                "▼ " & FORMAT(ABS(growth), "##0.00") & "% YoY"
            )
        )
    )
```

**Documented limitation:** 2009 growth is excluded because the 2008 data is incomplete. A comparison between 2008 and 2009 would therefore be ambiguous.

Original screenshots: `image3.png` (table), `image4.png` (annual growth rate), `image5.png` (YoY display), and `image2.png` (example annual results).

#### 8.1.2 Listing MoM growth table

The monthly table groups listings by year and month and adds a sortable calendar key.

```dax
Listing MoM Growth =
ADDCOLUMNS(
    SUMMARIZE(
        calender,
        calender[year],
        calender[Month_num],
        "Listing", DISTINCTCOUNT('airbnb master table'[listing_id])
    ),
    "Calender_key", [year] * 100 + [Month_num]
)
```

**Monthly growth rate**

```dax
monthly growth rate =
VAR current_listing =
    'Listing MoM Growth'[Listing]
VAR previous_listing =
    LOOKUPVALUE(
        'Listing MoM Growth'[Listing],
        'Listing MoM Growth'[Calender_key],
        'Listing MoM Growth'[Calender_key] - 1
    )
RETURN
    DIVIDE(current_listing - previous_listing, previous_listing)
```

**MoM growth display** — formats the growth result for the KPI label.

```dax
MoM growth display =
VAR growth =
    'Listing MoM Growth'[monthly growth rate] * 100
RETURN
    IF(
        growth > 0,
        "▲ " & FORMAT(growth, "##0.0") & "% MoM",
        IF(
            growth = 0 || ISBLANK(growth),
            "--",
            "▼ " & FORMAT(ABS(growth), "##0.00") & "% MoM"
        )
    )
```

Original screenshots: `image6.png` (monthly table), `image7.png` (monthly growth rate), and `image9.png` (MoM display).

#### 8.1.3 Dynamic listing growth display and colour

The dynamic display switches between MoM and YoY based on whether `Month_Name` is filtered.

```dax
dynamic listing growth display =
IF(
    ISFILTERED(calender[Month_Name]),
    SELECTEDVALUE('Listing MoM Growth'[MoM growth display]),
    SELECTEDVALUE('Listing yoy growth'[YoY growth display])
)
```

The dynamic colour measure is intended to show positive growth in green and negative growth in red. The original screenshot contains the exact colour expression; see `image10.png` and the listing/host colour screenshots in this asset folder.

#### 8.1.4 Host YoY and MoM growth

The host growth tables follow the same logic as the listing growth tables, using distinct host counts.

```dax
Host YoY growth table =
SUMMARIZE(
    calender,
    calender[year],
    "Total Hosts", DISTINCTCOUNT('airbnb master table'[host_id])
)
```

```dax
Host MoM growth table =
ADDCOLUMNS(
    SUMMARIZE(
        calender,
        calender[year],
        calender[Month_num],
        "Total Host", DISTINCTCOUNT('airbnb master table'[host_id])
    ),
    "calender_key", calender[year] * 100 + calender[Month_num]
)
```

The source also documents:
- Host MoM growth calculation using the current and previous month host totals.
- Dynamic Host Growth Display, following the dynamic listing display logic.
- Dynamic Host Growth Color, following the positive/negative colour logic.

Original screenshots: `image11.png` through `image14.png`.

#### 8.1.5 Guest-volume MoM and YoY growth

Guest volume is calculated from review activity using `Reviews[reviewer_id]`.

```dax
guest MoM growth table =
ADDCOLUMNS(
    SUMMARIZE(
        calender,
        calender[year],
        calender[Month_num],
        "Total Guests", COUNT(Reviews[reviewer_id])
    ),
    "calender_key", calender[year] * 100 + calender[Month_num]
)
```

**Guest Volume Growth %**

```dax
Guest Volume Growth % =
VAR current_guest_volume =
    'guest MoM growth table'[Guest Volume]
VAR previous_guest_volume =
    LOOKUPVALUE(
        'guest MoM growth table'[Guest Volume],
        'guest MoM growth table'[calender_key],
        'guest MoM growth table'[calender_key] - 1
    )
RETURN
    DIVIDE(
        current_guest_volume - previous_guest_volume,
        previous_guest_volume
    )
```

The source further documents a `display guest MoM growth` calculated column for a more attractive card label. It also documents a Guest YoY growth table, Guest growth %, Display Guest YoY growth, Dynamic Guest Growth Display and Dynamic Guest Growth Color.

```dax
Guest YoY growth table =
SUMMARIZE(
    calender,
    calender[year],
    "Guest Volume", COUNT(Reviews[reviewer_id])
)
```

```dax
Guest growth % =
VAR current_total_hosts =
    'Guest YoY growth table'[Guest Volume]
VAR previous_total_hosts =
    LOOKUPVALUE(
        'Guest YoY growth table'[Guest Volume],
        'Guest YoY growth table'[year],
        'Guest YoY growth table'[year] - 1
    )
RETURN
    DIVIDE(
        current_total_hosts - previous_total_hosts,
        previous_total_hosts
    )
```

```dax
dynamic Guest growth display =
IF(
    ISFILTERED(calender[Month_Name]),
    SELECTEDVALUE('guest MoM growth table'[display Guest MoM growth]),
    SELECTEDVALUE('Guest YoY growth table'[Display Guest YoY growth])
)
```

Original screenshots: `image15.png` through `image22.png`.

#### 8.1.6 Average price growth

The average price MoM table groups the average listing price by year and month.

```dax
avg. price MoM growth table =
ADDCOLUMNS(
    SUMMARIZE(
        calender,
        calender[year],
        calender[Month_num],
        "Avg. price", AVERAGE('airbnb master table'[price])
    ),
    "calender_key", calender[year] * 100 + calender[Month_num]
)
```

**Average price growth %**

```dax
avg. price Growth % =
VAR current_avg_price =
    'avg. price MoM growth table'[Avg. price]
VAR previous_avg_price =
    LOOKUPVALUE(
        'avg. price MoM growth table'[Avg. price],
        'avg. price MoM growth table'[calender_key],
        'avg. price MoM growth table'[calender_key] - 1
    )
RETURN
    DIVIDE(current_avg_price - previous_avg_price, previous_avg_price)
```

The source also documents:
- `display avg. price MoM growth`
- `avg. price YoY growth table`
- `avg. price Growth %` for the YoY table
- `display avg. price YoY growth`
- `dynamic avg. price growth display`
- `dynamic avg. price growth color`

The dynamic display selects the MoM result when a month is filtered; otherwise, it selects the YoY result.

Original screenshots: `image23.png`, `image25.png`, `image27.png`, `image29.png`–`image35.png`.

#### 8.1.7 Average rating growth

The average rating MoM table groups the average overall rating by year and month.

```dax
Avg. rating MoM growth table =
ADDCOLUMNS(
    SUMMARIZE(
        calender,
        calender[year],
        calender[Month_num],
        "average Rating", AVERAGE('airbnb master table'[overall_rating])
    ),
    "calender_key", calender[year] * 100 + calender[Month_num]
)
```

**Average rating growth %**

```dax
avg. rating Growth % =
VAR current_guest_volume =
    'Avg. rating MoM growth table'[Average Rating]
VAR previous_guest_volume =
    LOOKUPVALUE(
        'Avg. rating MoM growth table'[Average Rating],
        'Avg. rating MoM growth table'[calender_key],
        'Avg. rating MoM growth table'[calender_key] - 1
    )
RETURN
    DIVIDE(
        current_guest_volume - previous_guest_volume,
        previous_guest_volume
    )
```

The source also documents:
- `display avg. rating MoM growth`
- `avg. rating YoY growth table`
- `display avg. price YoY growth` (the source heading uses this name in the rating section)
- `dynamic avg. rating growth display`
- `dynamic avg. rating growth color`

Original screenshots: `image24.png`, `image26.png`, `image28.png`, `image36.png`, and `image37.png`.

### 8.2 Room-type cumulative contribution

The room-type cumulative analysis ranks room types using review volume and calculates cumulative review contribution.

**Rank room type**

```dax
rank room type =
RANKX(
    ALL('airbnb master table'[room_type]),
    CALCULATE(COUNT('airbnb master table'[review_id])),
    ,
    DESC,
    Dense
)
```

**Total reviews**

```dax
total_reviews =
CALCULATE(
    COUNT('airbnb master table'[review_id])
)
```

**Room type cumulative review %**

```dax
room type cumulative review % =
VAR current_rank = [rank room type]
VAR cumulative_sum =
    SUMX(
        TOPN(
            current_rank,
            ALL('airbnb master table'[room_type]),
            [total_reviews],
            DESC
        ),
        [total_reviews]
    )
RETURN
    DIVIDE(
        cumulative_sum,
        CALCULATE(
            [total_reviews],
            REMOVEFILTERS('airbnb master table'[room_type])
        )
    ) * 100
```

The document refers to this analysis as both **Room Type cumulative %** and **Room Type Weightage**. The cumulative percentage is intended for a clustered column chart.

Original screenshots: `image38.png`, `image39.png`, `image40.png`, and `image46.png`.

### 8.3 Host listing segments and Pareto analysis

A calculated table, `Segment_Host_listings`, groups hosts by their total listing-count bands. The source business-rule bands are:

- `>100`
- `51 - 100`
- `11 - 50`
- `5 - 10`
- `2-4`
- `1 only`

```dax
Segment_Host_listings =
GROUPBY(
    SELECTCOLUMNS(
        Listing,
        "Host total listing",
        IF(
            Listing[host_total_listings_count] > 100,
            ">100",
            IF(
                Listing[host_total_listings_count] > 50,
                "51 - 100",
                IF(
                    Listing[host_total_listings_count] > 10,
                    "11 - 50",
                    IF(
                        Listing[host_total_listings_count] >= 5,
                        "5 - 10",
                        IF(
                            Listing[host_total_listings_count] > 1,
                            "2-4",
                            "1 only"
                        )
                    )
                )
            )
        )
    ),
    [Host total listing],
    "Total Listing",
    COUNTX(CURRENTGROUP(), [Host total listing])
)
```

**Ranking**

```dax
ranking =
RANKX(
    Segment_Host_listings,
    Segment_Host_listings[Total Listing],
    ,
    DESC
)
```

**Cumulative sum %**

```dax
cumulative sum % =
VAR current_rank =
    Segment_Host_listings[ranking]
VAR cumulative_sum =
    CALCULATE(
        SUM(Segment_Host_listings[Total Listing]),
        FILTER(
            Segment_Host_listings,
            Segment_Host_listings[ranking] <= current_rank
        )
    )
RETURN
    DIVIDE(
        cumulative_sum,
        SUM(Segment_Host_listings[Total Listing])
    )
```

This cumulative measure is intended for Pareto analysis and visualising the cumulative contribution of the host listing segments.

Original screenshots: `image41.png`–`image44.png`.

### 8.4 Superhost share by city

The source documents a measure named `Superhost per total listing %`, intended for use in tooltips to show the share of listings within each city relative to the total across cities.

```dax
Superhost per total listing % =
DIVIDE(
    DISTINCTCOUNT('airbnb master table'[listing_id]),
    CALCULATE(
        DISTINCTCOUNT('airbnb master table'[listing_id]),
        REMOVEFILTERS('airbnb master table'[city])
    )
) * 100
```

> **Naming clarification:** The formula counts distinct listings and removes the city filter. The source labels it as a Superhost measure, but the displayed expression does not apply a Superhost filter. The name and formula should be reconciled in the Power BI model before relying on it as a Superhost-specific KPI.

### 8.5 Host performance analysis

#### 8.5.1 KPI card measures

| Measure | Purpose |
|---|---|
| Average listings per host | Average number of listings managed per host |
| Average response rate | Average percentage of host responses |
| Average acceptance rate | Average percentage of booking requests accepted |
| Average guest per host | Average number of distinct reviewers associated with each host |

**Average listings per host**

```dax
avg. listing per host =
DIVIDE(
    DISTINCTCOUNT(Listing[listing_id]),
    DISTINCTCOUNT(Listing[host_id])
)
```

**Average response rate** — source formula retained in its documented structure.

```dax
Avg. Response Rate =
DIVIDE(
    SUMX(
        'airbnb master table',
        'airbnb master table'[host_response_rate] * 100
    ),
    COUNT('airbnb master table'[host_response_rate]) * 100
) * 100
```

**Average acceptance rate**

```dax
Avg. Acceptance Rate =
DIVIDE(
    SUMX(
        'airbnb master table',
        'airbnb master table'[host_acceptance_rate] * 100
    ),
    COUNT('airbnb master table'[host_acceptance_rate]) * 100
) * 100
```

**Average guest per host**

```dax
Avg. Guest Per Host =
DIVIDE(
    DISTINCTCOUNT('airbnb master table'[reviewer_id]),
    DISTINCTCOUNT('airbnb master table'[host_id])
)
```

#### 8.5.2 Host annual performance area chart

**Total distinct hosts**

```dax
total distinct hosts =
DISTINCTCOUNT('airbnb master table'[host_id])
```

**Cumulative reviewer %**

```dax
cumulative reviewer % =
VAR currrent_year =
    MAXX(calender, calender[year])
VAR cumulative_sum =
    CALCULATE(
        COUNT('airbnb master table'[reviewer_id]),
        FILTER(
            ALL(calender[year]),
            calender[year] <= currrent_year
        )
    )
RETURN
    DIVIDE(
        cumulative_sum,
        CALCULATE(
            COUNT('airbnb master table'[reviewer_id]),
            ALL(calender[year])
        )
    )
```

This measure calculates the cumulative share of reviewers recorded up to the selected/current year relative to reviewer activity across all years.

#### 8.5.3 Host distribution matrix

The matrix segments hosts by two attributes:
- Profile visibility
- Host verification status

The four documented measures are percentage shares of distinct hosts.

| Segment | Documented interpretation |
|---|---|
| Visible Profile + Verified Host | Visible profile and verified identity; strongest trust-oriented segment |
| Visible Profile + Unverified Host | Visible profile without verification |
| Invisible Profile + Verified Host | Verified host with limited profile visibility |
| Invisible Profile + Unverified Host | Neither visible profile nor verified identity; least-transparent segment |

**Visible profile + verified host**

```dax
visible profile + verified host =
ROUND(
    DIVIDE(
        CALCULATE(
            DISTINCTCOUNT('airbnb master table'[host_id]),
            'airbnb master table'[Profile visibility] = "Visible profile"
                && 'airbnb master table'[host_verification_status] = "Host Verified"
        ),
        DISTINCTCOUNT('airbnb master table'[host_id])
    ) * 100,
    2
) & "%"
```

**Visible profile + unverified host**

```dax
visible profile + unverified host =
ROUND(
    DIVIDE(
        CALCULATE(
            DISTINCTCOUNT('airbnb master table'[host_id]),
            'airbnb master table'[Profile visibility] = "Visible profile"
                && 'airbnb master table'[host_verification_status] = "Unverified Host"
        ),
        DISTINCTCOUNT('airbnb master table'[host_id])
    ) * 100,
    2
) & "%"
```

**Invisible profile + verified host**

```dax
invisible profile + verified host =
ROUND(
    DIVIDE(
        CALCULATE(
            DISTINCTCOUNT('airbnb master table'[host_id]),
            'airbnb master table'[Profile visibility] = "No Profile"
                && 'airbnb master table'[host_verification_status] = "Host Verified"
        ),
        DISTINCTCOUNT('airbnb master table'[host_id])
    ) * 100,
    2
) & "%"
```

**Invisible profile + unverified host**

```dax
invisible profile + unverified host =
ROUND(
    DIVIDE(
        CALCULATE(
            DISTINCTCOUNT('airbnb master table'[host_id]),
            'airbnb master table'[Profile visibility] = "No Profile"
                && 'airbnb master table'[host_verification_status] = "Unverified Host"
        ),
        DISTINCTCOUNT('airbnb master table'[host_id])
    ) * 100,
    2
) & "%"
```

#### 8.5.4 Host verification status — line and stacked column chart

The source repeats the average response-rate formula for this visual and explains the function roles:

- `SUMX()` iterates through records and converts the stored response-rate values into percentage form.
- `COUNT()` counts non-blank response-rate records.
- `DIVIDE()` performs safe division and avoids a division-by-zero error.

The exact formula is listed in [KPI card measures](#851-kpi-card-measures).

### 8.6 Property and pricing

#### 8.6.1 Price segmentation

A calculated table categorises prices into business-defined ranges. The source states that the categorisation thresholds were framed as a business rule by the project author.

| Price condition | Segment label |
|---|---|
| Price > 1,000 | `1000+` |
| Price > 500 | `500-1000` |
| Price > 200 | `200-500` |
| Price > 75 | `75-200` |
| Otherwise | `0-75` |

```dax
Price segmentation =
GROUPBY(
    SELECTCOLUMNS(
        'airbnb master table',
        "price range",
        IF(
            'airbnb master table'[price] > 1000,
            "1000+",
            IF(
                'airbnb master table'[price] > 500,
                "500-1000",
                IF(
                    'airbnb master table'[price] > 200,
                    "200-500",
                    IF(
                        'airbnb master table'[price] > 75,
                        "75-200",
                        "0-75"
                    )
                )
            )
        )
    ),
    [price range],
    "total guests",
    COUNTX(CURRENTGROUP(), [price range])
)
```

The source describes additional fields for the segmentation table:

**Ranking**

```dax
ranking =
RANKX(
    'Price segmentation',
    'Price segmentation'[total guests],
    ,
    DESC
)
```

**Cumulative sum %**

```dax
cumulative sum % =
VAR current_rank =
    'Price segmentation'[ranking]
VAR cumulative_sum =
    CALCULATE(
        SUM('Price segmentation'[total guests]),
        FILTER(
            ALL('Price segmentation'),
            [ranking] <= current_rank
        )
    )
RETURN
    DIVIDE(
        cumulative_sum,
        SUM('Price segmentation'[total guests])
    )
```

> **Source terminology:** The grouped count column is named `total guests` in the source formula, although it counts rows in the price-range grouping. Retain this source naming in the transcription, but validate whether a clearer name such as `listing_count` is more accurate in the production model.

### 8.7 Historical listing trends and market lifecycle

The source describes a historical trend analysis that measures the performance of each room type across different timelines. It documents four room-type booking measures.

```dax
Entire Place bookings =
CALCULATE(
    DISTINCTCOUNT(Listing[listing_id]),
    Listing[room_type] = "Entire place"
)
```

```dax
Hotel room bookings =
CALCULATE(
    DISTINCTCOUNT(Listing[listing_id]),
    Listing[room_type] = "Hotel room"
)
```

```dax
Private room bookings =
CALCULATE(
    DISTINCTCOUNT(Listing[listing_id]),
    Listing[room_type] = "Private room"
)
```

```dax
Shared room bookings =
CALCULATE(
    DISTINCTCOUNT(Listing[listing_id]),
    Listing[room_type] = "Shared room"
)
```

### 8.8 Guest reviews and experiences

#### 8.8.1 Rating segmentation table

A summary table groups listing accuracy ratings into three bands:

- `8-10 rating`
- `5-7 rating`
- `<5 rating`

```dax
rating pattern summary =
GROUPBY(
    SELECTCOLUMNS(
        Listing,
        "rating segments",
        SWITCH(
            TRUE(),
            Listing[accuracy_rating] > 7, "8-10 rating",
            Listing[accuracy_rating] >= 5, "5-7 rating",
            "<5 rating"
        )
    ),
    [rating segments],
    "accuracy rating count",
    COUNTX(CURRENTGROUP(), [rating segments])
)
```

**Percentage of accuracy rating count**

```dax
% accuracy rating count =
'rating pattern summary'[accuracy rating count]
    / CALCULATE(
        SUM('rating pattern summary'[accuracy rating count]),
        ALL('rating pattern summary')
    )
```

#### 8.8.2 Host communication rating distribution

```dax
Host Communication rating count =
VAR current_rating =
    'rating pattern summary'[rating segments]
RETURN
    SWITCH(
        TRUE(),
        current_rating = "8-10 rating",
            CALCULATE(
                COUNT(Listing[host_communication_rating]),
                Listing[host_communication_rating] >= 8
            ),
        current_rating = "5-7 rating",
            CALCULATE(
                COUNT(Listing[host_communication_rating]),
                Listing[host_communication_rating] >= 5
            ),
        current_rating = "<5 rating",
            CALCULATE(
                COUNT(Listing[host_communication_rating]),
                Listing[host_communication_rating] < 5
            )
    )
```

```dax
% Host Communication rating =
DIVIDE(
    'rating pattern summary'[Host Communication rating count],
    CALCULATE(
        SUM('rating pattern summary'[Host Communication rating count]),
        ALL('rating pattern summary')
    )
)
```

#### 8.8.3 Check-in rating distribution

```dax
check-in rating count =
VAR current_rating =
    'rating pattern summary'[rating segments]
RETURN
    SWITCH(
        TRUE(),
        current_rating = "8-10 rating",
            CALCULATE(
                COUNT(Listing[Checkin_experience_rating]),
                Listing[Checkin_experience_rating] >= 8
            ),
        current_rating = "5-7 rating",
            CALCULATE(
                COUNT(Listing[Checkin_experience_rating]),
                Listing[Checkin_experience_rating] >= 5
            ),
        current_rating = "<5 rating",
            CALCULATE(
                COUNT(Listing[Checkin_experience_rating]),
                Listing[Checkin_experience_rating] < 5
            )
    )
```

```dax
% check-in rating count =
DIVIDE(
    'rating pattern summary'[check-in rating count],
    CALCULATE(
        SUM('rating pattern summary'[check-in rating count]),
        ALL('rating pattern summary')
    )
)
```

#### 8.8.4 Location rating distribution

```dax
location rating count =
VAR current_rating =
    'rating pattern summary'[rating segments]
RETURN
    SWITCH(
        TRUE(),
        current_rating = "8-10 rating",
            CALCULATE(
                COUNT(Listing[location_rating]),
                Listing[location_rating] >= 8
            ),
        current_rating = "5-7 rating",
            CALCULATE(
                COUNT(Listing[location_rating]),
                Listing[location_rating] >= 5
            ),
        current_rating = "<5 rating",
            CALCULATE(
                COUNT(Listing[location_rating]),
                Listing[location_rating] < 5
            )
    )
```

```dax
% location rating count =
DIVIDE(
    'rating pattern summary'[location rating count],
    CALCULATE(
        SUM('rating pattern summary'[location rating count]),
        ALL('rating pattern summary')
    )
)
```

#### 8.8.5 Cleanliness rating distribution

```dax
cleanliness rating count =
VAR current_rating =
    'rating pattern summary'[rating segments]
RETURN
    SWITCH(
        TRUE(),
        current_rating = "8-10 rating",
            CALCULATE(
                COUNT(Listing[cleanliness_rating]),
                Listing[cleanliness_rating] >= 8
            ),
        current_rating = "5-7 rating",
            CALCULATE(
                COUNT(Listing[cleanliness_rating]),
                Listing[cleanliness_rating] >= 5
            ),
        current_rating = "<5 rating",
            CALCULATE(
                COUNT(Listing[cleanliness_rating]),
                Listing[cleanliness_rating] < 5
            )
    )
```

```dax
% cleanliness rating count =
DIVIDE(
    'rating pattern summary'[cleanliness rating count],
    CALCULATE(
        SUM('rating pattern summary'[cleanliness rating count]),
        ALL('rating pattern summary')
    )
)
```

#### 8.8.6 Value-for-money rating distribution

```dax
value-for-money rating count =
VAR current_rating =
    'rating pattern summary'[rating segments]
RETURN
    SWITCH(
        TRUE(),
        current_rating = "8-10 rating",
            CALCULATE(
                COUNT(Listing[value_for_money_rating]),
                Listing[value_for_money_rating] >= 8
            ),
        current_rating = "5-7 rating",
            CALCULATE(
                COUNT(Listing[value_for_money_rating]),
                Listing[value_for_money_rating] >= 5
            ),
        current_rating = "<5 rating",
            CALCULATE(
                COUNT(Listing[value_for_money_rating]),
                Listing[value_for_money_rating] < 5
            )
    )
```

```dax
% value-for-money rating count =
DIVIDE(
    'rating pattern summary'[value-for-money rating count],
    CALCULATE(
        SUM('rating pattern summary'[value-for-money rating count]),
        ALL('rating pattern summary')
    )
)
```

---

## 9. Implementation notes and validation checklist

The following checks are important before treating the documented calculations as final production logic. They are validation prompts, not claims that the original project has already applied these changes.

- [ ] Confirm the final table names and field names in the `.pbix` file. The source document uses both `Listing`, `Reviews`, and `'airbnb master table'`.
- [ ] Confirm the calendar table name and spelling (`calender` appears in the source formulas).
- [ ] Confirm that the calendar table is related to the correct date field and that the date column is suitable for time analysis.
- [ ] Investigate the 86,156 blank review dates and document the chosen treatment.
- [ ] Investigate the 320 repeated `review_id` values and establish the correct review grain/key.
- [ ] Confirm whether the master table is at listing grain or listing-review grain after the left join.
- [ ] Review all denominators for measures calculated on the joined table to avoid counting duplicated listing rows unintentionally.
- [ ] Validate the growth calculations around year boundaries and month boundaries. A numeric key such as `YYYYMM - 1` does not represent the previous month correctly at January-to-December transitions without additional handling.
- [ ] Confirm the intended treatment of the first year and incomplete years in YoY calculations.
- [ ] Check that rate fields are stored consistently (for example, decimal fractions versus whole percentage values) before applying `* 100`.
- [ ] Confirm whether the response-rate and acceptance-rate measures should be simple averages or weighted averages.
- [ ] Review the `Superhost per total listing %` measure: its formula currently calculates a city's share of all listings and does not explicitly filter Superhosts.
- [ ] Confirm the `Price segmentation` table's `total guests` label: the formula counts rows in each price band.
- [ ] Confirm rating-band boundaries. In the source, `>= 5` is used for the 5–7 band without an explicit `<= 7` condition; this means values above 7 are also counted by that branch when applied to other rating columns.
- [ ] Confirm whether all four room-type measures are counts of listings or bookings. The formulas use `DISTINCTCOUNT(Listing[listing_id])`, not a booking fact table.
- [ ] Verify the exact DAX expressions against the live Power BI model before deployment, especially where the source formula is available only as a screenshot.

## 10. Original visual/code references

The original Word document contains embedded screenshots of DAX formulas, intermediate tables and KPI examples. They are preserved without image editing in `assets/source-dax/`.

| Original asset | Use in this documentation |
|---|---|
| `image1.png`–`image2.png` | KPI/table example visuals and listing growth output |
| `image3.png`–`image14.png` | Listing and host YoY/MoM growth logic |
| `image15.png`–`image22.png` | Guest-volume growth logic |
| `image23.png`–`image37.png` | Average price and average rating growth logic |
| `image38.png`–`image40.png`, `image45.png`, `image46.png` | Room-type ranking and cumulative review contribution |
| `image41.png`–`image44.png` | Host listing segmentation, ranking and cumulative contribution |

> Original screenshots are source references, not substitutes for validating the DAX against the current `.pbix` model. Some screenshots contain code that OCR cannot reliably transcribe character-for-character; the original image is retained for comparison.

---

<div align="center">

**Airbnb Marketplace Performance Analysis**  
*Technical documentation — Data ingestion, ETL, modelling and DAX*

</div>

### Original DAX and visual screenshots

<details>
<summary><strong>Source tables and listing-growth output</strong></summary>

**image1.png**  
![image1.png](assets/source-dax/image1.png)

**image2.png**  
![image2.png](assets/source-dax/image2.png)

**image3.png**  
![image3.png](assets/source-dax/image3.png)

**image4.png**  
![image4.png](assets/source-dax/image4.png)

**image5.png**  
![image5.png](assets/source-dax/image5.png)

</details>

<details>
<summary><strong>Listing and host YoY / MoM growth</strong></summary>

**image6.png**  
![image6.png](assets/source-dax/image6.png)

**image7.png**  
![image7.png](assets/source-dax/image7.png)

**image8.png**  
![image8.png](assets/source-dax/image8.png)

**image9.png**  
![image9.png](assets/source-dax/image9.png)

**image10.png**  
![image10.png](assets/source-dax/image10.png)

**image11.png**  
![image11.png](assets/source-dax/image11.png)

**image12.png**  
![image12.png](assets/source-dax/image12.png)

**image13.png**  
![image13.png](assets/source-dax/image13.png)

**image14.png**  
![image14.png](assets/source-dax/image14.png)

</details>

<details>
<summary><strong>Guest-volume growth</strong></summary>

**image15.png**  
![image15.png](assets/source-dax/image15.png)

**image16.png**  
![image16.png](assets/source-dax/image16.png)

**image17.png**  
![image17.png](assets/source-dax/image17.png)

**image18.png**  
![image18.png](assets/source-dax/image18.png)

**image19.png**  
![image19.png](assets/source-dax/image19.png)

**image20.png**  
![image20.png](assets/source-dax/image20.png)

**image21.png**  
![image21.png](assets/source-dax/image21.png)

**image22.png**  
![image22.png](assets/source-dax/image22.png)

</details>

<details>
<summary><strong>Average price and rating growth</strong></summary>

**image23.png**  
![image23.png](assets/source-dax/image23.png)

**image24.png**  
![image24.png](assets/source-dax/image24.png)

**image25.png**  
![image25.png](assets/source-dax/image25.png)

**image26.png**  
![image26.png](assets/source-dax/image26.png)

**image27.png**  
![image27.png](assets/source-dax/image27.png)

**image28.png**  
![image28.png](assets/source-dax/image28.png)

**image29.png**  
![image29.png](assets/source-dax/image29.png)

**image30.png**  
![image30.png](assets/source-dax/image30.png)

**image31.png**  
![image31.png](assets/source-dax/image31.png)

**image32.png**  
![image32.png](assets/source-dax/image32.png)

**image33.png**  
![image33.png](assets/source-dax/image33.png)

**image34.png**  
![image34.png](assets/source-dax/image34.png)

**image35.png**  
![image35.png](assets/source-dax/image35.png)

**image36.png**  
![image36.png](assets/source-dax/image36.png)

**image37.png**  
![image37.png](assets/source-dax/image37.png)

</details>

<details>
<summary><strong>Room-type ranking and cumulative reviews</strong></summary>

**image38.png**  
![image38.png](assets/source-dax/image38.png)

**image39.png**  
![image39.png](assets/source-dax/image39.png)

**image40.png**  
![image40.png](assets/source-dax/image40.png)

**image45.png**  
![image45.png](assets/source-dax/image45.png)

**image46.png**  
![image46.png](assets/source-dax/image46.png)

</details>

<details>
<summary><strong>Host listing segments and Pareto calculations</strong></summary>

**image41.png**  
![image41.png](assets/source-dax/image41.png)

**image42.png**  
![image42.png](assets/source-dax/image42.png)

**image43.png**  
![image43.png](assets/source-dax/image43.png)

**image44.png**  
![image44.png](assets/source-dax/image44.png)

</details>

