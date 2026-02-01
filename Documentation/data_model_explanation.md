# Data Model Explanation

## 📌 Overview
This project follows a **star schema data model** designed for scalable and reliable Business Intelligence analysis.  
Raw GA4 event-level data was transformed into session-level fact tables and connected to descriptive dimension tables to support accurate KPI calculations and predictable filtering behavior in Power BI.

---

## ⭐ Why Star Schema?
A star schema was chosen because it:
- Simplifies complex GA4 event data
- Prevents ambiguous relationships and double counting
- Improves query performance and model readability
- Aligns with enterprise BI best practices

This approach ensures that all KPIs are calculated consistently across filters and visuals.

---

## 🟦 Fact Table

### `fact_sessions_enriched`
The central fact table represents **one row per user session** and contains all measurable metrics used in the dashboard.

**Key Attributes:**
- `session_id`
- `user_pseudo_id`
- `session_date`
- `total_events`
- `total_engagement_time`
- `funnel_stage_reached`
- `bounce_flag`
- Funnel indicators (viewed_item, added_to_cart, began_checkout, purchased)

This table drives all analytical measures in Power BI.

---

## 🟨 Dimension Tables

### `dim_date`
Provides time-based slicing and trend analysis.
- date
- week
- month
- year

### `dim_traffic`
Describes acquisition source and medium.
- traffic_source
- traffic_medium
- traffic_key (surrogate key)

### `dim_device` *(logical dimension via fact table)*
Used for device-level analysis.
- device_category (Desktop, Mobile, Tablet)

### `dim_country` *(logical dimension via fact table)*
Used for geographic segmentation.
- country

---

## 🔗 Relationships
All relationships follow strict star schema principles:

- One-to-many (1:*) relationships from dimension tables to the fact table
- Single-direction filter flow (dimensions → fact)
- Surrogate keys used where natural keys could cause many-to-many issues

This ensures accurate aggregation and predictable behavior across visuals.

---

## 🧮 KPI & Measure Design
- All KPIs are implemented as **DAX measures**, not calculated columns
- Measures are defined at the session level to avoid double counting
- Funnel conversion and drop-off metrics are derived from session-level indicators
- Engagement and bounce metrics use BI-defined logic rather than GA4 defaults

This design allows KPIs to remain consistent across different dashboard pages and filters.

---

## ⚠️ Modeling Considerations
- Staging and intermediate tables were excluded from the Power BI model
- Fact-to-fact relationships were intentionally avoided
- Many-to-many relationships were resolved using surrogate keys
- Technical columns were hidden from report consumers

These decisions improve both usability and analytical reliability.

---

## 🎯 Outcome of the Data Model
- Clean and maintainable semantic layer
- Accurate funnel and engagement metrics
- Fast performance in Power BI
- Interview-ready BI architecture aligned with real-world analytics practices

---

## ✅ Summary
The final data model transforms complex GA4 event data into a structured, business-friendly format.  
By applying star schema principles and disciplined KPI design, the model supports clear storytelling, accurate insights, and confident decision-making.
