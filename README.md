
# E-commerce Cart Abandonment Analysis

**Business Analysis | Power BI | Power Query**

## 📌 Executive Summary

This project analyses cart abandonment for the Google Merchandise Store using customer activity data.

The objective was to understand where customers drop off during the shopping journey and examine abandonment patterns across different devices and countries.

Using Power Query and Power BI, I prepared the dataset, analysed session-level activity, developed an interactive dashboard, and identified opportunities to improve checkout conversion.

The analysis found an approximately **83% validated cart abandonment rate**, with only 36.23% of cart sessions also containing a checkout event.

## 📊 Dashboard Preview

The Power BI dashboard presents key metrics related to cart abandonment, checkout conversion, session activity, and device- and country-wise abandonment patterns.

![E-commerce Cart Abandonment Dashboard](Dashboard/Dashboard_Screenshot.png)

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Context](#-business-context)
3. [Key Stakeholders](#-key-stakeholders)
4. [Project Scope](#-project-scope)
5. [Business Problem](#-business-problem)
6. [Project Objectives](#-project-objectives)
7. [Assumptions](#-assumptions)
8. [Constraints and Limitations](#-constraints-and-limitations)
9. [Project Workflow](#-project-workflow)
10. [Project Deliverables](#-project-deliverables)
11. [My Role](#-my-role)
12. [Tools and Technologies](#-tools-and-technologies)
13. [Repository Structure](#-repository-structure)
14. [Project KPIs](#-project-kpis)
15. [Key Findings](#-key-findings)
16. [Business Recommendations](#-business-recommendations)
17. [Skills Demonstrated](#-skills-demonstrated)
18. [Future Enhancements](#-future-enhancements)
19. [Disclaimer](#-disclaimer)
20. [Author](#-author)

## 📖 Project Overview

The Google Merchandise Store dataset contains customer activity events related to adding products to carts, beginning checkout, and completing purchases.

This project focuses on analysing these activities to understand cart abandonment and checkout conversion patterns.

The analysis was carried out using Power Query for data preparation and Power BI for data analysis and visualisation.

## 🏢 Business Context

The business needs better visibility into customer activity throughout the shopping journey.

A high number of sessions contain cart activity without a corresponding purchase event. Understanding these patterns can help the business identify areas of the shopping experience that may need further investigation and improvement.

As a Business Analyst, the objective was to analyse the available data, identify important patterns, and present findings through a Power BI dashboard.

## 👥 Key Stakeholders

| Stakeholder | Responsibility |
|---|---|
| E-commerce Manager | Monitors sales and checkout conversion. |
| Product / UX Team | Focuses on improving the shopping experience. |
| Data & Analytics Team | Manages customer activity data and reporting. |
| Business Analyst | Analyses data, identifies patterns, and provides recommendations. |

*These are assumed stakeholders for this independent portfolio case study.*

## 📌 Project Scope

### In Scope

- Cart, checkout, and purchase event analysis.
- Cart abandonment measurement.
- Checkout conversion analysis.
- Device-wise abandonment comparison.
- Country-wise abandonment comparison.
- Power Query data preparation.
- Power BI dashboard development.
- Business findings and recommendations.

### Out of Scope

- Identifying the exact reasons behind cart abandonment.
- Payment method and payment failure analysis.
- Shipping cost and discount analysis.
- Website or checkout redesign implementation.
- Marketing campaign analysis.

## 🎯 Business Problem

The Google Merchandise Store has a significant number of shopping sessions where customers add products to their carts but do not complete a purchase.

The business wants to understand where customers drop off during the shopping journey and whether cart abandonment patterns differ across devices and countries.

## 🎯 Project Objectives

1. Measure customer activity across cart, checkout, and purchase stages.
2. Calculate cart abandonment and checkout conversion rates.
3. Compare abandonment patterns across different devices and countries.
4. Identify opportunities to improve checkout conversion through data-backed recommendations.

## 📋 Assumptions

- The available event data represents customer activity recorded by the Google Merchandise Store.
- A session is identified using a combination of user ID and session ID.
- Relevant events occurring within the same session are used to calculate abandonment and conversion measures.
- Device and country information are used to compare session patterns.
- The analysis is based on the available historical dataset.

## ⚠️ Constraints and Limitations

- Analysis is limited to the available historical data from November 2020 to January 2021.
- Same-session event presence does not confirm the chronological order of events.
- The dataset does not provide sufficient information to identify the exact reasons for cart abandonment.
- Payment failures, shipping costs, discounts, and customer feedback are not available.
- Country-wise results should be interpreted carefully, especially where session volumes are low.

## 🔄 Project Workflow

1. **Business Understanding:** Defined the business problem, objectives, scope, and requirements.
2. **Data Collection:** Obtained the Google Merchandise Store dataset.
3. **Data Preparation:** Cleaned and transformed the data using Power Query.
4. **Data Modelling:** Created relationships between relevant tables and prepared session-level analysis.
5. **Data Analysis:** Calculated cart abandonment and checkout conversion measures.
6. **Dashboard Development:** Created a Power BI dashboard to present the key findings.
7. **Documentation:** Prepared the BRD, FRD, user stories, and final analysis report.
8. **Recommendations:** Identified areas for further investigation and potential improvement.

## 📦 Project Deliverables

| Deliverable | Description |
|---|---|
| Business Requirements Document (BRD) | Business problem, objectives, scope, and requirements. |
| Functional Requirements Document (FRD) | Functional requirements for the analysis and dashboard. |
| User Stories & Acceptance Criteria | Expected dashboard functionality and stakeholder needs. |
| Power BI Dashboard | Interactive view of key metrics and abandonment patterns. |
| Final Analysis Report | Findings, insights, and business recommendations. |
| Dataset Source | Original dataset reference. |

## 🧑‍💼 My Role

As a Business Analyst working on this independent case study, I was responsible for understanding the business problem, preparing the data, analysing customer activity, and presenting the findings.

### Responsibilities

- Defined the business problem and project objectives.
- Prepared the Business Requirements Document (BRD).
- Documented functional requirements and user stories.
- Cleaned and transformed data using Power Query.
- Created session-level measures for cart abandonment and checkout conversion.
- Developed a Power BI dashboard.
- Analysed device-wise and country-wise abandonment patterns.
- Prepared findings and business recommendations.

## 🛠️ Tools and Technologies

| Category | Tools |
|---|---|
| Business Analysis | BRD, FRD, User Stories, Acceptance Criteria |
| Data Preparation | Power Query |
| Data Analysis | Power BI, DAX |
| Data Visualisation | Power BI |
| Documentation | Microsoft Word |
| Version Control | Git and GitHub |

## 📂 Repository Structure

```text
E-commerce-Cart-Abandonment-Analysis/
│
├── README.md
│
├── Documentation/
│   ├── BRD.docx
│   ├── FRD.docx
│   ├── User_Stories.docx
│   └── Final_Analysis_Report.docx
│
├── Dashboard/
│   ├── Cart_Abandonment_Dashboard.pbix
│   └── Dashboard_Screenshot.png
│
└── Dataset/
    └── Dataset_Source_Link.txt
```

## 📊 Project KPIs

| KPI | Value |
|---|---:|
| Total Cart Sessions | 14,578 |
| Validated Cart Abandonment | 83% |
| Cart-to-Checkout Rate | 36.23% |
| Checkout-to-Purchase Rate | 47.44% |
| Analysis Period | 26 Nov 2020 – 31 Jan 2021 |

## 📊 Key Findings

- Approximately 83% of validated cart sessions did not contain a purchase event in the same session.
- Only 36.23% of validated cart sessions also contained a checkout event.
- 47.44% of validated checkout sessions also contained a purchase event.
- Desktop abandonment was 83.38%, mobile was 82.51%, and tablet was 81.94%.
- Cart abandonment rates varied across countries, with the top six countries compared by session volume.

## 💡 Business Recommendations

1. **Improve the cart-to-checkout journey** by simplifying the steps customers take to proceed to checkout.
2. **Review the checkout experience** and identify possible issues that prevent customers from completing purchases.
3. **Focus on high-abandonment segments** by monitoring device and country-wise trends and prioritising areas with higher drop-off rates.

## 📈 Skills Demonstrated

- Business Analysis
- Requirement Documentation
- Business Requirements Document (BRD)
- Functional Requirements Document (FRD)
- User Stories and Acceptance Criteria
- Data Cleaning and Transformation
- Power Query
- Power BI
- DAX Measures
- Data Visualisation
- Session-Level Analysis
- Business Insights and Recommendations

## 🚀 Future Enhancements

- Analyse additional and more recent customer activity data.
- Include checkout-stage timestamps to validate the chronological funnel.
- Investigate payment and shipping-related abandonment using additional data.
- Conduct device-specific usability analysis.
- Compare performance before and after checkout improvements.
- Develop additional dashboard views for deeper analysis.

## ℹ️ Disclaimer

This project is an independent portfolio case study created to demonstrate Business Analysis, data preparation, data analysis, and reporting skills.

The analysis is based on the publicly available Google Merchandise Store dataset. Findings represent patterns in the available historical data and should not be interpreted as confirmed causes of customer abandonment.

## 👤 Author

**Aanya Magarkar**

Aspiring Business Analyst interested in solving business problems through data analysis, business requirements, and data-driven recommendations.

**Core Skills:** Power BI • Power Query • Excel • Business Analysis • BRD • FRD • User Stories • DAX

