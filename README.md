# District by Zomato: Revenue & Customer Churn Analytics Dashboard

An interactive **Power BI** dashboard that tracks revenue, customer churn, age-group segmentation and category performance for a District by Zomato–style going-out platform (Dining, Movies, Events, Stores and Play).

> **Note:** The dataset is **synthetic** (simulated for practice, 20,000 customers and about 2 lakh orders, Jan 2023 – Dec 2025). It is not real Zomato or District data.

---

## Dashboard Preview

![Dashboard Preview](https://github.com/anshanalytics/district-zomato-revenue-churn-dashboard/blob/main/Snapshot%20of%20the%20Dashboard.png?raw=true)

---

## Business Problem

A going-out and ticketing platform earns from many categories, such as dining, movies, events, stores and sports. The business team needs clear answers to questions like:

- How is revenue growing month by month and year by year?
- Which categories and cities contribute the most revenue?
- Which age groups are the biggest customer base, and which of them are leaving (churning)?
- Are customers who join as members more loyal than non-members?
- When do festive and seasonal spikes happen, so that offers can be planned in time?

Without one consolidated view, these answers sit in separate reports and decisions get delayed.

---

## Goal of the Dashboard

Give business and marketing teams a single, easy-to-read view to:

1. Track **revenue** and its growth over time.
2. Monitor **customer base and churn** (overall and by age group).
3. Compare **category** and **city** performance.
4. Filter everything by **Year, Month and Category** using slicers.

---

## Business Insights

Based on the synthetic dataset (2023–2025):

- **Revenue grew strongly:** total net revenue is about **₹32.8 Cr**, rising from ₹3.3 Cr (2023) to ₹10.7 Cr (2024) and ₹18.8 Cr (2025).
- **Two categories lead:** **Dining and Events** contribute about **34% each**. Movies add 15%, Stores 12% and Play 5%.
- **Festive season matters:** **December is the peak month (about 15% of total revenue)**, and **Oct–Dec together give about 36%**, driven by Diwali, year-end parties and event season.
- **Core customers are 25–34:** this age group makes up **44% of customers** and contributes **49% of revenue**.
- **Young users churn the most:** churn is about **27% for ages 18–24**, against about **12% for 45+**.
- **Members are stickier:** District members churn at about **12.5%**, versus about **24%** for non-members.
- **Metro cities dominate:** Tier-1 cities give about **84% of revenue**, with **Mumbai, Bengaluru and Delhi** as the top three.
- **Overall churn is about 22%**, where churn means no order for 90 or more days.

---

## Features & Highlights

- **KPI cards:** Revenue, Active Customers, Churn % and Revenue per Customer.
- **Slicers:** Year, Month and Category, with interactive cross-filtering.
- **Revenue by Month:** column chart showing trend and festive peaks.
- **Category Revenue:** horizontal bar chart comparing the 5 categories.
- **Customers & Churn by Age Group:** customer count with churn % overlay.
- **Monthly Churn Trend:** line chart built with a custom churn-date logic in DAX.
- **Top Cities:** top 10 cities by revenue.
- **Custom design:** two-colour theme (Red `#E23744` and Charcoal `#1F2937`) on a clean white background.
- **Data model:** star-style model with a Date table and an inactive relationship used through `USERELATIONSHIP` for churn.

---

## Tech Stack

| Area | Tools |
|---|---|
| Visualization | Power BI Desktop |
| Calculations | DAX (measures, calculated columns, date table, time intelligence) |
| Data generation | Python (pandas, NumPy) for the synthetic dataset |
| Data format | CSV (`customers.csv`, `orders.csv`) |
| Design | Custom Power BI theme (JSON) and background template |

---

## Business Impact

- **Faster decisions:** one dashboard replaces multiple manual reports.
- **Better campaign timing:** festive peaks (Oct–Dec) show when to run offers and stock up on inventory and partnerships.
- **Targeted retention:** high churn in the 18–24 group points to where loyalty offers and re-engagement campaigns are needed.
- **Membership value:** the lower churn among members supports pushing membership sign-ups.
- **Smarter category and city focus:** shows where revenue is concentrated and where growth can be pushed (Tier-2 cities, Play and Stores).

---

## Project Outcome

- Built a complete, interactive **end-to-end Power BI dashboard** from raw data to a polished report.
- Designed a **data model** with proper relationships and a dedicated Date table.
- Wrote **DAX measures** for revenue, customers, churn, YoY growth and monthly churn trend.
- Turned about **2 lakh orders** and **20,000 customers** into clear, decision-ready insights.
- Applied a consistent **visual theme** and layout suitable for business presentation.

---

## Dataset

| File | Rows | Description |
|---|---|---|
| `customers.csv` | 20,000 | Age, age group, gender, city, city tier, signup and last order date, member flag, churned |
| `orders.csv` | ~2,00,000 | Order date, category, sub-category, quantity, gross, discount and net revenue, payment mode, city, platform |

**Churn definition:** a customer with no order for 90 or more days as of 31 Dec 2025.

---

## Author

**Your Name**
BTech (Computer Science and Information Technology), SR Group of Institutions, Jhansi

- GitHub: [anshanalytics](https://github.com/anshanalytics)
- LinkedIn: add your LinkedIn link here
- Email: add your email here
