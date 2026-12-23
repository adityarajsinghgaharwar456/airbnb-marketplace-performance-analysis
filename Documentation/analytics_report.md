<!--add-->
<img src="assets/banner.svg" alt="" width="100%">
<!--/add-->

# Airbnb Marketplace Performance Insights

<!--add-->
**Business Intelligence & Market Research Report** · Data Analyst Portfolio Project

## Contents

- [About Airbnb](#about-airbnb)
- [Detailed Business Insights Reporting](#detailed-business-insights-reporting)
- [Executive overview](#executive-overview)
  - [City-wise Listing Distribution](#city-wise-listing-distribution)
  - [Review Trends](#review-trends)
  - [Host Verification Trends](#host-verification-trends)
  - [Host Total Listing Ownership Segmentation](#host-total-listing-ownership-segmentation)
  - [Booking Type Frequency](#booking-type-frequency)
- [Host Performance Analysis](#host-performance-analysis)
  - [KPIs Observations](#kpis-observations)
  - [Host Status](#host-status)
  - [Listing & Guest per Host Trends](#listing-guest-per-host-trends)
  - [Host Verfication Status](#host-verfication-status)
  - [Host v/s Reviewer Distribution Overview](#host-v-s-reviewer-distribution-overview)
  - [Host Distribution Matrix](#host-distribution-matrix)
- [Market & Location Dynamics](#market-location-dynamics)
  - [City-wise linting and guest(reviews) distribution analysis.](#city-wise-linting-and-guest-reviews-distribution-analysis)
  - [City-wise Guests per Listing v/s Avg. Price](#city-wise-guests-per-listing-v-s-avg-price)
  - [City-wise Market Positioning Analysis](#city-wise-market-positioning-analysis)
- [Property & Pricing](#property-pricing)
  - [Price category & total guests](#price-category-total-guests)
  - [Accommodation + Avg. price](#accommodation-avg-price)
  - [Guest Room Type Preferences Analysis](#guest-room-type-preferences-analysis)
  - [Historical Listing Trends & Market Lifecycle Analysis (2010–2020)](#historical-listing-trends-market-lifecycle-analysis-2010-2020)
- [Guest Rating & Experience](#guest-rating-experience)
  - [Guest Rating Distribution & Satisfaction Analysis](#guest-rating-distribution-satisfaction-analysis)
  - [Room Type - Guest demand v/s Rating](#room-type-guest-demand-v-s-rating)
- [Key Takeaways](#key-takeaways)
- [Recommendation](#recommendation)

<details>
<summary><strong>Report overview (analytical areas)</strong></summary>

```mermaid
flowchart LR
  A[Executive overview] --> B[Host Performance] --> C[Market & Location] --> D[Property & Pricing] --> E[Guest Rating & Experience] --> F[Key Takeaways]
  classDef c fill:#FF5A5F,stroke:#222222,color:#ffffff
  class A,B,C,D,E,F c
```

</details>
<!--/add-->

<!--add-->
<img src="assets/divider.svg" alt="" width="100%">
<!--/add-->

<a id="about-airbnb"></a>

## About Airbnb

- Introduction:

  - This report aims to present in-depth analysis of Airbnb's business data, covering its key operational dimensions, including listings, host performance, guest reviews, geographical markets, pricing, and property types. The primary objective is to examine the available historical data, identify meaningful patterns and trends, and extract insights that explain different aspects of Airbnb's marketplace performance.

  - Beyond presenting numbers and visual trends, the analysis also aims to investigate the underlying factors influencing business performance. It explores key achievements, emerging opportunities, operational challenges, and areas of concern while examining how different business dimensions are connected and influence one another.

  - Ultimately, the purpose of this analysis is not just to describe what has happened, but to understand why certain patterns exist, where the business may be facing challenges, and what actions could help improve performance.

- Broard Business Questions / Objective of Analysis to answer:-

  - How large is the marketplace in terms of listings, hosts and recorded guest reviews?

  - How various room types,property types are performing on different timeline or seasons?

  - What are the aspects of business where customer ratings are not good?? Discuss its reason too

  - Which host characteristics and operating behaviours are associated with stronger engagement or guest satisfaction?

  - how business is performing on different cities, neighbourhood, districts. Is there any city which couldn’t able to attract guests or any season where it failed generate enough demand

  - Are booking demands evenly distributed or concentrated

- Key Business assumption for analysis of this project:-

  - Year 2018 and 2021 would not be taken into consideration because of partial data available for these years

  - Total distinct review_id count would be consider as total guest visit or stay in Airbnb as anyone would only review if he/she stayed or booked airbnb.

  - Same review_id or any reviewer giving 2+ review for same place in the same time would be considered as data error and would impact our analysis. However, we would not delete randomly such reviewers or reviewers. We would consider only distinct review_id count. **E.g-**

![Duplicate review_id example](assets/duplicate_review_example.png)

  - We will not take distinct reviewer_id count because of 1 reviewer may give reviews for multiple places in different timeline

<!--add-->
<img src="assets/divider.svg" alt="" width="100%">
<!--/add-->

<a id="detailed-business-insights-reporting"></a>

## Detailed Business Insights Reporting:-

<!--add-->
<img src="assets/divider.svg" alt="" width="100%">
<!--/add-->

<a id="executive-overview"></a>

## Executive overview

Establish the overall scale and structure of the Airbnb marketplace, then identify where listings and reviews are concentrated across booking type, host status, room type, property type and time.

#### Key Findings/ Insights:-

1)  **Card Visals Findings:-**

> #### Business Questions:-
>
> - How large is Airbnb's marketplace in terms of total listings and active hosts?
>
> - How much guest activity has Airbnb generated through its marketplace?
>
> - What does the **average listing price** indicate about Airbnb's overall pricing position?
>
> - How guests are satisfied with accommodation and services offered across the platform?

<!--add-->
<table>
<tr>
<td align="center" width="33%"><h3>279K+</h3><sub>listings</sub></td>
<td align="center" width="33%"><h3>181K+</h3><sub>hosts</sub></td>
<td align="center" width="33%"><h3>1.5</h3><sub>listing per host</sub></td>
</tr>
<tr>
<td align="center" width="33%"><h3>5.3 million</h3><sub>guest interactions</sub></td>
<td align="center" width="33%"><h3>608.79</h3><sub>marketplace average price</sub></td>
<td align="center" width="33%"><h3>93.78/100</h3><sub>average rating</sub></td>
</tr>
</table>
<!--/add-->

| **Observation Area** | **Finding** |
|---|---|
| Marketplace Scale | Airbnb maintains a large marketplace with **279K+ listings** supported by **181K+ hosts →** indicating that each host is managing about **1.5 listing per host** which further highlights that there are enough number of hosts to manage each listing and no pressure are concentrated on single hosts |
| Guest Engagement | More than **5.3 million guest interactions** demonstrate strong platform utilization and consistent customer demand. |
| Pricing Position | The marketplace average price of **608.79** indicates a balanced accommodation mix spanning budget, mid-range, and premium segments. |
| Customer Satisfaction | An average rating of **93.78/100** reflects excellent guest satisfaction and overall service quality across properties. |

---

<a id="city-wise-listing-distribution"></a>

### City-wise Listing Distribution

> #### Business Questions:
>
> - Which cities contribute the highest number of listings to Airbnb's total marketplace?
>
> - Does a higher listing count also indicate a higher concentration of Superhosts?
>
> - Which cities have developed a stronger Superhost community despite having a smaller listing inventory?
>
> - How does the distribution of Superhosts across cities relate to their overall guest ratings and host performance?
>
> - Should Airbnb continue expanding its largest markets, or should greater attention be given to cities with stronger host performance but lower listing availability?

![City-wise Listing Distribution](assets/city_wise_listing_distribution.png)

#### Key Findings:-

2)  **Paris becomes the leading city in terms of listing count with 64.69k listing, But not in terms of % sharing of superhost** which is only **14.35%.** Mexico city, despite lasting 7<sup>th</sup> rank in terms of total listing have largest % sharing of superhost → **46.8%(3X higher)**

    1.  **Impact:-**

        1.  A higher Superhost concentration can strengthen the perceived reliability of a marketplace.

        2.  Guests may find more friendly environment and better overall experience due to trusted and more reliable superhost assistance

        3.  Hence, overall rating would also be better here as compare to other cities

            - Paris over all rating → **92.2 / 100**

            - Mexico city → **94.15 / 100 (Highest among all cities)**

        4.  Host Response rate is also higher where super host shares higher weightage.E.g-

            - Paris response rate

    2.  **Recommendation:-**

        1.  Airbnb should focus on increasing the proportion of high-performing hosts by encouraging and supporting regular hosts to achieve Superhost status.

        2.  Rather than relying solely on promoting existing Superhosts, the business can introduce a structured Superhost Development Programme to help regular hosts understand and meet the required performance standards.

        3.  Guidebook may outline eligibility criteria, performance expectations and best practices required to become a Superhost. Like improving response time, booking acceptance, listing accuracy, cleanliness, check-in experience and guest communication.

3)  **Capetown marks as lowest listing contributer → Only 19.09K listings,** Despite its relatively smaller marketplace presence, the city demonstrates strong host performance through **higher Superhost representation, excellent response rates, and strong guest ratings.**

    1.  **Overall Rating → 94.21 %**

    2.  **Avg. Response Rate → 93 %**

    3.  **Superhost % share → 31.3%**

**Implication:** This highlights a marketplace where service quality appears to outweigh inventory volume, presenting an opportunity for future expansion without compromising customer experience.

4)  **Listing Concentration Across Major Cities -** Top 3 cities → **Paris, New York and Sydney,** are alone representing about **48% of total listing**.

    1.  **Reason:**

        1.  There may be higher number tourist traffic due to their globally recognised attractions, cultural significance and international appeal.

        2.  Higher business opportunities due to presence of higher number of companies attracts large number of people for business trip, generating additional accommodation requirements from business travellers.

        3.  Consistent inflow of tourists and business travellers may encourage more property owners to enter the short-term rental market.

    2.  **Impact:**

        1.  Majority of listing are concentrated in three major markets, creating strong opportunities for revenue generation but also increasing exposure to city-specific market disruptions

        2.  Open doors for business to generate enough facilities so that it can meet all customers demand along with higher satisfaction rate

    3.  **Recommendation:**

        1.  Airbnb should prioritise **market-specific capacity planning and service-quality management** in these high-concentration cities.

        2.  This includes strengthening host onboarding, maintaining listing quality and improving guest-support infrastructure to support market demand without compromising customer experience.

        3.  But this does not mean over-dependency on certain areas only because any mishappenings in any city will cause huge revenue fall due to its higher revenue and profit weightage.

        4.  Hence, balance approach should be adopted so that any drops in guest in higher demand cities would be cover by other cities

---

<a id="review-trends"></a>

### Review Trends

> #### Busines Questions:-
>
> - How has Airbnb's recorded guest activity evolved throughout its historical growth journey?
>
> - Which period represents the strongest expansion phase, and how much did it contribute to total recorded review activity?
>
> - What factors may have supported the rapid growth in guest activity before 2019?
>
> - Why did recorded guest activity decline sharply after reaching its peak in 2019?
>
> - what measures could help the business recover from such disruptions?

![Review Trends](assets/review_trends.png)

#### Key Findings:-

1)  Hypergrowth phase(between <strong>2016-2019</strong>) contributes <strong>major expansion phase</strong> in Airbnb's marketplace activity, contributing approximately <strong>75.47%</strong> of all recorded reviews<strong>. 2019 alone</strong> accounted for <strong>30.40% of total reviews</strong>, making it the strongest year in the available historical record<strong>.</strong>

    1.  **Possible Reasons**

        1.  **Highest addition of number of hosts and listings** have expanded Airbnb's accommodation availability. Notably, approximately **44.17%** of the hosts joined during 2016–2019.

        2.  **Increasing platform adoption:** post foundation phase poses Growing familiarity for uses to try Airbnb as promotional campaign during foundation phases already marks Airbnb presence in all corners of countries.

        3.  Expansion across cities, addition of multiple propertytypes and host segments may have **strengthened Airbnb's marketplace presence** and guest engagement.

    2.  **Business Impact**

        1.  sustained increase in review activity indicates substantial growth in customer engagement and marketplace usage.

        2.  Increasing activity **creates opportunities** to strengthen host acquisition, property availability and customer retention.

        3.  **Operational pressure:** Rapid growth also increases the importance of maintaining listing quality, host responsiveness and acceptance rate consistent guest so that higher demand do not compromise with guest facilities and satisfact→ rating must remain consistent

    3.  **Recommendation:**

        1.  Sudden growth spike during hypergrowth phase realises that business should always ready with backup plan that comfortably handles over-demand pressure. It can includes

            - Maintain **a pipeline of potential hosts and listings** in high-demand locations to rapidly increase accommodation availability during peak booking periods.

            - Deploy a **dedicated reserve poo**l of pre-trained, background-verified hosts with proven high-performance scores

            - Guidelines should be made on different level based on guest traffics ((Normal, High, Critical Demand)

            - ) so that all staffs are always trained to manage over-crowd of fuest smoothly and effectively

            - **Use Predictive Demand Forecasting:** Generate pattern of booking habits of guests based on historical data and also read exernal factor like festive season, cultural events timingsetc. that can influence booking demand

2)  **Sudden fall in Bookings** as reviews count **fall** after **2019** by **-53.3 % continue to deteriorate –**

    1.  **Reason:-**

        1.  **It is natural process** that review volumes stabilizes or declines after periods of rapid growth and reaches to its peak ,but the rate of decline observed here exceeds normal market correction patterns.

            - **This** could signal emerging challenges in sustaining marketplace demand and growth momentum.

        2.  Fall in addition of more listing and shortage of hosts causes challenge for Airbnb to accommodate more and more guests

        3.  After 2019 whole world faced global health crisis due to covid-1 pandemic, causing shutdown of economy which furthus brought travel restrictions, lockdowns and reduced mobility, severely affecting the hospitality and accommodation industry.

        4.  Reduced travel activity may have affected host confidence and willingness to continue operating their properties.

        5.  global pandemic

    2.  **Impact:-**

        1.  **Lower accommodation activity** may have **reduced earning opportunities** for hosts, as a result It raises concern of cutting various listing from airbnb to minimise cost.

        2.  **Due to fall in Airbnb bookings, average price raises by 7 -10%** to coverup the cost, which further becomes factor of demand fall as during tighten economy nobody wants to pay extra for services

        3.  sharp decline in reviews indicates a substantial reduction in recorded guest engagement, putting pressure on Airbnb's marketplace operations.

    3.  **Recommendation**

        1.  Strengthen marketplace resilience through flexible pricing and host-retention strategies.

        2.  Airbnb should encourage hosts to adopt **competitive, demand-responsive pricing** during periods of reduced travel activity.

        3.  The platform should also support host retention through **flexible listing arrangements**, **targeted incentives**

3)  **Entire-place listings dominate Airbnb's room-type portfolio**, contributing approx.. **65% of total listings** and also generating **73.34%** of all recorded reviews. Together, **entire places and private rooms** account for approximately **97% of review activity**, while **hotel rooms and shared rooms** contribute only around **3%.**

    1.  **Possible Reasons**

        1.  Entire places offer **greater privacy, independence and flexibility**, making them potentially more suitable for families, groups and longer stays.

        2.  Private rooms may attract budget-conscious or individual travellers, while shared rooms are limited to narrower customer segment.

        3.  Shared spaces may **not meet the privacy and comfort expectations** of a large section of Airbnb customers.

    2.  **Business Implications**

        1.  **Core marketplace dependency:** Airbnb's review activity is heavily concentrated in entire-place listings, making this category particularly important to marketplace performance. But this also poses risk of overdependency on specific room type and underutilization of other room types

        2.  **Underutilised growth opportunity:** Private rooms account for approximately **31% of listings** but contribute only **23.81% of reviews**, indicating an opportunity to improve their marketplace engagement.

    3.  **Recommendation**

        1.  **Prioritise the entire-place segment while improving the competitiveness of underperforming room categories.** It can be done through quality-focused host acquisition and listing improvements.

        2.  For private rooms, the platform should encourage hosts to improve privacy, cleanliness, amenities and pricing competitiveness.

        3.  Shared-room listings could be promoted more strategically towards budget-friendly like solo travellers and other suitable customer segments.

---

<a id="host-verification-trends"></a>

### Host Verification Trends

> #### Business Questions:-
>
> - What proportion of Airbnb's host community has completed identity verification?
>
> - Is the platform maintaining sufficient verification coverage across its host base?
>
> - What business risks may arise from the presence of a considerable number of unverified hosts?
>
> - How can stronger identity verification improve marketplace credibility and guest confidence?

![Host Verification status](assets/host_verification_status.png)

#### Key Findings:-

1)  **Majority of the hosts are verified** as they represents **87.12 %** of the total hosts and rest **12.81%** **of the hosts are** **unverified** and hence, they lack credibility and trust

    1.  **Possible Reason:**

        1.  **Professional hosting practices:** Hosts managing multiple properties may be more likely to complete verification as part of maintaining an established hosting presence.

        2.  **Airbnb prioritises trusted hosts participation** – its verification processes may encourage hosts to establish verified profiles to strengthen their credibility with potential guests.

    2.  **Business Implications:**

        1.  A high verified-host contribution can **support marketplace credibility** and help guests feel more confident when choosing accommodation.

        2.  **Verification gap:** The unverified segment represents an opportunity to strengthen identity verification coverage and improve transparency across the host community.

        3.  However, some unverified segment→ **12.8%** may create additional uncertainty for guests, particularly when comparing otherwise similar listings.

    3.  Recommendation

> Strengthen host verification coverage through targeted verification initiatives

---

<a id="host-total-listing-ownership-segmentation"></a>

### Host Total Listing Ownership Segmentation

> #### Busines Questions:-
>
> - What proportion of Airbnb's host community has completed identity verification?
>
> - Is the platform maintaining sufficient verification coverage across its host base?
>
> - What business risks may arise from the presence of a considerable number of unverified hosts?
>
> - How can stronger identity verification improve marketplace credibility and guest confidence?

![Host total listing segments](assets/host_total_listing_segments.png)

#### Key Findings:-

1)  **Hosts with single listing ownership have largest share among total hosts** → **54% (150989 hosts) ,** proving to be largest hosts segment

    1.  **Possible Reasons:**

        1.  Airbnb allows even small Individual property owners to enter the short-term rental market by listing a single available property.

        2.  Homeowners may use Airbnb to generate additional income from their existing residential properties.

        3.  Many hosts may earn high profits from even single listing as a result, more participation of hosts with just single listing

    2.  **Business Impact:**

        1.  **Providing opportunity to large base of individual property owners** to help Airbnb maintain a diverse accommodation inventory.

        2.  **Host complete dependency** on single listing also raises concern as any fault or problems like staff shortage, cleanlingness issue, infrastructure maintenance etc. created in listing causes poor guest experience and badly impact overall rating

    3.  **Recommendation:** Airbnb should strengthen its individual-host ecosystem through **simplified registration process, hosting guidance and performance support.** Also, provide financial support in case of problems discussed above, so that such hosts also ready with emergency or backup plans.

Such steps can help retain small property owners and encourage them to expand their portfolios over time.

2)  **Continuous increasing weightage of hosts, having 2-10 listing → 33% approx. –** This highlights the importance of hosts managing multiple properties within Airbnb's supply ecosystem.

    1.  **Possible Reasons:**

        1.  **Business expansion:** Successful individual hosts may reinvest their earnings into additional properties.

        2.  **Growing experience:** Hosts familiar with Airbnb's platform may find it easier to manage multiple listings.

    2.  **Business Impact:**

        1.  Multi-property hosts can contribute **additional accommodation supply** without requiring Airbnb to acquire properties itself.

        2.  **Operational efficiency:** multi-property hosts may create opportunities for more structured host support.

        3.  Profit stability- as any issue raises in any particular property does not lead to sudden hold on business as in case with single listing owner. Multi- listing owner can continue business through other listing

    3.  **Recommendation**: Introduce a dedicated multi-property host development programme to increase weightage of more experienced and recognised hosts in Airbnb business. This will ensure high grade service and wins customer trusts

3)  **Only limited number of hosts that handles 100+ listing → 4% (15349 Hosts)**

    1.  **Impact:**

        1.  High chances of over-pressure on hosts if sudden hike in bookings

        2.  Risk of revenue fall or major listings gap if any hosts of this segment delist themselves from Airbnb

    2.  Recomedation:

        1.  **Contract based agreement** with hosts having such high number of listing that bound them to remain with airbnb for certain number of year(5-10 years), depends on contracts

        2.  **Dedicated committee to be created by Airbnb for premium hosts that handles 90+ listings:** so that proper monitoring can be done on these hosts and also ensure smooth connectivity between hosts and Airbnb

---

<a id="booking-type-frequency"></a>

### Booking Type Frequency

> #### Business Questions:-
>
> - How many Airbnb listings allows guests to book instantly and how many of listings requiring host approval?
>
> - Which booking type demonstrates stronger host responsiveness and booking acceptance performance?
>
> - Does instant booking provide guests with a more convenient and reliable reservation experience?
>
> - What prevents a larger proportion of hosts from adopting instant booking?
>
> - How can Airbnb encourage eligible hosts to adopt instant booking without compromising booking security and host control?

![Booking Type frequency](assets/booking_type_frequency.png)

#### Key Findings:-

1)  **Airbnb's marketplace has a slightly higher proportion of approval-required listings → (53.98%) than instant-bookable listings→ (46.02%).** However, instant-bookable listings demonstrate both **stronger host responsiveness and acceptance performance.**

average host response rate → **94.74%** V/s approval-required listings **→ 91.97%**

average acceptance rate → **99%** V/s approval-required listings → **89%**

1.  **Possible Reason:**

    1.  Instant booking secured highe response rate because it allows guests to confirm accommodation without waiting for host approval, making the reservation process quicker and more convenient.

    2.  Hosts enabling instant booking may be more proactive in managing availability, maintaining listing and responding to guest requirements

    3.  Approval-required hosts may prefer to evaluate guest profile thoroughly before accepting request → causing delays in booking or slightly more chances of rejection

2.  **Business Implications:**

    1.  **Improved booking experience:** Instant booking can reduce reservation delays and provide guests with greater certainty while selecting accommodation.

    2.  **Stress-free booking** in case of instant booking type as customer don’t need to think about chances of getting rejection during reservation process. While, in case of approval required booking, there may be chances of rejection, therefore, more uncertainity

    3.  **Providing convenience and relaxation**: Listings offering instant confirmation may become more attractive to guests who prioritise convenience and quick booking decisions.

3.  **Recommendation:**

    1.  Encourage eligible hosts to adopt instant booking while maintaining proper profile verification and quality service delivery.

    2.  Airbnb should educate approval-required hosts about the potential benefits of instant booking, simplify its activation process and provide better availability-management tools.

<!--add-->
<img src="assets/divider.svg" alt="" width="100%">
<!--/add-->

<a id="host-performance-analysis"></a>

## Host Performance Analysis

---

<a id="kpis-observations"></a>

### KPIs Observations

> #### Business Questions:--
>
> - How efficiently are hosts managing their available property listings?
>
> - How responsive are hosts when guests contact them with enquiries or booking requirements?
>
> - What proportion of booking requests do hosts accept on average?
>
> - How much guest activity is generated relative to the number of hosts operating on the platform?
>
> - Do the current host performance indicators reflect a healthy and sustainable hosting ecosystem?

#### Key KPI Observations and Findings:-

| **KPI**                          | **Observation**                                                                                                              | **Business Insight**                                                                                                                          | **Business Implication**                                                                                                                      |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Average Listings per Host**    | Hosts manage an average of **37.5 listings per host**.                                                                       | The marketplace appears to have a **significant presence of multi-property hosts** rather than being dominated by individual property owners. | Higher listing concentration per host can improve operational efficiency but may increase dependency on a smaller group of high-volume hosts. |
| **Average Response Rate**        | Hosts maintain an average response rate of **86.59%**, with top-performing hosts achieving **100% responsiveness**.          | Hosts engagement levels are strong, demonstrating a commitment to timely guest communication.                                                 | High responsiveness can enhance guest trust, improve booking conversion rates, and contribute positively to overall platform satisfaction.    |
| **Average Host Acceptance Rate** | Hosts accept approximately **85.23%** of booking requests on average, while some achieve a perfect **100% acceptance rate**. | Most hosts are actively accommodating guest requests, suggesting healthy marketplace liquidity and booking accessibility.                     | Strong acceptance behavior reduces booking friction and helps maintain a positive user experience for potential guests.                       |
| **Average Guests per Host**      | Each host serves an average of **24.45 guests**.                                                                             | Hosts are attracting and serving asuitable volume of guests, indicating healthy marketplace activity and customer reach.                      | A higher guest volume per host reflects strong demand levels and may support sustainable host earnings and platform growth.                   |

---

<a id="host-status"></a>

### Host Status:-

> #### Business Questions:-
>
> - How do Superhosts and Regular Hosts compare in terms of their contribution to total recorded guest activity?
>
> - Are Superhosts demonstrate better guest ratings, response rates and booking acceptance rates than Regular Hosts?
>
> - What factors may explain the performance gap between Superhosts and Regular Hosts?
>
> - What practices followed by successful Superhosts can be adopted by Regular Hosts to improve their performance?

![Host Status](assets/host_status.png)

#### Key Findings:-

1)  **Superhosts contribute 43.99% of recorded reviews, while demonstrating considerably stronger performance in all 3 indicators-** Their average overall rating stands at **96.85** compared with **92.80** for Regular Hosts. Similarly, Superhosts record a **97.23%** response rate and **97%** acceptance rate, outperforming Regular Hosts at **89.65% and 90%,** respectively.

| **Indicators**           | **Superhost** | **Regular hosts** |
|--------------------------|---------------|-------------------|
| **Hosts % Contribution** | 43.99%        | 55.93%            |
| **Avg. Response Rate**   | **97.23%**    | 89.65             |
| **Avg. Acceptance Rate** | **97%**       | 90                |
| **Avg. Overall Rating**  | **96.85%**    | 92.80%            |

1.  **Possible Reasons**

    1.  **Premium service quality:** Superhosts may maintain better standards in guest communication, property management and overall hosting experience.

    2.  **Greater hosting experience: Hosts professional & kind gesture** and familiarity with guest expectations may contribute to stronger performance.

    3.  **Faster responses and higher booking acceptance** indicate greater responsiveness and commitments towards guest requirements.

2.  **Business Implications**

    1.  **Stronger guest experience:** Higher ratings and responsiveness can strengthen guest confidence and marketplace credibility.

    2.  More Bookings by superhosts mean more earning opportunity because **Superhosts records higher average listing price** **(456.29 versus 364.07.**

        - But, this also make **less affordable for middle-class or lower class of society** which represents majority section of society

    3.  **Enhancing Airbnb reputation and goodwill –** as superhosts ensures each guests visting them must experience superb hospitality and hence great overall satisfaction

3.  **Recommendation**

Airbnb should promote superhost by encouraging their best-practice among other hosts too . Morevover, successful hosting practices can be used as benchmarks to improve service quality across the wider host community.

2)  **Regular Hosts contributes larger share in total guests accomodation (55.93%),** yet demonstrate comparatively weaker performance across all three indicators as we can observe in above indicator table.

    1.  **Possible Reasons**

        1.  **Inconsistent hosting practices:** Some regular hosts may lack structured processes for managing guest communication, booking requests and property maintenance.

        2.  **Negatively impacting Airbnb performance:** Variations in experience and operational practices may contribute to the performance gap.

    2.  **Business Implications**

        1.  **High performance delivering potential:** Since Regular Hosts contribute more than half of recorded reviews, improving their performance could have a meaningful impact on overall guest experience.

        2.  **Guest satisfaction concerns:** Lower average ratings may affect guest confidence and the competitiveness of regular-host listings.

        3.  **Greater participation of average hosts** who may lack the ability to deliver the high service standards expected by Airbnb.

    3.  **Recommendation**

**Focus should be more on regular – superhost coversion. Many steps that can be taken**

1.  Introduce a structured **Regular-to-Superhost Development Programme** featuring personalised performance reports,

2.  Introduce hosting guidelines and measurable improvement targets.

3.  Airbnb should identify individual performance gaps and provide targeted recommendations to improve host responsiveness, booking acceptance and guest satisfaction.

4.  But at the same time, also ensure price stability and even smart pricing management so that each class of people can easily afford Airbnb

---

<a id="listing-guest-per-host-trends"></a>

### Listing & Guest per Host Trends:-

> #### Business Questions:-
>
> - How has the average number of listings managed per host changed throughout Airbnb's historical journey?
>
> - Has guest activity per host increased at the same pace as the expansion of host portfolios?
>
> - Which historical phase represents the strongest growth in guest activity per host?
>
> - Why did guest activity per host decline sharply during the market contraction phase?
>
> - What does the difference between listing growth and guest activity reveal about the efficiency and sustainability of Airbnb's host ecosystem?

![Listing and Guest per Host Trends](assets/listing_guest_per_host_trends.png)

1)  **Early Expansion (2011–2013) -**

**Key Finding:** Avg. Guest participation per host increased from 10 to 12, while average listings per host rose from 12 to 34, reaching its highest displayed value in this initial phase in 2013.

1.  **Possible Reasons**

    1.  **Initial marketplace expansion:** Increasing awareness of Airbnb may have encouraged more property owners to participate.

    2.  **Growing customer adoption:** Rising familiarity with alternative accommodation platforms may have attracted more travellers.

    3.  **Gaining market presence:** Existing hosts may have added properties to capture emerging accommodation opportunities

2.  **Business Implications**

    1.  **Supply expansion:** Increasing listings per host indicates potential growth in host portfolios.

3.  **Recommendation**

> Focus on strengthening the early host ecosystem through simplified onboarding, host education and trust-building initiatives to establish a sustainable foundation for future growth.

2)  **Growth Stability (2014–2017) - Sustained marketplace growth**

**Key Finding:** Avg. Guestparticipation per host increased consistently from **14 to 22**, representing approximately **57% growth** during this phase. However, average listings per host fluctuated between 17 and 30 rather than following a consistent upward trajectory.

1.  **Possible Reasons**

    1.  **Increasing platform adoption:** Growing customer awareness and acceptance may have supported sustained guest activity.

    2.  **Changing host strategies:** Hosts may have prioritised improvements in quality service delivery and maintain consistent standards, instead of just building listings

    3.  **Fluctuation in Avg.** listing per hosts may also indicates that , sustained listing had been already created during expansion phase, as a result, no more fucus requires in expanding listing per hosts

    4.  **Growing accommodation choices:** Expansion of Airbnb's overall marketplace may have helped attract more guests.

2.  **Business Implications**

    1.  **Stronger guest engagement:** Consistent growth in guest activity indicates increasing marketplace participation.

    2.  **Uneven supply expansion:** Fluctuating listings per host suggest that guest-side growth was not matched by consistent host portfolio expansion.

    3.  Consistent gap in guest participation and listing growth in long run would not be good for business in long run

3.  **Recommendation**

Prioritise host retention and operational efficiency. Encourage existing hosts to improve listing quality and capacity while supporting qualified hosts interested in expanding their property portfolios.

3)  **Peak Growth (2018–2019)**

Guest activity per host reached its highest level →**25** in 2019, reflecting the strongest performance across the observed period. Meanwhile, average listings per host showed an **unusual spike to 200 in 2018 before falling sharply to 10 in 2019**.

1.  **Possible Reasons**

    1.  **Strong marketplace adoption:** Continued growth in Airbnb's global presence may have contributed to higher guest activity.

    2.  **More participation of high-grade hosts** who own 50+ listings, with some hosts independently managing over 100 properties.

        - Their growing presence reflects the **platform's strong reputation** in the hospitality sector and demonstrates **Airbnb's ability to attract large-scale hosts** and property investors.

    3.  **Increasing travel participation:** because of increase in business travel activity or any big cultural event may have supported accommodation demand.

2.  **Business Implications**

    1.  **Peak guest engagement:** The rising guest-per-host indicator suggests strong marketplace activity leading into 2019.

    2.  **Supply-side inconsistency:** The sharp movement in listings per host raises questions about the stability of host joining process.

    3.  **Growth sustainability:** Maintaining service quality becomes increasingly important as guest activity rises.

3.  **Recommendation**

Use this period as a benchmark for understanding Airbnb's historical growth drivers.

4)  **Market Contraction (2020–2021)**

**Key Finding:** Airbnb experienced a **sharp reversal** in both indicators. Avg. Guest activity per host **declined from 25 in 2019 to 11 in 2020**.But, on the other hand Average listings per host increases from 10 to 30 between 2019 and 2020.

1.  **Possible Reasons:**

    1.  **COVID-19 pandemic:** International travel restrictions, lockdowns and mobility limitations severely disrupted the hospitality industry.

    2.  **Reduced travel demand:** Health concerns and economic uncertainty may have discouraged leisure and business travel.

    3.  **Hosts miscalculated strategy-** Increasing participation of hosts with higher listing in the hope of attracting customers lead to bad judgement may suffer loss

2.  **Business Implications**

    1.  **Declining marketplace activity:** The sharp fall in guest activity indicates substantial disruption to Airbnb's marketplace.

    2.  **Host sustainability concerns:** Reduced hosting opportunities may have affected the earning potential of property owners.

    3.  **Operational pressure:** Lower marketplace activity could have placed pressure on host as it become difficult to mange costs of maintenance and continuing business in long run

3.  **Recommendation**

Adopt resilient marketplace strategy Like:-

1.  flexible pricing, host-retention support and geographical diversification. Airbnb should also strengthen its ability to respond to external disruptions while maintaining service quality and guest confidence.

---

<a id="host-verfication-status"></a>

### Host Verfication Status:-

> #### Business Questions:-
>
> - What percentage of Superhosts and Regular Hosts have completed identity verification?
>
> - Is there a significant verification gap between the two host categories?
>
> - Does the higher verification rate among Superhosts indicate a stronger focus on credibility and professional hosting practices?
>
> - How can Airbnb improve verification coverage among Regular Hosts to establish a more trusted hosting environment?

![Host Verification Status](assets/host_verification_by_status.png)

#### Key Findings:-

1)  **Superhosts have a significantly higher verification rate (85.05%) than Regular Hosts (68.95%), representing a gap of 16.10 percentage points.** This indicates that identity verification is more prevalent among Superhosts, although verification alone does not determine Superhost eligibility.

1.  **Possible Reasons**

    1.  **Superhost shows Greater commitment to the platform,** that’s why , they prefer to fullfill all requirement under code of conduct of business

    2.  **Trust and credibility:** Hosts who prioritise building guest confidence may be more proactive in completing verification requirements.

    3.  **Superhost eligibility criteria-** Business may require hosts to complete verification process to get superhost status

2.  **Business Implications**

    1.  **Trust advantage:** Higher verification coverage among Superhosts promotes their credibility and provide guests with greater confidence when selecting accommodation.

    2.  **Verification gap:** Around 31.05% of Regular Hosts remains unverified, increasing concern for business to take necessary stepts to complete their verification process, otherwise it prevent customers to prefer Airbnb for stay due to lack of trust.

    3.  **Marketplace credibility:** Improving verification coverage among Regular Hosts could help establish a more consistent level of trust across Airbnb's host ecosystem.

3.  **Recommendation**

Airbnb should prioritise identity verification among Regular Hosts through simplified verification procedures, timely reminders and clear communication about its benefits.

---

<a id="host-v-s-reviewer-distribution-overview"></a>

### Host v/s Reviewer Distribution Overview

> #### Business Questions:-
>
> - How has the cumulative growth of Airbnb's host community changed over the years?
>
> - How has cumulative guest-review activity progressed in comparison with host expansion?
>
> - During which period did guest activity begin growing faster than the addition of new hosts?
>
> - Does the growing gap between guest activity and host participation indicate better utilisation of existing hosts or potential pressure on available accommodation?
>
> - How can Airbnb maintain a balance between host expansion, guest activity and service quality?

![Host v/s Reviewer Distribution overview](assets/host_vs_reviewer_distribution.png)

1)  **Rapid Expansion of Airbnb's Host and Guest Ecosystem**

**Airbnb experienced substantial growth in both its host base and guest activity, particularly after 2015.** The cumulative share of distinct hosts increased from 16.46% in 2015 to 71.83% in 2019, while cumulative reviewer contribution accelerated from 16.33% to approximately 97% over the same period.

1.  **Possible Reasons**

    1.  **Increasing platform adoption:** Growing awareness and acceptance of Airbnb may have encouraged more property owners to join the platform.

    2.  **Increasing international tourism and alternative accommodation preferences** may have attracted more guests.

    3.  **growing host base** provides more accommodation choices, potentially attracting additional guests and encouraging further host participation.

2.  **Business Implications**

    1.  **Strong marketplace expansion:** Increasing host participation and guest activity indicate substantial growth in Airbnb's marketplace ecosystem.

    2.  **Increasing requirement of effective quality management:** As rapidly expanding host and guest base increases the need of investments in supply maintenance, hiring more staff, standardised service delivery.

3.  **Recommendation**

> Airbnb should continue expanding its host ecosystem through targeted host acquisition while strengthening onboarding, performance monitoring and guest-support infrastructure to sustain marketplace growth.

2)  **Guest Activity Outpaces Host Expansion During 2017–2019**

**A significant divergence emerges between cumulative host growth and cumulative reviewer contribution during 2017–2019.** By 2018, cumulative reviewer contribution had reached 81.23%, compared with only 71.83% for distinct hosts. This suggests that guest traffic was accumulating faster than host participation during this period.

1.  **A. Possible Reasons**

    1.  **Higher activity among existing hosts:** Established hosts may have been receiving more guest engagement without a proportionate increase in their property portfolios.

    2.  **Increase hosts marketplace utilization efficiency:** More time spends by hosts with Airbnb lead them to better understand its business strategy, improve coordination between Airbnb and Hosts. Also, business made continuous policy revision and adoption that promotes listing efficiency

    3.  **Growing customer retention:** Repeated visits by travellers may have contributed to higher review activity.

2.  **Business Implications**

    1.  **More earning at consistent cost:** The marketplace appears to have generated increasing guest activity relative to its host base.

    2.  **Potential capacity pressure:** Increasing guest activity relative to host growth may create pressure on hosts(which are limited) to meet all customers requirement , as a result, it may negatively impact quality in services and overall customer statisfaction

3.  **Recommendation**

    1.  Airbnb should focus on continuous quality service monitoring to ensure any detoriation in service delivery would be checked immediately

    2.  Built multi-level guest traffic management sytem to effectively manage such extraordinary situation

---

<a id="host-distribution-matrix"></a>

### Host Distribution Matrix:--

> #### Business Questions:-
>
> 1.  How many hosts maintain visible profiles along with completed identity verification?
>
> 2.  What proportion of hosts have completed verification but still do not maintain visible profiles?
>
> 3.  How significant is the presence of hosts who have neither visible profiles nor verified identities?
>
> 4.  Does completing identity verification alone provide sufficient profile transparency to build guest confidence?
>
> 5.  What steps can Airbnb take to improve both profile visibility and verification coverage across its host community?

![Host Distribution Matrix](assets/host_distribution_matrix.png)

#### Key Findings:-

1)  <strong>The majority of Airbnb hosts (66.87%) maintain visible profiles and have completed identity verification, indicating a strong foundation of profile transparency and host credibility.</strong> However<strong>, 32.64% o</strong>f hosts are <strong>verified but have invisible profile</strong>, hindering their potential to win customers confidence on them<strong>.</strong> Only a small proportion have no visible profile, including unverified status 0.28%

    1.  **Possible Reasons**

        1.  Most hosts may recognise the importance of **maintaining visible profiles** and completing identity verification to establish **credibility** among potential guests.

        2.  **Underutilization of Verified host** **with no profile** because Verification only does not gurantee credibility and trust. Therefore, customer would unable to show confidence on them during booking due to lack of their complete profile info

        3.  **Limited profile engagement:** A small segment of hosts may not prioritise profile visibility or maintaining complete profile information.

    2.  **Business Implications**

        1.  **Strong trust foundation:** The large proportion of visible and verified profiles supports marketplace **transparency** and can **strengthen guest confidence.**

        2.  **Verification gap:** The 32.64% of hosts with visible profile -but-unverified raise concern of loosing credibility and may fail to attract customer demand.

        3.  **Profile transparency:** While representing only **0.28%** of hosts, the presence of hosts without visible profiles or verified identities highlights potential transparency and accountability concerns within the platform."

    3.  **Recommendation**

> Airbnb should introduce targeted verification reminders, simplify the verification process and communicate its benefits to hosts. Additionally, encourage hosts without visible profiles to complete their profile information, strengthening transparency and guest confidence across the marketplace.

2)  **Significant Data Gap in Host Response-Time Information**

**Approximately 107K host records fall under the "No Records" category, representing nearly 59% of the total records displayed.** This means response-time information is unavailable for a substantial portion of the host population, limiting the ability to assess overall host responsiveness accurately.

1.  **Business Implications**

    1.  **Incomplete performance assessment:** Airbnb cannot reliably evaluate responsiveness across its entire host ecosystem when a large proportion of records lack response-time information.

    2.  **Potential decision-making bias:** Performance comparisons based only on available records may not represent the behaviour of the overall host population.

2.  **Recommendation**

Airbnb should strengthen host-performance data collection by encouraging hosts to maintain active communication and ensuring response-time information is consistently recorded.

3)  **approximately 47% of host response time is within an hour, while around 68% host response take slightly longer time.** However, approximately **13.5%** fall into the delayed-response category. More importantly, the average response rate drops sharply to just 9.10% among hosts classified as delayed, compared with 98.34% for hosts responding within an hour. Hence Host response time shares direct relation with host response rate.

    1.  **Possible Reasons:**

        1.  **Lack hosts managerial skill and unprofessional attitude** causes delay in responding to guests

        2.  **Faster and smoother Response** **Is directly proportional to Higher customer satisfaction** and excellent overall rating. That’s why 90%+ Host Tries their best to Keep their response faster

        3.  **Limited host availability** or the host suffering burden of managing multiple listings may result in delayed response times.

    2.  **Business Implications**

        1.  **Guest experience advantage:** Faster responses can improve communication, reduce booking uncertainty and strengthen guest confidence.

        2.  **Performance gap:** The substantial difference between fast and delayed responders highlights an opportunity to improve communication standards across the host community.

        3.  **Delayed communication may discourage** prospective guests and create a less convenient booking experience.

    3.  **Recommendation**

        1.  Airbnb should encourage hosts to adopt faster communication practices through automated notifications, response-time reminders and messaging tools. Particular attention should be given to delayed responders through targeted performance feedback and practical guidance on maintaining timely guest communication.

<!--add-->
<img src="assets/divider.svg" alt="" width="100%">
<!--/add-->

<a id="market-location-dynamics"></a>

## Market & Location Dynamics

---

<a id="city-wise-linting-and-guest-reviews-distribution-analysis"></a>

### City-wise linting and guest(reviews) distribution analysis.

> #### Business Questions:-
>
> - Which cities contribute the highest share of Airbnb's total listing inventory?
>
> - Does the distribution of recorded guest activity follow the same pattern as listing distribution across cities?
>
> - Which cities generate disproportionately higher guest activity compared with their available listing inventory?
>
> - Are there cities where listing supply is considerably higher but guest activity remains relatively low?
>
> - How can Airbnb identify markets where existing accommodation supply is being utilised more effectively and replicate their successful practices elsewhere?

#### Key Findings:-

1)  <strong>Paris contributes 23.13% of Airbnb's total listing inventory,</strong> making it the <strong>largest market</strong> among the ten cities. However, its share of recorded reviews <strong>(22.59%)</strong> is slightly lower than its share of listings<strong>.</strong> In contrast, <strong>Rome</strong> contributes just <strong>9.88%</strong> of listings but generates <strong>20.72%</strong> of reviews<strong>,</strong> indicating substantially higher review activity relative to its inventory.

    1.  **Possible Reasons**

        1.  **Tourism concentration:** Paris is famous for its multiple cultural heritage site and known for international tourism hotspot, cultural attractionsetc. As a result it helps in supporting a large accommodation inventory.

        2.  **Higher guest engagement in Rome:** Rome's historical and cultural attractions may contribute to stronger accommodation activity and guest engagement.

        3.  **Differences in marketplace utilisation:** Variations in property age, guest preferences, length of stay and review behaviour may influence the difference between listing and review contributions.

    2.  **Business Implications**

        1.  **Dominance of presence:** Paris provides Airbnb with substantial marketplace presence and accommodation variety.

        2.  **High-engagement opportunity:** Rome demonstrates stronger review activity relative to its inventory, making it an interesting market for understanding successful marketplace utilisation.

        3.  Rome marketplace demonstrates Higher revenue at minimal cost which can be used as benchmark for other cities. It would help Airbnb to build strategy to achieve that target and increase their profit

> ![City-wise listing and guest distribution](assets/city_listing_guest_distribution.png)

3.  **Recommendation**

    1.  Airbnb should adopt city-specific marketplace strategies rather than applying a uniform expansion approach. In Paris, prioritise listing quality, host performance and sustainable supply management. In Rome, investigate the factors driving higher review activity and identify practices that could be replicated in other markets.

    2.  Don’t just start increasing listing randomly, it should first investigate local tourism activity, regulatory conditions, host participation and guest engagement to identify markets with sustainable growth potential.

        - E.g Paris unnecessarily have higher listing whereas rome have higher guest traffic but have limited listing

<!-- -->

2)  **Marketplace Activity Is Concentrated in a Small Group of Cities**

**Paris, Rome and New York collectively contribute approximately 62% of total recorded reviews, while the top five cities account for approximately 78%.** This indicates that Airbnb's guest traffic engagement is heavily concentrated in a relatively small number of geographical markets.

1.  **Possible Reasons**

    1.  **Central Tourism attraction Hotspot:** These cities attract substantial international and domestic travellers, supporting accommodation demand.

    2.  **Commercial and cultural importance:** Their business ecosystems, international connectivity, Long Historical presence and cultural significance may attract different categories of travellers.

    3.  **Uneven market development:** Differences in tourism infrastructure, Airbnb adoption and local accommodation markets may contribute to varying levels of marketplace activity.

    4.  **Difference is Govt.** **support** for promotion of toturism sector- countries where these small segment of cities made heavy investment on promoting cultural heritage site

2.  **Business Implications**

    1.  **Geographical concentration:** Heavy dependence on a limited number of markets can expose Airbnb to city-specific economic, regulatory and travel disruptions.

    2.  **High revenue opportunity from these small group of cities**

    3.  **Market diversification:** Strengthening presence across multiple geographical markets could improve the resilience of Airbnb's marketplace.

3.  **Recommendation**

    1.  Airbnb should made separate business management and promotion policy for all group of cities

    2.  Balance approach should be undertaken to promote equal contribution from all cities and reduce overdependency on certain cities only

    3.  Investigate factors and strategies that helps these cities to perform better and use for other cities too

<!-- -->

3)  **Entire-Place Accommodation Dominates Supply Across Cities**

    1.  **Key Finding:**

**Entire-place listings represent the dominant accommodation category across all ten cities, contributing approximately 65.07% of Airbnb's total Listing and 73.34% of recorded reviews**

2.  **Possible Reasons:**

    1.  **Privacy and independence:** Entire-place accommodation may attracts families, couples and groups seeking private living spaces.

    2.  **Greater accommodation flexibility:** Entire properties provide guests with more flexibilities, control over their stay, facilities and daily routines.

    3.  **Different travel requirements:** Private and shared rooms may cater to narrower customer segments, while entire places serve a broader range of travel needs.

3.  **Business Implications**

    1.  **Core inventory dependence:** Entire-place accommodation is a major contributor to Airbnb's marketplace structure and review activity.

    2.  Private rooms represent a substantial secondary segment, while shared rooms and hotel rooms contribute comparatively less.

    3.  **Excessive dependence** on one accommodation category may limit Airbnb's ability to serve different customer budgets and preferences.

    4.  **Lack of utilization of other room types** and consistent wastage of resource on its maintence, as no enough revenue is returning from those room types

4.  **Recommendation**

    1.  Airbnb should continue strengthening its entire-place segment while improving the competitiveness of private and shared accommodation.

    2.  City-specific pricing, better listing presentation, attracting pricing offers & discount and targeted guest acquisition can help expand the appeal of alternative room categories.

---

<a id="city-wise-guests-per-listing-v-s-avg-price"></a>

### City-wise Guests per Listing v/s Avg. Price:-

> #### Business Questions:-
>
> - Which cities generate the highest recorded guest-review activity per listing?
>
> - Does a lower average listing price help cities attract higher guest activity?
>
> - Are expensive cities necessarily generating lower guest activity compared with more affordable markets?
>
> - Why do some cities perform differently despite having comparable or relatively affordable pricing?
>
> - What can Airbnb learn from high-engagement cities when developing pricing and marketplace strategies for weaker-performing locations?

![City-wise Total guests per listing v/s Avg. Price](assets/city_guests_per_listing_vs_price.png)

#### Key Findings:-

1)  **Rome Leads in Guest Activity per Listing because it offers Lowest Average Price:--**

    1.  Key Finding

**Rome records the highest guest activity per listing (52.49), significantly outperforming all other cities, because of its lowest displayed average price (\$ 90.75).** In contrast, Istanbul records the lowest guest activity per listing (16.63), while its average price stands at \$**455.03**.

2.  **Possible Reasons**

    1.  **Tourism-driven engagement:** Rome's historical attractions, cultural heritage and international tourism appeal may contribute to stronger accommodation activity.

    2.  **Price competitiveness:** Relatively lower accommodation prices may make Rome attractive to a broader range of travellers.

    3.  **Market-specific preferences:** Differences in travel purpose, accommodation preferences and length of stay may influence guest activity across cities.

3.  **Business Implications**

    1.  **Strong marketplace engagement:** Rome demonstrates the potential to offer premium facilities to guests at most affordable prices, which helps in attracting all segment or class of people.

    2.  **Setting Standards for other cities:** Cities with relatively lower prices and stronger guest engagement may offer useful benchmarks for understanding marketplace performance.

    3.  **Istanbul underperforms in term of attracting guests → 16.6. r**eview activity per listing only ( far lower than rome **→ 52.49),** despite offering descent **pricing → \$455.03**

4.  **Recommendation**

    1.  Airbnb should investigate the factors contributing to Rome's strong guest activity and identify practices that could be use in lower-engagement markets too.

    2.  In cities such as Istanbul, focus on understanding pricing suitable to location , property characteristics, guest preferences and host performance before implementing targeted improvements.

<!-- -->

2)  **Higher Average Prices Do Not Necessarily Correspond to Higher Guest Activity**

    1.  **Key Finding:**

**Airbnb does not show a consistent positive relationship between average listing price and guest activity per listing.** **Capetown** records the highest displayed average price (\$1,882.01) but still generates **22.04** guest-activity units per listing. Similarly, Cape Town has an average price of \$1,428.01 with 22.04 activity units, where Istanbul records lowest guest per listing→ **16.63,** despite having low avg. **Price →** **\$455.03**

2.  **Possible Reasons:**

    1.  **Different customer segments:** Cities may attract different traveller categories, each having distinct accommodation budgets and preferences.

    2.  **Value perception:** Pricing is not major factor that decides booking demands. Guests may prioritise location, property quality, amenities and overall experience rather than selecting accommodation based solely on price.

3.  **Key Takaways”**

    1.  **Pricing strategy:** Higher listing prices do not automatically translate into lowest guest engagement.

    2.  Airbnb hosts need to maintain a **balance between pricing, property quality** and guest expectations.

    3.  City-specific pricing strategies are more appropriate than applying a uniform pricing approach across geographical markets.

    4.  Evaluate location dynamics, property characterstics, guest preference, tourism rating, staff services and facilities etc. which acts as major factor in deciding avg. price and gaining customer interest.

---

<a id="city-wise-market-positioning-analysis"></a>

### City-wise Market Positioning Analysis :--

> #### Business Questions:-
>
> - How do Airbnb's ten major cities compare in terms of average listing price and overall guest rating?
>
> - Which cities successfully combine higher accommodation prices with stronger guest ratings?
>
> - Are there cities offering comparatively affordable accommodation while maintaining a strong guest experience?
>
> - Which markets have lower guest ratings despite their relatively affordable pricing?
>
> - How can Airbnb develop separate strategies for premium markets, value-opportunity markets and lower-performing markets?

![City-wise Market Positioning Analysis](assets/city_market_positioning.png)

![City price, rating and review count table](assets/city_price_rating_table.png)

#### Key Findings:-

3)  **City Markets Demonstrate high differences in pricing – rating relation**

There are considerable **differences in the relationship between average listing price and guest ratings across cities.** Rio de Janerio is prive example where we observe 3<sup>rd</sup> best overall rating → **95.57/100** with nominal avg pricing → \$**461.10** as compare to city like cape town with → **96.05 /100 rating** but also charge highest avg. price **\$1882.6.** Lets divide market into different segments:--

1.  **Premium Market:** **Cape Town (1,882.01), Bangkok (1,725.98) and Mexico City (1,014.79)** fall in the premium-price, higher-rating quadrant.

2.  **Value Opportunity**: **Rio de Janeiro, New York, Rome and Sydney** combine relatively lower displayed prices with ratings above the chart's rating benchmark.

3.  **Budgeted / Low Quality:** **Paris, Istanbul and Hong Kong** fall below the rating benchmark, despite their relatively lower displayed price positions.

4.  **Weak Segment:** No city currently falls into this quadrant.

<!-- -->

1.  **Possible Reasons**

    1.  **Differences in accommodation markets:** Property types, amenities, location advantages and local competition

    2.  **Different customer segments:** Cities may attract travellers with different budgets and expectations, influencing both accommodation choices and satisfaction levels.

2.  **Business Implications**

    1.  **Different competitive strengths:** **Cape Town and Mexico City** combine relatively high displayed prices with strong ratings, while Rome and New York demonstrate strong ratings at relatively low displayed price levels.

    2.  **Premium-market sustainability:** Higher-priced markets must maintain service quality to justify their positioning and preserve guest satisfaction.

    3.  **Helps in determining which type of customers dominates market demand** which further facilitate airbnb to **revise** their policies according to customer choice.

3.  **Recommendation:-**

> Airbnb should adopt differentiated city-level strategies.

- Premium-positioned markets should focus on maintaining service standards and ensuring that guest experience justifies listing prices.

- In lower-price, lower-rating markets, priority should be given to improving cleanliness, host responsiveness, property accuracy and value for money in order to improve overall rating.

- Cities demonstrating strong ratings at relatively lower displayed prices can serve as benchmarks for identifying effective hosting practices.

<!--add-->
<img src="assets/divider.svg" alt="" width="100%">
<!--/add-->

<a id="property-pricing"></a>

## Property & Pricing

---

<a id="price-category-total-guests"></a>

### Price category & total guests

> #### Business Questions:-
>
> - Which price categories attract the largest share of Airbnb's recorded guest-review activity?
>
> - How much of the total guest activity is generated by budget and low-price accommodation?
>
> - Do premium and luxury listings contribute proportionately to their share of guest activity?
>
> - Which price categories contribute the highest share of reported revenue despite having a smaller share of recorded guest activity?
>
> - How can Airbnb maintain affordable accommodation options while improving revenue contribution from premium and luxury segments?

![Price category and total guests](assets/price_category_total_guests.png)

#### Key Findings:-

4)  **Lower-Priced Listings Dominate Airbnb's Recorded Guest Activity**

    1.  Key Finding

> **Approximately 66.76% of recorded guest-review activity comes from listings priced below 200, with the Budget category (75–200) alone contributing 35.64% and the Low Price category (0–75) contributing another 31.12%.** This indicates that the largest share of recorded marketplace activity is associated with listings in the lower price bands.
>
> 

2.  **Reason:**

    1.  Only minority of guest traffics are comprises of upper middle or rich class. Otherwise major section of society prefers lower price accommodation

    2.  **Efficient Pricing Strategy Driving Customer Affordability-** Airbnb's effective pricing strategy may enable hosts to deliver quality accommodation at competitive rates, reducing customers' dependence on expensive stays without significantly compromising their hospitality experience

    3.  **Service standards and host response may failed to match pricing** charged by them, which leave customers in dilemma to choose this range bookings.

3.  **Business implications**

    1.  **Importance of affordable accommodation:** Lower-priced inventory represents a major component of Airbnb's recorded guest activity. Maintaining sufficient quality and availability in these categories is therefore important.

    2.  **Competitive pressure:** A large concentration of activity in lower price bands may increase competition among hosts, which further force them to compromise with service delivery quality, as result it would badly impact customer experience.

    3.  **Large scale marketplace coverage:** as Affordable accommodation would target all class of people come and try airbnb.

4.  **Recommendation**

Airbnb should maintain a strong supply of competitively priced accommodation but also encouraging hosts in these categories to improve property quality, cleanliness and guest experience. Pricing guidance should help hosts remain competitive without compromising service standards.

5)  **Premium and Luxury Listings Have a Smaller Share of Activity**

    1.  **Key Finding:-**

        1.  **Premium and Luxury categories collectively contribute approximately 19.01% of recorded review activity, representing more than 1.03 million review entries.** Although their combined contribution is considerably lower than that of the two lower-price categories, the volume indicates that higher-priced accommodation also has a meaningful presence in Airbnb's marketplace.

        2.  The distribution can be seen as:

            - Mid-range (200–500): 776,993 records — 14.23%.

            - Premium (500–1,000): 573,722 records — 10.51%.

            - Luxury (1,000+): 464,022 records — 8.50%.

        3.  The progressive reduction in review contribution across these higher price bands suggests that recorded guest activity becomes less concentrated as the price category increases.

6)  **Luxury & Premium Listings Dominate Revenue Contribution Despite Lower Guest Activity**

    1.  **Key Finding:-**

        1.  **While Budget and Low Price listings (below 200) collectively attract 66.76% of recorded review activity,however, they contribute only 14.67% of the reported revenue. In contrast, Premium and Luxury listings account for just 19.01% of review activity but contribute a remarkable 73.82% of total revenue contribution.**

        2.  The most suprising observation is the Luxury segment: it generates only **8.50% of review activity but contributes 54.66% of reported revenue**. This indicates a substantial difference in the revenue contribution associated with different price segments.

    2.  **Business Implications:-**

        1.  **Revenue concentration:** Airbnb's reported revenue contribution is heavily concentrated in the Luxury segment, suggesting that higher-priced accommodation plays a disproportionately important role in revenue generation.

        2.  **High activity does not mean high revenue:** Budget and Low Price categories attract a much larger share of recorded guest activity but contribute relatively little revenue.

        3.  **Overdependence on luxury listings revenue-** due to high difference between guest participation and revenue contribution, any fall in guest activity in such segment would significantly lead to fall of revenue.

        4.  **Different business roles:** Lower-priced listings may support marketplace accessibility and customer acquisition, whereas premium and luxury listings may contribute disproportionately to monetisation.

    3.  **Recommendation**

        1.  Airbnb should adopt a **balanced, revenue-oriented portfolio strategy** rather than focusing exclusively on listing volume or guest activity.

        2.  **Ensure consistency in maintaining premium and luxury service standards** by hiring quality concious and experienced hosts, providing premium cleanliness service, promote customer-friendly response and maintain 100% acceptance and response rate. Otherwise, it would decline guest demand and hence, revenue

        3.  Improve the revenue potential of budget and low-price listings through better pricing optimisation along with value-added amenities.

---

<a id="accommodation-avg-price"></a>

### Accommodation + Avg. price

> #### Business Questions:-
>
> - How does the average listing price change with the number of guests a property can accommodate?
>
> - Do larger-capacity properties consistently command higher average prices?
>
> - Which accommodation capacities generate the highest recorded guest-review activity?
>
> - Are properties designed for smaller groups attracting more guest activity than larger and more expensive properties?
>
> - How can hosts optimise pricing according to accommodation capacity, property facilities and guest preferences?

![Accomodation + Avg. price](assets/accommodation_avg_price.png)

#### Key Findings:-

1)  **Larger Accommodation Capacity Generally Commands Higher Listing Prices**

    1.  **Key Finding**

        1.  **The analysis shows positive relationship between accommodation capacity and average listing price.**

        2.  Listings accommodating two guests have an average price → \$**399.22**, increasing to → \$**646.59** for **five guests** and for **six guests** →**1,054.56**. The **eight-guest category** reaches → **2,246.83**, indicating a substantial price increase among higher-capacity properties.

        3.  However, **the relationship is not perfectly linear**: the average price falls from →**1,054.56 for six guests** to → **999.84 for seven guests** before rising sharply for eight guests.

    2.  **Possible Reason**

        1.  **Larger property requirements:** Properties accommodating more guests may require additional bedrooms, bathrooms, living space and amenities, increasing operating and maintenance costs.

        2.  **More accommodation booking require more maintenance cost** and staff engagement, so higher price is justified to ensure effective management

    3.  **Business implications**

        1.  **Higher-value inventory:** Larger-capacity properties may offer hosts opportunities to generate higher revenue per reservation, although actual revenue depends on occupancy, booking duration and realised price.

        2.  **Different pricing strategies:** Hosts should consider accommodation capacity, property facilities and local competition when setting prices.

        3.  **Targeting dynamic customers group and their choices:** as it aims to target large families who plans trip in group

    4.  **Recommendation**

> Airbnb should encourage capacity-based pricing optimisation, helping hosts position their properties according to accommodation capacity, amenities and local market conditions.

![Accommodates table](assets/accommodation_capacity_table.png)

2)  **Two-Guest Accommodation Dominates Review Activity, Highlighting the Importance of Small-Group Travel**

    1.  Key Finding

        1.  **Listings accommodating two guests generate approximately 2.21 million recorded reviews, making this the strongest category in the supporting table.**

        2.  This is followed by **four-guest accommodation** with approximately 1.21 million reviews.

        3.  **two guests accommodation + four-guest accommodation = 63.8%** of the review records → dominating majority of total review activity

        4.  The pattern suggests that smaller accommodation capacities, particularly properties designed for **couples** or **nuclear families**, account for a substantial proportion of Airbnb's recorded guest-review activity.

    2.  **What makes this interesting?**

        1.  The highest-priced properties are not necessarily the categories generating the greatest review activity.

        2.  This highlights a difference between **price positioning and marketplace engagement**. Higher-capacity accommodation commands higher displayed prices, but smaller-capacity properties contribute considerably more review activity.

---

<a id="guest-room-type-preferences-analysis"></a>

### Guest Room Type Preferences Analysis

> #### Business Questions:-
>
> - How does Superhost and Regular Host contribution vary across different room categories?
>
> - Do Superhosts generate a higher share of recorded guest activity than Regular Hosts within each room category?
>
> - In which accommodation categories is the contribution of Superhosts comparatively stronger?
>
> - Why does Superhost representation remain relatively lower in Hotel and Shared Room categories?
>
> - Should Airbnb introduce separate host-development strategies for different accommodation categories instead of applying the same performance guidelines to all hosts?

![Accomodation + Avg. price (as placed in the room type section)](assets/room_type_section_accommodation_chart.png)

#### Key Findings:-

1)  **Superhosts Generate Disproportionately Higher Review Activity Across All Room Categories**

    1.  Key Finding

**Superhosts contribute a much higher proportion of recorded reviews relative to their share of listing inventory across all four accommodation categories.** The difference is particularly noticeable in Entire Place and Private Room listings.

***Note:-** Shares are calculated for each room category, excluding Unknown records*

2.  **What makes this finding interesting?**

    1.  Consider Entire Place accommodation:

        - Superhosts manage only 35,616 listings, compared with 146,270 Regular Host listings.

        - Despite representing just 19.58% of the known listing inventory, Superhosts generate approximately 44.77% of recorded reviews.

    2.  The same pattern appears in Private Rooms, where Superhosts represent approximately 15.06% of listings but contribute 43.27% of reviews.

    3.  This means Superhost listings have substantially higher review activity per listing than Regular Host listings across every room category.

3.  **Possible explanation**

    1.  Superhosts may benefit from stronger guest satisfaction, more consistent hosting practices, better communication and greater guest confidence. These factors could contribute to stronger guest engagement and a higher likelihood of reviews.

4.  **Business implications**

    1.  **Host productivity:** Superhosts appear to generate substantially more review activity from their existing listings.

    2.  **Quality over quantity:** A larger listing portfolio does not necessarily translate into proportionately higher guest engagement.

    3.  **Host development opportunity:** Improving the performance of Regular Hosts could potentially strengthen marketplace engagement without relying entirely on additional listing acquisition.

5.  **Recommendation**

    1.  Airbnb should investigate the operational practices of high-performing Superhosts within each room category and use those findings to develop targeted improvement programmes for Regular Hosts. Particular attention should be given to communication, cleanliness, property presentation and guest experience.

<!-- -->

2)  **Superhost Representation Is Stronger in Entire Places and Private Rooms Than in Hotel and Shared Rooms**

    1.  Key Finding

        1.  **Superhosts contribute approximately 44% of recorded reviews in Entire Place and Private Room categories, but their contribution falls to 27.50% in Hotel Rooms and 29.89% in Shared Rooms.**

        2.  On the other hand, Regular Hosts account for **more than 70%** of review activity in both Hotel and Shared Room categories.

        3.  This reveals a meaningful difference in the distribution of hosting performance across accommodation types.

    2.  **Reason that explain this pattern?**

        1.  The difference may be associated with the structure of each accommodation segment:

            - Entire places & private room managing hosts may have more experience and have better skills in managing all resources, excellent response rate, proper cleanliness support, high acceptance rate etc. enable majority of hosts eligible for superhost status

    3.  **Business implications**

        1.  The difference suggests that Superhost representation is not uniform across accommodation categories. Airbnb may need different host-development strategies depending on the type of property being managed.

    4.  **Recommendation**

        1.  Airbnb should develop room-type-specific host improvement initiatives rather than applying identical performance guidelines across all accommodation categories.

        2.  In particular, investigate why Superhost review contribution is considerably lower in Hotel and Shared Room categories and identify whether improvements in cleanliness, communication, check-in experience or listing management could help close the gap.

---

<a id="historical-listing-trends-market-lifecycle-analysis-2010-2020"></a>

### Historical Listing Trends & Market Lifecycle Analysis (2010–2020)

> #### Business Questions:-
>
> - How Airbnb business evolved across different stages of Airbnb's historical journey?
>
> - Which accommodation categories contributed most to the initial expansion and accelerated growth of the marketplace?
>
> - What changes became visible when Airbnb moved from its peak growth period towards market contraction?
>
> - How did different room categories respond during the downfall and recovery period?
>
> - What lessons can Airbnb learn from its historical growth, contraction and recovery phases to build a more resilient marketplace?

![Historical Listing Trends and Market Lifecycle](assets/historical_listing_lifecycle.png)

#### Key Observations:-

1.  **Entire-place** accommodation consistently dominates recorded marketplace activity.

2.  The **strongest expansion** occurred between **2010 and 2015**.

3.  A substantial **contraction began in 2016**, followed by a gradual but **uneven recovery during 2018–2019**.

4.  The 2020 decline affected all four accommodation categories, but not equally.

5.  <strong>Growth was not uniform</strong> across accommodation categories<strong>.</strong>

6.  Hotel rooms demonstrated the **strongest recovery** but also the **greatest pandemic vulnerability**.

7.  The **2019 recovery** did not restore the previous growth peak.

#### Major Findings:-

1)  **Stage 1 — Foundation Stage (2010–2011)**

    1.  **Key finding**

        1.  Airbnb's recorded listing growth was still at an early stage, increasing from 2,150 records in 2010 to 6,966 in 2011, representing growth of approximately **224%.**

        2.  Entire-place registers highest growth rate and also occupies top position among all room type even since the initial phase of business, contributing 5,038 records in 2011, followed by **private rooms at 1,794**. While, Hotel and shared rooms had comparatively limited representation.

    2.  **Possible reasons**

        1.  **Early platform adoption:** Airbnb was still developing awareness and acceptance among travellers and property owners.

        2.  **Demand concentrated on specific customer segments** who travels with family (weather they are couple or joint family) and there priorities are more privacy and uninterrupted environment

        3.  **Limited category diversification:** Hotel and shared accommodation had relatively small contributions at this stage.

        4.  **Imbalance in participation of hosts in terms of accomodation facilities they provided**- i.e most of the listed host are either individual property owner or person who want to earn from extra room within their own home

    3.  **Business implications**

        1.  Entire-place and private-room accommodation established the foundation of Airbnb's marketplace.

        2.  Airbnb is catching customer demand even from their intital phase

2)  **Key takeaway**

Airbnb's early marketplace development was primarily supported by residential accommodation categories. Maintaining a diversified host ecosystem while strengthening the core entire-place and private-room segments would be important for sustainable expansion.

3)  **Stage 2 — Accelerated Growth Phase (2012–2015)**

    1.  **Key finding**

        1.  **This was the strongest sustained expansion period in the available data.** Total recorded activity increased from 16,066 in 2012 to 44,886 in 2015, representing growth of approximately **179%.**

        2.  The most notable developments were:

            - Entire-place activity increased from 11,890 to 30,193.

            - Private-room activity increased from 3,843 to 13,369.

            - Hotel-room activity increased from 187 to 635.

            - Shared-room activity increased from 146 to 689.

        3.  An important observation is that growth was not limited to Airbnb's dominant accommodation categories. Hotel and shared rooms also expanded during this period, indicating increasing diversification of the marketplace.

    2.  **Possible reasons**

        1.  **Growing platform adoption:** Increasing familiarity with alternative accommodation platforms may have attracted more travellers.

        2.  **Dynamic customer types presence in marketplace:** A wider range of room and property types may have helped Airbnb serve different traveller requirements.

        3.  **Increasing host participation:** More property owners and accommodation providers may have joined the platform as its marketplace expanded. **E.g--** Increse in Host ↑ = 4354 → 26271 **(500% ↑)**

    3.  **Business implications**

        1.  **Strong marketplace momentum:** The expansion across multiple accommodation categories indicates that growth was not dependent on a single property segment.

        2.  **Increasing competitive position:** A broader accommodation portfolio could help Airbnb serve families, couples, individual travellers and budget-conscious customers.

        3.  **Risk of mismanagement:** Rapid expansion would increase the importance of maintaining consistent service quality and host standards.

        4.  **Chances of over-pressure** on host in managing sudden rise in bookings

    4.  **Recommendation / Key takeaway**

        1.  Airbnb should use this period as a benchmark for understanding successful marketplace expansion.

        2.  Key lesson learned from that growth should also combine inventory expansion with accommodation diversification and consistent guest experience.

4)  **Stage 3 — Maturity and Peak Activity (2015–2016)**

    1.  **Key finding**

        1.  **Airbnb reached its highest recorded annual activity in 2015, with 44,886 records, before experiencing its first overall decline in 2016 to 42,402 (approximately −5.5%).**

        2.  However, the slowdown was not uniform across accommodation categories.

| **Accommodation type** | **2015** | **2016** | **Change** |
|------------------------|----------|----------|------------|
| Entire place           | 30,193   | 27,133   | −10.1%     |
| Private room           | 13,369   | 13,659   | +2.2%      |
| Hotel room             | 635      | 855      | +34.6%     |
| Shared room            | 689      | 755      | +9.6%      |

3.  The particularly interesting observation is that **entire-place accommodation began declining while private, hotel and shared rooms continued to expand.**

4.  This suggests a change in the composition of marketplace activity rather than a simultaneous decline across all accommodation categories.

<!-- -->

2.  **Possible reasons**

    1.  **Changing accommodation preferences:** Travellers may have increasingly explored different accommodation formats rather than relying exclusively on entire properties.

    2.  **Market expansion:** Hotel and shared-room participation may have increased as Airbnb diversified its accommodation offerings.

    3.  **Category-specific competition:** Different accommodation types may have experienced different competitive and pricing conditions.

3.  **Business implications**

    1.  **Changing portfolio composition:** The declining contribution of entire places alongside the growth of other categories suggests that Airbnb's accommodation mix was evolving.

    2.  **Filling gaps by Minor contributing room types:** Hotel and shared rooms were demonstrating growth potential, even while the largest category was slowing.

    3.  **Early warning signal:** The decline in overall activity in 2016 may have indicated that the previous expansion momentum was beginning to moderate.

    4.  **Over-depency on Entire place booking:** even the slight fall in just entire room type booking cause huge decline in total bookings

<!-- -->

5)  **Stage 4 — Market Downturn Begins (2017)**

    1.  **Key finding**

        1.  **2017 marked a significant reversal in Airbnb's historical growth, with total recorded activity falling from 42,402 to 26,553, a decline of approximately 37.4%.**

        2.  The decline affected every accommodation category:

| **Accommodation type** | **2016** | **2017** | **Decline** |
|------------------------|----------|----------|-------------|
| Entire place           | 27,133   | 15,856   | −41.6%      |
| Private room           | 13,659   | 9,536    | −30.2%      |
| Hotel room             | 855      | 594      | −30.5%      |
| Shared room            | 755      | 567      | −24.9%      |

3.  **Entire-place accommodation experienced the largest absolute decline, losing 11,277 recorded activity units in a single year.** It was also the largest contributor to the overall contraction.

<!-- -->

2.  **Possible reasons**

    1.  Customer traffic may decline in market place

    2.  Increase competitiveness in market- Airbnb competitor may provide better alternative in more cheaper rate to customers, leading to decline in Airbnb business

    3.  **Fall in quality service delivery** as overall rating declines after 2015(peak growth year). E.g:-

| **Year** | **Rating**   |
|----------|--------------|
| 2016     | 93.7% **↓**  |
| 2017     | 93.3% **↓**  |
| 2018     | 92.6 % **↓** |
| 2019     | 91.7% **↓**  |

- This shows customers are not happy with overall hospitaility provided by hosts as compare to its competitor

4.  Decline in Hosts response rate also shows how communication gap between guests and hosts provoke customers to downgrade rating not to visit again. **E.g.—**

| **Year** | **Rating**   |
|----------|--------------|
| 2016     | 87.2% **↓**  |
| 2017     | 86.5% **↓**  |
| 2018     | 85.9 % **↓** |
| 2019     | 80.7% **↓**  |

3.  **Business implications**

    1.  **Broad-based slowdown:** Since all four categories declined, the contraction was not confined to a particular accommodation segment.

    2.  **Entire place faces highest decline:** **→** -41%. Because its is major contributor In total guest activity, its declining severely impace business performance

    3.  **Host Stability concerns:** Reduced guest-review activity could increase host turnover as they would not find Airbnb profitable and consistent for doing business with them, as a result, they would look for better alternative. E.g Host participation decline from 2016 → **28940** to 2018→ 18309 **↓**

4.  **Recommendation / Key takeaway**

    1.  **prioritize customer retention and demand recovery** by introducing personalized promotional offers, loyalty incentives, and targeted marketing campaigns

    2.  **Improve Hospitality Standards and Guest Satisfaction: it can be done** through regular host performance evaluations, guest-feedback monitoring, and service-quality improvement initiatives to rebuild customer satisfaction and trust.

    3.  **Strengthen Host Responsiveness and Communication Efficiency** by creating automated response sytem to enable 24x7 connectivity with customers. Also, properly apply host management guidebook to ensure all host take Airbnb instructions seriously

    4.  Restore Competitiveness Through Value-Based Pricing- without compromising with service quality. It can be done through efficient management of all resources and prevent cost leakage

<!-- -->

6)  **Stage 5 — Partial Recovery and Category-Level Divergence (2018–2019)**

    1.  **Key finding**

        1.  **After the substantial 2017 contraction, Airbnb's recorded activity stabilised in 2018 and recovered further in 2019.** Total activity increased from 26,553 in 2017 to 27,020 in 2018, followed by a stronger increase to 31,447 in 2019.

        2.  However, the recovery was not equally distributed across accommodation categories.

| **Accommodation type** | **2017**   | **2018**   | **2019**   | **2019 growth vs. 2017** |
|------------------------|------------|------------|------------|--------------------------|
| Entire place           | 15,856     | 15,327     | 17,950     | +13.2%                   |
| Private room           | 9,536      | 9,737      | 11,020     | +15.6%                   |
| Hotel room             | 594        | 1,222      | 1,590      | **+167.7%**              |
| Shared room            | 567        | 734        | 887        | **+56.4%**               |
| **Total**              | **26,553** | **27,020** | **31,447** | **+18.4%**               |

3.  Three observations stand out:

    - **Hotel-room activity experienced the strongest relative recovery**, increasing from 594 to 1,590 between 2017 and 2019.

    - **Private rooms also recovered consistently**, increasing in both 2018 and 2019.

4.  **Entire-place accommodation recovered more slowly:** in fact,its activity actually declined slightly in 2018 before improving in 2019.

5.  Despite the recovery, total activity in 2019 remained approximately 30% below the 2015 peak.

<!-- -->

2.  **Possible reasons**

    1.  **Different recovery patterns:** Accommodation categories may have attracted different customer segments and responded differently to changing market conditions.

    2.  Increase demand for hotel may automatically increases hotels booking

    3.  **Improved marketplace engagement:** The increase across categories in 2019 suggests that the earlier contraction was not permanent.

    4.  <strong>Essential counter-</strong>contractionary measures may be take by Airbnb which may help in pushing momentum of business

<!-- -->

7)  **Stage 6 — Sharp Market Contraction (2020)**

    1.  **Key finding**

        1.  **2020 witnessed another major reversal, with total recorded activity declining from 31,447 in 2019 to 17,220, representing a fall of approximately 45.2%.** Unlike the earlier downturn, this decline coincided with the global COVID-19 pandemic, which severely disrupted international travel and the hospitality industry.

        2.  The impact was particularly severe for hotel-room accommodation.

| **Accommodation type** | **2019**   | **2020**   | **Decline** |
|------------------------|------------|------------|-------------|
| Entire place           | 17,950     | 10,210     | −43.1%      |
| Private room           | 11,020     | 6,537      | −40.7%      |
| Hotel room             | 1,590      | 120        | −92.5%      |
| Shared room            | 887        | 353        | −60.2%      |
| **Total**              | **31,447** | **17,220** | **−45.2%**  |

3.  Severe Hotel Booking contraction: Sudden rise in demand in <strong>hotel room</strong> during recovery stage was followed by most severe relative contraction<strong>.</strong>

    - Hotel-room activity declined by approximately 92.5%, falling from 1,590 to just 120. This is substantially greater than the decline experienced by entire-place and private-room accommodation.

4.  **Entire places and private rooms demonstrated comparatively greater resilience-** Although both categories experienced significant declines, their reductions were approximately 43.1% and 40.7%, respectively. Their activity remained substantially higher than that of hotel and shared rooms.

5.  **The pandemic reversed the recovery achieved during 2018–2019.**

<!-- -->

2.  **Possible reasons**

    1.  **COVID-19 travel restrictions:** Lockdowns, international travel restrictions and reduced mobility significantly affected accommodation demand.

    2.  **Collapse in hospitality activity:** Hotel-style accommodation and shared facilities may have faced additional challenges due to reduced travel and concerns about shared environments.

    3.  **Economic uncertainty:** Reduced household spending and business travel may have further weakened accommodation activity.

3.  **Business implications**

    1.  **Severe marketplace disruption:** The decline affected every accommodation category, demonstrating the vulnerability of the marketplace to external shocks.

    2.  **Host vulnerability:** severe decline in booking heavily impacted hosts pocket which threaten them to continue business further.

    3.  **Increase unemployment** of staff working under each hosts

    4.  **Portfolio resilience:** **Entire-place and private-room** accommodation retained a comparatively larger share of activity during the downturn.

<!--add-->
<img src="assets/divider.svg" alt="" width="100%">
<!--/add-->

<a id="guest-rating-experience"></a>

## Guest Rating & Experience

---

<a id="guest-rating-distribution-satisfaction-analysis"></a>

### Guest Rating Distribution & Satisfaction Analysis:-

> #### Business Questions:-
>
> - How guest ratings are distributed across the six major experience dimensions?
>
> - Which dimensions demonstrate stronger guest satisfaction, and which require greater attention?
>
> - Why does listing accuracy shows different result then other dimensions?
>
> - What improvements can help hosts move moderate guest ratings towards the higher satisfaction category?

![Guest rating distribution](assets/guest_rating_distribution.png)

#### Key Findings:-

1)  **Guest Satisfaction Is Unevenly Distributed Across Experience Dimensions**

    1.  Key Finding

| **Rating dimension** | **Below 5** | **5–7** | **8–10** |
|----------------------|-------------|---------|----------|
| Accuracy             | 33.40%      | 1.43%   | 65.17%   |
| Check-in             | 0.35%       | 50.18%  | 49.47%   |
| Cleanliness          | 0.60%       | 50.73%  | 48.67%   |
| Host communication   | 0.38%       | 50.19%  | 49.43%   |
| Location             | 0.24%       | 50.25%  | 49.51%   |
| Value for money      | 0.47%       | 50.50%  | 49.03%   |

1.  **The visual reveals considerable variation in rating distribution across the six guest-experience dimensions.** While check-in, cleanliness, host communication, location and value for money show relatively similar distributions, the accuracy dimension displays a distinctly different pattern.

<!-- -->

2.  **What makes this observation interesting?**

    1.  **Accuracy displays an unusual rating distribution.**

        - Approximately 33.40% of accuracy ratings fall below 5, while 65.17% fall within the 8–10 category. This is substantially different from the other five dimensions.

        - Poor listing accuracy rating could represent an important guest-experience concern.

        - **Inaccurate descriptions, misleading photographs, incorrect amenity information** or differences between advertised and actual property conditions could contribute to poor guest experiences.

    2.  **The remaining five dimensions show a strikingly similar distribution.**

        - Approximately half of the ratings fall within the 5–7 category and another half within the 8–10 category. This pattern is remarkably consistent across check-in, cleanliness, communication, location and value for money.

        - In particular, cleanliness and value for money deserve attention because they represent direct aspects of the accommodation experience that hosts can potentially improve.

        - **The moderate-rating segment represents a potential improvement opportunity.**

        - The 5–7 category accounts for approximately half of the displayed rating distribution across five dimensions.

        - Rather than focusing exclusively on the relatively small proportion of ratings below 5, Airbnb could investigate how to move moderately rated experiences towards the 8–10 category.For example:

          - Improving cleaning consistency and property maintenance.

          - Providing smooth and easy check-in process and arrival assistance.

          - Improving communication during the guest journey.

          - Ensuring that **listing photographs, amenities and descriptions** accurately reflect the property.

          - Aligning accommodation prices with the facilities and experience delivered.

3.  **Business Implications**

    1.  **Guest-experience consistency:** Similar rating distributions across five dimensions suggest that improvement opportunities may exist across several stages of the guest journey, rather than being restricted to one operational area.

    2.  **Listing credibility:** Accuracy deserves particular attention because discrepancies between advertised and actual accommodation can undermine guest confidence.

    3.  **Opportunity for service differentiation:** Improving moderately rated experiences could help Airbnb strengthen guest satisfaction without necessarily requiring major changes to its accommodation inventory.

    4.  **Host performance development:** The findings create an opportunity to provide hosts with dimension-specific feedback instead of relying exclusively on an overall rating.

4.  **Recommendation / Strategic Takeaway**

    1.  **Dedicated strategy and team** should be allocated for each dimension(cleanliness, listing accuracy, value-for-money, communication channel, location etc.) of Airbnb so that each groups would commited to give best result (by increasing guest rating of each dimaensions)

    2.  Priority should be given to **investigating listing accuracy, improving cleanliness standards** and strengthening pricing framework.

    3.  Hosts should receive performance feedback that identifies their weakest rating dimensions, supported by practical recommendations for improvement.

    4.  Airbnb should also target the large moderate-rating segment and help these hosts improve their service standards.

---

<a id="room-type-guest-demand-v-s-rating"></a>

### Room Type - Guest demand v/s Rating

> #### Business Questions:-
>
> - Which room category contributes the highest share of recorded guest reviews while maintaining a strong overall rating?
>
> - Is there a meaningful difference in average guest ratings between Entire Place and Private Room accommodation?
>
> - Do Hotel Room and Shared Room categories demonstrate comparatively lower guest satisfaction?
>
> - Does a higher share of review activity necessarily indicate better guest satisfaction across room categories?
>
> - What improvements can help lower-rated accommodation categories deliver a guest experience closer to the leading room categories?

![Room Type - Guest demand v/s Rating](assets/room_type_demand_vs_rating.png)

![Room type review share and rating table](assets/room_type_rating_table.png)

#### Key Findings:-

1)  **Entire-Place Accommodation Leads in Both Review Contribution and Guest Ratings**

    1.  Key Finding

        1.  **Entire-place accommodation demonstrates the strongest combination of guest engagement and satisfaction, contributing 73.34% of total recorded reviews while maintaining an average rating of 94.69/100.**

        2.  Private rooms follow closely, generating average rating of **94.51**.

        3.  Together, these two categories account for approximately **97.15% of review activity**, with both maintaining ratings above 94.

        4.  However, an interesting difference emerges in the smaller accommodation categories. Hotel rooms record the lowest average rating (92.30), followed by shared rooms (92.73), despite contributing only 2.10% and 0.76% of reviews respectively.

    2.  **Possible Reasons**

        1.  **Different guest expectations:** Hotel and shared-room customers may evaluate accommodation against different expectations concerning service, privacy, facilities and value for money.

        2.  **Operational differences:** Hotel-style and shared accommodation may involve different management arrangements and service standards, potentially contributing to variations in guest experience.

        3.  These are possible explanations; the visual identifies the differences but does not establish their underlying causes.

    3.  **Business Implications**

        1.  **Core segment strength:** Entire-place accommodation is Airbnb's strongest category in terms of both review contribution and average guest rating. Maintaining its service quality is important for protecting the platform's overall guest experience.

        2.  **Limited satisfaction gap between leading categories:** The rating difference between Entire Place and Private Room is only 0.18 points. This indicates that private rooms also deliver a comparably strong guest experience despite their lower review contribution.

        3.  **Quality improvement requirement** Although shared room and these categories represent a small share of review activity, their lower ratings may indicate specific service-quality challenges worth investigating.

        4.  **Engagement and satisfaction are different measures:** A category generating more reviews does not automatically provide a better guest experience. Review contribution reflects the distribution of recorded activity, whereas average rating reflects reported satisfaction among rated listings.

    4.  **Recommendation / Strategic Takeaway**

        1.  Airbnb should protect the performance of its two dominant accommodation categories while introducing targeted quality-improvement initiatives for Hotel and Shared Room listings.

            - **Hotel and Shared Room:** Examine cleanliness, check-in experience, communication and value-for-money ratings to identify the specific factors behind their comparatively lower scores.

        2.  The strategic priority should not simply be to increase the review contribution of smaller room categories, but to improve their guest experience so that marketplace diversification does not come at the cost of satisfaction.

<!--add-->
<img src="assets/divider.svg" alt="" width="100%">
<!--/add-->

<a id="key-takeaways"></a>

## Key Takeaways:-

1)  Higher listing does not mean better performance as we can observe in executive overview→ “City-wise Listing Distribution”**.** Other factors like host status, room type, city also has great influence on business performance

2)  **Airbnb's marketplace is heavily dependent on a few major cities and accommodation categories**- Paris, New York and Sydney represent a significant share of total listing inventory, while Entire Place accommodation alone contributes around 65% of listings and 73.34% of recorded reviews. This creates a strong business foundation, but also increases dependency on a limited number of markets and room categories.

3)  **Quality of hosts matters** as much as the availability of listings as Superhosts consistently outperform Regular Hosts in **guest ratings, response rates and acceptance rates**.

4)  **Improving Regular Host performance represents one of Airbnb's biggest opportunities**- Regular Hosts contribute a larger share of recorded review activity but perform comparatively weaker across important service indicators. Even a moderate improvement in their performance could positively influence the overall guest experience across the marketplace.

5)  Host verification and profile transparency need to improve together as large proportion of hosts have completed identity verification, but the distribution matrix also reveals a considerable group of **verified hosts without visible profiles.** Verification and complete profile information should work together to strengthen guest confidence.

6)  **Faster host communication can improve the overall booking experience**- Hosts responding within an hour demonstrate considerably stronger response rates than delayed responders. However, the large volume of missing response-time information makes it difficult to evaluate the complete host ecosystem accurately. Better communication practices and more complete performance data are both required.

7)  Guest activity and host expansion do not always move at the same pace- Historical trends shows cumulative guest-review contribution increased faster than cumulative host participation. This suggests stronger marketplace utilisation, although sustained growth in guest activity without adequate host capacity could create operational pressure.

8)  Affordable accommodation attracts a larger share of recorded guest activity. However, in terms of revenue earning , premium and luxury segments dominates majority of revenue collection.

9)  Lower-priced accommodation plays an important role in attracting a wider customer base.

10) Higher accommodation capacity does not automatically mean higher guest activity.

11) **Historical performance highlights the importance of marketplace resilience-** Airbnb market shows continuous growth from 2009 to 2015, followed by slight decline. However slight recovery can be seen during 2018 and 2019, before steep fall

12) Guest satisfaction is strong overall, but several improvement opportunities remain.

13) Business growth should focus on quality, utilisation and sustainable revenue — not simply increasing listing numbers.

<!--add-->
<img src="assets/divider.svg" alt="" width="100%">
<!--/add-->

<a id="recommendation"></a>

## Recommendation

The overall analysis provides a detailed understanding of Airbnb's marketplace performance across different business dimensions, including host behaviour, guest activity, geographical markets, accommodation categories, pricing and customer satisfaction.

One important observation throughout this project is that **higher listing numbers alone do not guarantee better business performance**. The actual strength of a marketplace depends on how effectively its available accommodation is utilised, how professionally hosts manage their properties, how competitively listings are priced and how consistently guests receive a satisfactory experience.

Ultimately, the findings and recommendations presented in this report aim to help identify areas of strength, address existing challenges and highlight opportunities for sustainable business growth. The objective is to move beyond simply understanding what happened and develop a clearer picture of **where Airbnb stands today, what needs improvement and where future business opportunities may exist.**
