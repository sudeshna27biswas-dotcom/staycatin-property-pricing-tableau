# StayCatin.com — Property Pricing, Earnings & Coastal Performance Analysis (Tableau)

**Live Interactive Dashboard & Story:** [View on Tableau Public](https://public.tableau.com/app/profile/sudeshna.biswas/viz/Dashboard_SudeshnaBiswas/StayCatin_comBusinessInsightsforManagement)


---

## Business Objectives
StayCatin.com is an online short-term property rental platform (similar to Airbnb) operating across San Diego, California. Acting as a Business Analyst, the objective of this project is to build an interactive executive dashboard and storyboard in Tableau to help management make data-driven pricing and market expansion decisions by answering four key business questions:
1. **Top 10 Earners:** Which individual listings generate the highest total revenue on the platform?
2. **Price vs. Earnings:** How strongly does nightly listing price correlate with total property earnings?
3. **Coastal vs. Inland Performance:** Which neighborhoods and shoreline locations generate the highest revenue?
4. **Price vs. Reviews (Booking Demand):** How does pricing influence guest review volume and booking frequency?

---

## Dataset Overview
The analysis is built on a multi-sheet relational dataset (`StayCatin.com Case Study.xlsx`) covering San Diego property listings, guest reviews, and daily pricing availability:
* **`LISTING` Sheet:** Property attributes including `LISTING_ID`, `PROPERTY_NAME`, `NEIGHBOURHOOD`, `LATITUDE`, `LONGITUDE`, `ROOM_TYPE`, `PROPERTY_TYPE`, `PRICE` (per booking in USD), `NUMBER_OF_REVIEWS` (proxy for total bookings), and multi-dimensional guest review scores (`RATING`, `CLEANLINESS`, `LOCATION`, `VALUE`).
* **`REVIEWS` Sheet:** Historical review logs (`ID`, `LISTING_ID`, `REVIEW_DATE`, `REVIEWER_ID`, `COMMENTS`).
* **`PRICE_AVAILABILITY` Sheet:** Daily calendar availability and price fluctuations (`LISTING_ID`, `DATE`, `AVAILABLE`, `DAILY_PRICE`).

*(Note: Because the raw Excel file exceeds GitHub's 25 MB web upload limit, the aggregated data and full interactive model are hosted directly on Tableau Public and packaged inside the `.twbx` workbook.)*

---

## Key Analytical Findings & Insights
* **Top-Performing Listing:** *PB Beachhouse Walk 2 Sand! Sleeps 10+ Nice!* leads all properties with **$113,772.00** in total earnings — outperforming the second-highest listing (*Studio Getaway ♥ Beach Patio Fire Bars Restaurants* at **$81,750.00**) by **39.2%**.
* **Volume Beats High Nightly Rates (`R² = 0.006`):** Linear regression between nightly price and total earnings yields an **R² of 0.006**, proving that high nightly rates alone do not guarantee high revenue; consistent booking volume is the primary driver of top earnings.
* **Coastal Neighborhood Dominance:** Shoreline neighborhoods generate the overwhelming majority of platform revenue, led by **Pacific Beach ($5,755,683.00)**, **Mission Beach ($5,606,152.00)**, **La Jolla ($4,291,823.00)**, and **Ocean Beach ($3,686,221.00)**.
* **Price Sensitivity & Demand (`R² = 0.018`):** Price shows a weak negative relationship with review/booking counts (**R² = 0.018**), indicating that moderately priced properties attract significantly higher booking turnover (up to **686 reviews**), whereas ultra-luxury listings experience low booking frequency.

---

## Strategic Recommendations for Management
* **Optimize Dynamic Pricing for Occupancy:** Encourage hosts with overpriced, low-occupancy properties to adopt competitive mid-tier pricing strategies to maximize total revenue rather than relying on high per-night rates.
* **Prioritize Coastal Supply Acquisition:** Focus host onboarding and marketing campaigns on high-demand shoreline hubs (**Pacific Beach, Mission Beach, La Jolla, and Ocean Beach**), while offering targeted promotional visibility to nearby inland neighborhoods (*North Park*, *Hillcrest*, *Gaslamp*) to balance seasonal demand.
* **Promote High-Turnover Mid-Range Listings:** Feature mid-priced coastal properties with high review counts in platform search rankings to maximize conversion rates and booking volume.

---

## Tools & Tableau Techniques Used
* **Tools:** Tableau Desktop, Tableau Public, Microsoft Excel
* **Data Modeling & Calculations:** Calculated fields (`Total Earnings = Price × Number of Reviews`), currency formatting (`USD`), geographic mapping using `Latitude` and `Longitude`.
* **Visualizations & Analytics:** Horizontal Bar Charts (Top-N filtering), Geographic Symbol Maps with custom label alignment, Scatter Plots with Linear Trendlines and `R²` statistical summaries, Interactive 2×2 Executive Dashboard (`1366 × 768`), and a 4-Slide Management Storyboard.

---

## Repository Files
* **`Dashboard_SudeshnaBiswas.pdf`** — Exported 2×2 executive dashboard (landscape)
* **`Story_SudeshnaBiswas.pdf`** — Exported 4-slide management storyboard (landscape)
* **`Dashboard_SudeshnaBiswas.twbx`** — Packaged Tableau workbook
* **`README.md`** — Project documentation, insights, and live Tableau link
