# GA4 Public E-commerce Dataset — Overview

## 📌 Dataset Summary
This project uses the **GA4 Public E-commerce Events Dataset** available in **Google BigQuery**.  
The dataset contains anonymized, event-level data collected from a sample e-commerce website using **Google Analytics 4 (GA4)**.

Each row represents a **single user event**, making the dataset suitable for analyzing:
- User behavior
- Funnel progression
- Engagement patterns
- Traffic source performance

---

## 🗂 Dataset Source
- **Platform:** Google BigQuery  
- **Dataset Name:** `bigquery-public-data.ga4_obfuscated_sample_ecommerce`  
- **Table Format:** `events_YYYYMMDD`  
- **Data Type:** Event-based (GA4)

---

## 🧠 GA4 Data Characteristics
- Event-level data (not session-level by default)
- Nested and repeated fields (`event_params`)
- Requires transformation to derive:
  - Sessions
  - Funnel stages
  - Engagement metrics

### Key Identifiers
- `user_pseudo_id` — anonymized user identifier  
- `ga_session_id` — session identifier (extracted from `event_params`)  
- `event_name` — type of user interaction  

---

## 🔍 Events Used in This Project
The analysis focuses only on **meaningful e-commerce funnel events** to avoid noise.

| Funnel Stage        | GA4 Event Name     |
|-------------------|--------------------|
| Page View         | page_view          |
| Product View      | view_item          |
| Add to Cart       | add_to_cart        |
| Checkout Started  | begin_checkout     |
| Purchase          | purchase           |

Non-business events such as `scroll`, `user_engagement`, and `first_visit` were excluded.

---

## 🧱 Data Preparation & Modeling
- Raw GA4 events were **flattened** using BigQuery SQL
- Session-level tables were created by aggregating events using `ga_session_id`
- A **star schema** was implemented for BI analysis:
  - **Fact Table:** Session-level metrics
  - **Dimensions:** Date, traffic source, device category, country

All KPIs and funnel metrics were calculated using **DAX measures** in Power BI.

---

## ⚠️ Limitations & Assumptions
- Revenue and AOV metrics were excluded due to inconsistent availability in the public dataset
- Data is **sampled and anonymized**, not real company data
- Analysis focuses on **behavioral and funnel insights**, not financial performance

These limitations were intentionally respected to ensure analytical accuracy.

---

## 🎯 Why This Dataset Was Chosen
- Represents real-world **GA4 event-based analytics challenges**
- Provides hands-on experience with **nested data in BigQuery**
- Well-suited for funnel, engagement, and traffic quality analysis
- Aligns with how modern **BI and product analytics teams** operate

---

## ✅ Intended Use
This dataset is used exclusively for:
- Learning and skill demonstration
- Portfolio and interview presentation
- Business intelligence practice

No commercial or business decisions are derived from this data.
