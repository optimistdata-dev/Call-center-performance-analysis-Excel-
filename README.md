# Call Center Performance Analysis (Excel)

**An interactive Excel dashboard that shows which reps, time periods and customer groups drive revenue and satisfaction at a call center, and where to improve.**

<img src="Dashboard.png" width="800">
---

## Business Question

> **Which reps, time periods and customer segments drive revenue and satisfaction at this call center, and where are the biggest opportunities to improve?**

To answer it, I broke it into five questions:

1. Which reps perform best, and who is the most efficient?
2. When is call demand highest?
3. How satisfied are customers, and where is satisfaction weakest?
4. Who is calling, and which cities bring in the most revenue?
5. Does a longer call lead to a bigger purchase or a happier customer?

---

## Key Numbers

| Calls | Revenue | Total call time | Avg. rating | 5-star calls |
|:---:|:---:|:---:|:---:|:---:|
| **1,000** | **$96,623** | **89,850 min** | **3.88 / 5** | **307 (30.7%)** |

---

## Insights

**1. Rep performance**
- **R03** earns the most revenue ($21,000) and is the most efficient, at about **$1.18 per call-minute**.
- **R04** earns the least ($16,651) and has the longest calls (about 96 min), at only **$0.94 per call-minute**.
- **R02** handles the most calls (218) and has the most 5-star ratings (74), but also the most 1–2 star ratings (22), so their results are polarized.
- **R05** has the lowest share of 5-star calls (25%, against 29–34% for the other reps).

**2. Demand patterns**
- **March, April and October** account for **40.5%** of all calls (405 of 1,000).
- Weekdays are fairly even (128–161 calls), so the staffing insight is **seasonal, not daily**.

**3. Customer satisfaction**
- **73.5%** of calls are rated 4 or 5 stars.
- **Cincinnati** is the happiest city (4.03) and **Columbus** the least (3.78).
- **Mondays** have the lowest average rating (3.75).

**4. Customer mix**
- **Cleveland** brings in the most revenue ($37.8K), and its callers are 84% female.
- **Columbus** callers are 62% male.

**5. Call length**
- Call duration has almost **no relationship** with purchase amount or satisfaction (correlation of about 0), so **longer calls don't pay off**.

---

## My Recommendations

- **Plan staffing around March, April and October**, when call volume peaks.
- **Coach R04 on call efficiency.** Their calls are the longest but earn the least per minute.
- **Learn from R03's approach** and share it with the team.
- **Investigate R02's low ratings.** They have strong volume and many 5-stars, but also the most 1–2 star calls.
- **Look into Columbus's lower satisfaction** and Monday's dip.

> ⚠️ Differences between reps' average ratings are small (3.87–3.92), so treat the rating findings as indicators to investigate, not firm conclusions.

---

## Dashboard Features

- **KPI cards** for calls, revenue, call time, 5-star calls and average rating
- **Rep slicer** that updates every chart and KPI, plus a rep photo with call and revenue ranking
- **Call trend** by month and **calls by day of week**
- **Male vs. female callers** by city
- **Rating distribution** (1 to 5 stars)
- **City / customer × rep revenue matrix** with in-cell data bars

| R01 | R02 | R03 |
|:---:|:---:|:---:|
| <img src="R01.png" width="800"> | <img src="R02.png" width="800"> | <img src="R03.png" width="800"> |

| R04 | R05 |
|:---:|:---:|
| <img src="R04.png" width="800"> | <img src="R05.png" width="800"> |

---

## 🛠️ Excel Skills Demonstrated

| Area | What I used |
|---|---|
| **Data prep** | Excel Tables, helper columns (fiscal year, day of week, duration bucket, rounded rating) |
| **Formulas** | `XLOOKUP`, `IF`, `MONTH`, `YEAR`, `TEXT`, `ROUND`, `RANK.AVG`, `COUNTA`, `NA` |
| **Analysis** | 9 PivotTables, Data Model, calls linked to customer attributes (gender, age, city) |
| **Visualization** | Line, bar, stacked and distribution charts, KPI cards, in-cell data bars |
| **Interactivity** | Slicer-driven dashboard with dynamic rep photo and ranking labels |
| **Storytelling** | Business questions → insights → recommendations |

---

**Workbook sheets:** `Data` (cleaned dataset) · `PIVOT KPIs` (pivot tables) · `Dashboard` (final report) · `Assets` (images)

---

## About the Data

- **1,000 calls** from **Jan 1 to Dec 31, 2025**, handled by **5 reps** (R01–R05)
- **15 customers** across **3 Ohio cities** (Cincinnati, Cleveland, Columbus), with gender and age
- Each call has duration, purchase amount (USD) and a satisfaction rating (1–5)
- The `FY` column uses a **July–June fiscal year**, so Jul–Dec 2025 is labeled FY2026

---

## ▶️ How to Use

1. Download `P3_MY_CHANDOO_DASHBOARD.xlsx` and open it in **Microsoft Excel** (desktop version recommended, since slicers and the Data Model may not work fully in Excel Online).
2. Go to the **Dashboard** sheet.
3. Click a rep in the slicer to filter. Click again, or use the clear-filter icon, to see all reps.

---

## Credits

The dataset comes from the 4-hour Excel course by [**Chandoo.org**](https://chandoo.org/wp/wp-content/uploads/2024/12/4-hour-course-xl-files.zip). 

---

## 👤 About Me

**I am Ismail Adelakun**, building a career in data analysis, with varsity degrees backgrounds in biochemistry(BSc) and education(PGDE).

- LinkedIn: https://www.linkedin.com/in/ismail-ademola-adelakun
- X: https://x.com/optimistdata
- Email: ismailademolaadelakun@gmail.com

*Open to data analysis roles and freelance projects. Let's connect!*
