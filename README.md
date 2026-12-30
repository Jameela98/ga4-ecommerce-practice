# GA4 E-commerce Analytics Practice – TechStore

An end-to-end Google Analytics 4 (GA4) implementation and analytics practice project built around a simulated e-commerce storefront hosted on GitHub Pages.

The project demonstrates the analytics workflow: website setup → event tracking → data validation → behavioral analysis → business insights and recommendations.

**Project Type:** Practical Analytics Project  
**Platform:** Google Analytics 4 (GA4)  
**Website:** TechStore – Simulated E-commerce Store  
**Live Website:** [https://jameela98.github.io/ga4-ecommerce-practice/](https://jameela98.github.io/ga4-ecommerce-practice/)  
**GitHub Repository:** [https://github.com/Jameela98/ga4-ecommerce-practice](https://github.com/Jameela98/ga4-ecommerce-practice)


---

## Project Overview

**TechStore** is a simulated e-commerce website developed as a hands-on **Google Analytics 4 (GA4)** implementation and analysis project. It demonstrates how to implement e-commerce event tracking, validate collected data, diagnose data-quality anomalies, analyze user behavior, evaluate product performance, and derive business insights using GA4.

> **Disclaimer:** All purchases, products, and revenue figures in this project are **simulated for educational purposes**. The website does not process real payments, use a production payment gateway, or persist live commercial orders.

---

## Project Objectives

- Using a ready functional e-commerce practice website on GitHub Pages.
- Configure a GA4 Property and Web Data Stream.
- Design an event tracking framework based on key user interactions. 
- Implement e-commerce event tracking with structured item-level parameters.
- Validate event collection and event parameters (including debugging and cleanup).
- Analyze the customer purchase journey using **Funnel Exploration**.
- Evaluate product performance using **Free Form Exploration**.
- Analyze traffic sources, user engagement, and attribution anomalies.
- Translate analytics findings into actionable business insights while documenting limitations.

---

## Tools & Technologies

- **Google Analytics 4 (GA4)** (Realtime, DebugView, Traffic Acquisition, Explorations)
- **HTML5, CSS3, Vanilla JavaScript** (single-page `index.html`)
- **GitHub & GitHub Pages** (`main` branch, `/(root)` folder)
- **GA4 Explorations:** Funnel Exploration & Free Form Exploration

---

## Website Implementation

TechStore is a simulated storefront featuring four products:
- **Wireless Headphones** (`P001`, $45)
- **Smart Watch** (`P002`, $75)
- **Laptop** (`P003`, $650)
- **Wireless Mouse** (`P004`, $20)

The storefront supports product interactions, adding items to the cart, initiating checkout, and simulating a purchase confirmation flow.

**Simulated User Journey:**  Product View → Add to Cart → Begin Checkout → Demo Purchase

---

## GA4 Implementation & Event Tracking

A Google tag (`gtag.js`) was installed directly inside `<head>` using the GA4 Measurement ID (`G-GXS7Q16K5S`) rather than adding a GTM container (`GTM-T7LWRLZP`), since direct installation satisfies the project scope without unnecessary complexity.

### Tracked Events
The following events were implemented to measure the main interactions in the simulated shopping journey

| Event Name |Trigger | Business Purpose |
| :--- | :---: | :---: |
| `page_view` | Automatically collected page view | Measure page visits |
| `view_item` | User views a product through the product interaction | Measure product interest |
| `add_to_cart` | User adds a product to the cart | Measure shopping intent |
| `begin_checkout` | User initiates the checkout process | Measure checkout initiation |
| `purchase` | Simulated purchase event | Measure simulated completed purchases |




### E-commerce Parameters
The custom e-commerce events use structured parameters to provide product-level and transaction-level information: 

- `currency` (`USD`)
- `value` ( Monetary value associated with the event )
- `items` (array containing `item_id`, `item_name`, `price`, `quantity`)
- `transaction_id` (for `purchase` events, formatted as `DEMO-<timestamp>`)

Events are dispatched through a centralized `trackEvent()` helper wrapping `window.gtag("event", ...)`.

This approach keeps event tracking organized and reusable across the website's interaction functions.

---

## Data Validation & Debugging

Event collection was tested using **GA4 Realtime** and **DebugView** during implementation, separating **Event Collection Validation** from **Event Parameter Validation**:

- Confirmed that expected custom and automatic events reached GA4.
- Addressed `DebugView` visibility and intermittent mobile Tag Assistant disconnections by temporarily passing `debug_mode: true` during testing, then **removing temporary debug configuration** and confirming continued collection in Realtime.
- Inspected e-commerce parameters and transaction IDs (e.g., verifying `add_to_cart` for `P001` with `currency: "USD"`, `value: 45`, `quantity: 1`, and noting that `price: 45000000` in `DebugView` reflects GA4's `micros` representation rather than a JavaScript bug).
- The following events were observed in GA4 Realtime: page_view, view_item, add_to_cart, begin_checkout, purchase.
- Key Event Configuration: The purchase event was confirmed as a Key Event in GA4.
The other implemented events were used for behavioral analysis but were not configured as Key Events in the current setup.


---

## GA4 Analysis

GA4 Explorations and standard reports were used to examine user behavior, product interactions, and traffic acquisition.


### 1. Funnel Exploration

A four-step **Closed Funnel** (`Active Users`, exact event matching) was built to examine progression, completion/abandonment rates, and device breakdown (`Mobile` vs. `Desktop`):

1. Product View (`view_item`)
2. Add to Cart (`add_to_cart`)
3. Begin Checkout (`begin_checkout`)
4. Purchase (`purchase`)

**Analysis objectives:**

- Examine progression through the shopping journey.
- Identify where users drop out of the funnel.
- Compare funnel behavior across device categories.
- Understand the difference between completion and abandonment rates.
  
**Key observations:** The main drop-off in the observed sample occurred between `view_item` and `add_to_cart` (33.33%). Mobile showed a lower transition rate than Desktop (50% vs. 100%), but the sample size is too small to justify UX changes.

**Device Category Analysis**

- The initial funnel data showed differences between mobile and desktop progression.
- However, the number of observed users was very small. Therefore, the results were treated as preliminary observations rather than conclusive evidence of differences in device performance.

**Key analytical consideration:** A larger sample size is required before making UX or conversion optimization decisions based on device-level differences.

![Purchase Funnel Exploration](Purchase%20Funnel%20Exploration%20.png)

![Purchase Funnel Exploration - Device Breakdown](Purchase%20Funnal%20Exploration%201.png)


### 2. Product Performance Analysis

A **Free Form Exploration** using `Item name` (after noticing custom `Product_name` yielded `(not set)`) evaluated `Active Users`, `Items Viewed`, `Items Added to Cart`, `Item Quantity`, `Items Purchased`, and `Item Revenue`.

**Key observations:**
- **Wireless Headphones** recorded the highest number of item views and purchases by item count in the observed data.
- **Laptop** generated the highest item revenue, despite having fewer purchases by item count, reflecting its higher unit price.
- Aggregate item ratios (e.g., cart additions vs. views) are not treated as user-level conversion rates.
- Product popularity by quantity and revenue contribution are different performance indicators and should not be treated as interchangeable.

This analysis demonstrates the importance of evaluating product performance using multiple metrics rather than relying on sales volume alone.
![Product Performance Analysis](Product%20Performance%20Analysis.png)



### 3. Traffic Acquisition Analysis

The Traffic Acquisition report was used to evaluate session sources, engagement, and revenue attribution.

Reviewed **17 sessions** across `Session Primary Channel Group` and `Session Source / Medium` (post-USD switch), tracking `Sessions`, `Engaged Sessions`, `Engagement Rate`, `Average Engagement Time per Session`, `Events per Session`, `Key Events`, `Session Key Event Rate`, and `Total Revenue`.

The analysis was further explored using the Session source / medium dimension.

Key Findings:
**Key observations:** Direct had the highest session volume with lower engagement. Referral showed higher engagement, largely influenced by `tagassistant.google.com` testing sessions. Sources such as `github.com` and `chatgpt.com` also appeared in small counts. Some sessions had an unattributed (not set) source/medium value, which required careful interpretation.

These observations describe the collected test data and should not be interpreted as evidence of real marketing channel performance.

![Traffic Acquisition Analysis](Traffic%20Acquisition%20Analysis.png)

![Traffic Acquisition Analysis - Source / Medium](Traffic%20Acquisition%20Analysis%201.png)

### 4. Data Quality Investigation: `(not set)` Revenue

During the analysis, sessions and revenue associated with (not set) appeared in the Traffic Acquisition report.

Further exploration was performed using event-level details and transaction information.

The investigation showed that the relevant purchase events were generated manually during testing through **Tag Assistant**.

**Important interpretation:**

- These purchases were test transactions, not real customer purchases.
- Their associated revenue must not be interpreted as actual business revenue.
- Test sessions can affect traffic attribution and performance reports.
- Test data must be distinguished from genuine customer activity when interpreting analytics results.

The investigation highlighted the importance of understanding data collection context before drawing business conclusions.


### 5. Landing Page Analysis

The Landing Page report was reviewed, but deeper page-level analysis was skipped because TechStore currently consists of a single page.
![Landing Page Analysis](Landing%20page%20Analysis.png)


---

## Key Business Insights

- High product views do not automatically translate into the highest revenue.
- Revenue reflects both unit volume and pricing structure.
- Traffic volume alone does not indicate traffic quality; engagement metrics add necessary context.
- Funnel analysis surfaces friction points, while small samples and test traffic must be accounted for before acting.

---

## Limitations & Data Considerations

- Educational practice store with simulated transactions and no real payments.
- Test and QA traffic (including Tag Assistant and mobile debug sessions) affects acquisition, key events, and revenue totals.
- Small sample size prevents generalizing findings to real customer behavior.
- Single-page architecture limits traditional landing-page comparisons.

---

## Recommendations & Next Steps

- Separate test traffic using GA4 filters or dedicated test properties before evaluating channel performance.
- Gather larger real-user volume before revisiting mobile vs. desktop UX decisions or adding `User Acquisition` (`First user source / medium`) analysis.
- Optionally add `view_item_list` and `select_item` to separate catalog impressions from clicks.

---

## Project Outcome

Practical experience across GA4 configuration, e-commerce event instrumentation, parameter/debug validation, attribution troubleshooting, funnel and product explorations, and evidence-bounded reporting.
