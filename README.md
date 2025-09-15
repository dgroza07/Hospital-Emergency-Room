# 🏥 Hospital Emergency Room Dashboard (Power BI Healthcare Analytics)

<img width="1255" height="766" alt="HERD MV" src="https://github.com/user-attachments/assets/46c20a22-cc0a-4f9b-b89e-03994e3366f3" />


**Project by:** Daniel Groza  
**Sector:** Healthcare Analytics  
**Tool:** Power BI  
**Dataset:** 8,892 Patient Records (2023–2024)

---

## 📌 Project Overview

This Power BI project delivers a comprehensive **Emergency Room (ER) performance dashboard** focused on patient throughput, operational efficiency, and equity of care. Using a dataset of nearly 9,000 ER visits, this solution provides data-driven insights for healthcare administrators to optimize staffing, reduce wait times, and improve patient satisfaction.

---

## 💼 Business Problem

Emergency departments often struggle with long wait times, overcrowding, and inconsistent patient experiences. Hospital leadership needs a system to:

- Monitor **key operational metrics**
- Identify **peak hours & demographic patterns**
- Improve **patient flow and satisfaction**
- Optimize **resource allocation** (staff, space, departments)

---

## 📊 Dataset Summary

| Field | Description |
|-------|-------------|
| Patient ID | Unique anonymized patient identifier |
| Admission Date | ER check-in timestamp |
| Gender | Patient's gender |
| Age | Patient’s age at admission |
| Race | Racial identity for demographic trends |
| Wait Time | Time (in minutes) from arrival to first contact |
| Department Referral | ER referral department (e.g., Ortho, Cardio) |
| Admitted | True/False flag for inpatient admission |
| Satisfaction Score | 1–10 rating of ER experience |

---

## ⚙️ Tools & Techniques Used

- **Power BI Desktop**
- Power Query for ETL
- DAX for KPI Calculations
- Slicers for filtering
- Floating layout for symmetry

---

## 📈 Dashboard Structure
<img width="1255" height="766" alt="HERD MV" src="https://github.com/user-attachments/assets/b90a3800-cde3-4252-97de-730afa59a2fc" />
<img width="1257" height="763" alt="HERD CV" src="https://github.com/user-attachments/assets/ef26f819-ec08-4dd0-a0e6-14f67464d0e4" />
<img width="1258" height="762" alt="HERD PD" src="https://github.com/user-attachments/assets/a81a05f1-9c10-47bd-a561-14f9ebc6be9e" />
<img width="1261" height="767" alt="HERD KT" src="https://github.com/user-attachments/assets/3f0d0f76-aef4-4a64-bf13-3d3516b571ae" />

The dashboard consists of 4 interactive views:

### 1. 📆 Monthly View
Track monthly trends and metrics:
- Avg. Wait Time (April 2024): 35.6 mins
- Satisfaction Score: 4.82 / 10
- Age group 60–69 is highest volume
- Peak days: Sat, Wed, Sun

### 2. 📊 Consolidated View
Full summary across date range:
- Total Patients: 8,892
- Avg. Wait Time: 35.2 mins
- Satisfaction Score: 4.99 / 10
- 59.19% seen in under 30 minutes
- 4443 admitted, 4449 not admitted
- 3,692 referrals (Ortho, Cardio highest)

### 3. 📋 Patient Details
Row-level table for granular analysis:
- View Age, Gender, Race, Wait Time
- Filterable by date range
- Supports operational drilldowns

### 4. 📌 Key Takeaways
Executive dashboard for decisions:
- High congestion: 5–8 AM
- Saturday = highest patient volume
- Low satisfaction tied to long wait times
- Summarized KPIs and action items

---

## 📊 Key KPIs

| KPI | Value |
|-----|-------|
| Avg. Wait Time | 35.2 minutes |
| % Seen in <30 Mins | 59.19% |
| Avg. Satisfaction | 4.99 / 10 |
| Total Referrals | 3,692 |
| Total Patients | 8,892 |
| Admission Rate | ~50% |

---

---

## 💡 Business Insights

The emergency room data reveals several key operational challenges and patient care patterns that have direct implications for hospital decision-makers:

1. **Chronic Early Morning Congestion (5–8 AM)**  
   Across both the Consolidated and Monthly views, the **5 AM to 8 AM window** consistently shows the **highest patient volume**. This is compounded on **high-traffic days** such as **Saturday, Wednesday, and Sunday**, which alone account for nearly **4,000 of the 8,892 visits**. Despite being early morning hours, these time blocks are critical pressure points where patients wait the longest, satisfaction is lowest, and throughput becomes strained.

2. **Low Satisfaction Scores Signal Underlying Service Gaps**  
   The average satisfaction score hovers around **4.99 out of 10**, dipping to **4.82** during high-volume months. This is alarmingly low for any patient-facing service line and suggests issues beyond just wait time — potentially **poor communication, inconsistent triage**, or lack of **clear follow-ups**.

3. **Just 59% of Patients Seen Within 30 Minutes**  
   Operational target benchmarks often aim for **>80% of ER patients to be seen within 30 minutes**. With only **59.19%** meeting that mark, the hospital may face **regulatory scrutiny**, **CMS penalty risks**, or **reputational decline**, especially if survey-based programs like HCAHPS are in place.

4. **High Referral Volume to Orthopedics and Cardiology**  
   Departments like **Orthopedics** and **Cardiology** dominate referrals — likely leading to departmental bottlenecks and downstream delays. This pattern raises resource allocation questions, especially regarding **specialist availability** and **on-call support**.

5. **Older Adult Demographics Drive Utilization**  
   Patients aged **60–79** make up the highest volume, requiring longer triage, more complex care plans, and higher admission rates. This demographic reality demands **geriatric-centered care planning** and may benefit from **chronic condition flagging systems** to expedite care.

6. **Equal Admission vs. Discharge Rates (~50/50)**  
   The nearly balanced split between admitted and non-admitted patients suggests a high ER burden managing both **true emergencies** and **lower-acuity cases** — possibly due to lack of urgent care alternatives, poor community education, or gaps in primary care access.

---

## 🛠️ Solutions & Implementation

Each insight leads to specific, high-impact operational and clinical improvements. Below are proposed solutions that can be immediately actioned or incorporated into long-term planning:

1. **Dynamic Staff Reallocation Based on Volume Heatmaps**  
   Implement dynamic shift scheduling where **nursing, intake staff, and triage support** are increased during **early morning hours**, especially on **weekends and midweek spikes**. Leverage Power BI to produce **rolling 30-day heatmaps** that auto-update based on volume.

2. **Satisfaction Recovery Protocols During Peak Times**  
   Create a protocol where **on-duty managers check in with waiting patients after 20–25 minutes**, especially if delays are expected. Acknowledge the delay, provide an updated ETA, and offer small gestures (e.g., water, seating options, updates) to maintain a perception of care.

3. **Fast Track Unit for Low-Acuity Patients**  
   Establish a “Fast Track” zone inside the ER or adjacent to it for patients with non-emergent conditions (e.g., minor injuries, mild fevers). This can quickly improve throughput and satisfaction while freeing up resources for acute cases. Criteria can be built using **Wait Time < X mins AND Age < Y AND Admin Flag = False** as a starting filter model.

4. **Referral Forecasting and Department Coordination**  
   Build a dashboard slicer that visualizes **referral volume by department and day**, enabling department heads (Cardiology, Ortho) to **predict surges** and proactively **schedule specialist coverage**. Tag specific hours with highest referral activity to create internal SLA-style agreements.

5. **Geriatric-Centric Workflow Optimization**  
   For the 60+ age group:
   - Pre-populate comorbidity flags (hypertension, diabetes) based on prior visits.
   - Consider **dedicated beds or care lanes** for older adults to minimize confusion and risk.
   - Evaluate whether falls, medication issues, or chronic pain cases dominate — and develop templates or quick-access order sets.

6. **Outreach Programs for Avoidable Visits**  
   If many non-admitted cases are showing up for issues treatable in outpatient settings, use Power BI to extract common visit reasons. Partner with **community health centers** or **telehealth providers** to redirect these cases and **educate patients** on proper ER use. This can reduce unnecessary volume by 10–15% in high-traffic months.

7. **Benchmark Monitoring & Alerting System**  
   Build alerts into Power BI to flag:
   - When satisfaction scores drop below 4.5 for >3 days
   - When <50% of patients are seen within 30 mins
   - When referral volumes exceed department capacity

These alerts should trigger **automated email or dashboard flags** to department leads or hospital administration to preempt crisis escalation.

---



---

## 📂 Project Files

```
📁 Hospital-ER-Dashboard/
├── Hospital Emergency Room Dashboard.pbix
├── Hospital ER_Data.csv
├── HERD CV.png
├── HERD MV.png
├── HERD PD.png
├── HERD KT.png
└── README.md
```

## 🧾 Terminology Reference

- **Patient ID**: A unique alphanumeric code for each patient. Essential for privacy and record tracking.
- **Patient Admission Date**: Timestamp of when the patient entered the ER. Useful for identifying trends and peak times.
- **Patient First Initial**: First letter of the first name; used for anonymization.
- **Patient Last Name**: May be anonymized but used for grouping or trend analysis.
- **Patient Gender**: Gender identity; used for demographic segmentation.
- **Patient Age**: Numerical age at time of admission. Used for age cohort analysis.
- **Patient Race**: Self-reported race/ethnicity. Enables disparity analysis in treatment or access.
- **Department Referral**: Destination department post-ER (e.g., Ortho, Cardio, Pediatrics).
- **Patient Admin Flag**:
  - `True`: Patient admitted for further treatment
  - `False`: Patient discharged or treated outpatient
- **Patient Satisfaction Score**: Scale (1–10) of patient-reported satisfaction post-visit.
- **Patient Wait Time**: Time from arrival to initial medical contact.
- **Patient CM (Case Manager)**: Staff coordinating care, responsible for follow-up and documentation.
