#British Airways Passenger CSAT Analytics Dashboard
1. Project Overview
In the highly competitive global aviation market, maintaining an exceptional passenger experience is core to brand reputation and customer retention. This business intelligence project evaluates historical passenger feedback data for British Airways to understand Customer Satisfaction (CSAT) trends on a global scale.

Customer survey data frequently suffers from unorganized text entries, multi-layered service metrics, and fragmented records. Without an interactive analytical interface, airline executives cannot easily identify how specific seat configurations, demographics, or flight dates impact satisfaction, leaving critical operational vulnerabilities unaddressed.

The objective of this dashboard is to establish a centralized analytics platform. It empowers stakeholders to drill down into localized data, evaluate customer feedback timelines, and isolate key performance indicators across a diverse international fleet to make structured, data-backed service decisions.

2. Problem Statement & Business Context
Raw airline feedback often consists of scattered survey data, inconsistent categories, and unorganized text reviews. Without an analytical layer, management cannot easily see which aircraft, demographic groups, or services are causing drop-offs in customer experience. This project bridges that gap by transforming unstructured survey parameters into interactive visual intelligence.

3. Data Engineering & ETL (Data Cleaning) Phase
Data integrity is foundational to reliable reporting. The underlying dataset covers an expansive timeline of global operations, tracking specific aircraft models, traveler categories, flight dates, and localized service satisfaction metrics.

3.1 Data Integrity Challenges
A critical observation during the data exploration phase was text string blending inside the column tracking the aircraft fleet. In multiple instances, rows contained combined or poorly delimited aircraft entries—such as "A319 / Boeing 777", "Boeing 787-9 / A3...", and "A319 / A320". This occurs when multiple legs of a single journey are logged together, or when data collection systems fail to separate fields cleanly.

3.2 ETL Transformation Process
Left uncorrected, these compound entries create duplicate and fragmented categories in charts, splitting the data instead of aggregating it cleanly. Backend data cleaning workflows were executed to parse these text strings, isolate individual fleet types, and ensure that every unique aircraft receives accurate, unfragmented performance metrics. Additionally, date data fields were configured to enable continuous chronological tracking.

4. Data Modeling & Business Logic
To deliver instant, high-level clarity to decision-makers, core business logic parameters were established in the data model. These metrics compile large volumes of survey responses into absolute performance benchmarks.

Overall Passenger Sentiment: The primary index of long-term operational success is calculated using a continuous statistical average of overall passenger ratings. This serves as the top-level standard for the brand’s customer service health.

Granular Service Pillars: Recognizing that macro averages can obscure specific service issues, specialized metrics were isolated for key touchpoints, such as calculating the continuous average score for food and beverage satisfaction.

Volumetric Baseline Controls: To ensure all averages remain statistically sound when users apply filters, counting logic was integrated to monitor the absolute number of survey responses logged for specific service dimensions, such as cabin staff service. This allows analysts to verify the exact sample size supporting any specific visual visualization.

5. Dashboard Architecture & Visual Design
The visual layout of the application utilizes a highly organized design with clean white visual cards framed by bright green borders and deep blue chart elements. The layout is structurally split into three tactical columns to facilitate drill-down analysis:

5.1 Left Interactive Control Sidebar
This serves as the filtering cockpit for the end-user. It houses four distinct analytical slicers arranged vertically. At the top is the aircraft selection checklist showing entries like 777, A319, and the compound strings requiring cleaning. Below this sits a date-flown timeline slider configured from March 8, 2018, through October 1, 2023. It is paired with an expansive continent selector (listing Africa, Antarctica, Asia, Europe, and North America) and a bottom rating boundary slider currently clamped to show feedback scoring between four and ten.

5.2 Center Analytical Canvas
This main body tracks multi-dimensional trends using five core data views:

Top-Left Bar Chart: Maps the count of value for money by traveler type, showing consistent feedback distributions across Business, Couple Leisure, Family Leisure, and Solo Leisure demographics.

Top-Center Line Chart: A highly volatile line chart tracking the average rating by date, showing sharp fluctuations across 2020 and 2022.

Top-Right Donut Chart: Displays cabin staff service volumes segmented into percentages like 24%, 20%, and 16%.

Bottom-Left Horizontal Bar Chart: Ranks the average rating across different aircraft types (such as the A322, Airbus A320, and A320-200).

Bottom-Right Global Map: Displays a global map showing high passenger review density clustered across North America, Europe, Africa, Asia, and Australia.

5.3 Right Executive KPI Strip
This column provides senior management with an immediate performance snapshot based on active filters:

Average Food & Beverages: 2.96 out of 10

Average of Rating: 7.33 out of 10

Count of Cabin Staff Service: 6 reviews

6. Data-Driven Strategic Recommendations
Catering Enhancements and Audit: While the overall satisfaction rating stands at a strong 7.33, the localized food and beverage average drops drastically to 2.96. This substantial deficit indicates that while flight comfort and scheduling may be meeting expectations, onboard catering is significantly underperforming. Immediate audits of third-party kitchen vendors and food supply chains should be prioritized.

Fleet-Specific Quality Standardization: The horizontal bar chart shows that average ratings fluctuate depending on the specific aircraft model being flown. Fleet operations should cross-reference lower-scoring aircraft types to determine if specific cabin layouts, seating pitches, or interior conditions are driving down customer sentiment, allowing for smart, targeted maintenance budgeting.

7. Conclusion
The British Airways Passenger CSAT Dashboard successfully converts large volumes of unorganized consumer feedback into structural business intelligence. By resolving text blending issues in the data pipeline and mapping an intuitive layout, the project gives management the precise tools required to identify service friction points. This solution replaces guesswork with direct data monitoring, providing British Airways leadership with a global view of passenger experience trends to protect brand loyalty worldwide.
