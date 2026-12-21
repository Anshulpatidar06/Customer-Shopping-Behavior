# 🛍️ Customer Shopping Behavior Analysis
### Python • PostgreSQL • Power BI

An end-to-end data analytics project that turns 3,900 raw retail customer transactions into clear business insights and recommendations. It covers the full analyst workflow: data cleaning in Python, business analysis in SQL, an interactive Power BI dashboard, and a final report and presentation.

![Dashboard Preview]
<img width="1351" height="732" alt="image" src="https://github.com/user-attachments/assets/01e1c1f2-4302-41f0-9608-9505b66d81ce" />



---

## 📌 Business Problem

A retail business wants to understand **who its customers are, what drives their spending, and how to grow revenue and loyalty**. This project answers questions such as:

- Which customer segments generate the most revenue?
- Do subscribers spend more than non-subscribers?
- Are discounts and premium shipping actually increasing spend?
- How loyal is the customer base, and where is the growth opportunity?

---

## 🔄 Project Workflow

| Stage | Tool | What was done |
|---|---|---|
| 1. Data Preparation | Python (pandas) | Cleaned the data and engineered new features |
| 2. Data Analysis | PostgreSQL | Answered 10 business questions with SQL |
| 3. Visualization | Power BI | Built an interactive dashboard |
| 4. Reporting | Report and slide deck | Summarised insights and recommendations |

---

## 🗂️ Dataset

| Detail | Value |
|---|---|
| File | `https://github.com/Anshulpatidar06/Customer-Shopping-Behavior/blob/main/Data/Raw/customer_shopping_behavior.csv` |
| Rows / Columns | 3,900 / 18 |
| Total revenue | $233,081 |
| Includes | demographics, item and category, purchase amount (USD), location, size, color, season, review rating, subscription status, shipping type, discount usage, previous purchases, payment method, purchase frequency |

---

## 🧹 Step 1: Data Preparation (Python)

1. Explored the data with `head()`, `info()`, `describe()` and null checks.
2. **Handled missing values:** filled 37 missing `Review Rating` values with the **median rating of each product category**.
3. **Standardised column names** to snake_case (e.g. `Purchase Amount (USD)` became `purchase_amount`).
4. **Feature engineering:**
   - `age_group`: four quartile-based groups (young, adult, middle-aged, senior) using `pd.qcut`
   - `purchase_frequency_days`: converted text frequencies (Weekly, Monthly, Quarterly, etc.) into number of days
5. **Removed a redundant column:** `promo_code_used` was identical to `discount_applied` in every row, so it was dropped.
6. Exported the cleaned data and **loaded it into PostgreSQL** using SQLAlchemy.

---

## 🗄️ Step 2: SQL Analysis (PostgreSQL)

Ten business questions were answered using aggregations, `CASE` statements, CTEs, subqueries and window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`). All queries are in [`customer_behavior_sql_queries.sql`](https://github.com/Anshulpatidar06/Customer-Shopping-Behavior/blob/main/SQL/SQL%20Analysis.sql).

| # | Business Question | Result |
|---|---|---|
| 1 | Revenue by gender | Male $157,890 • Female $75,191 |
| 2 | Discount users who spent above average | Listed by customer ID |
| 3 | Top 5 products by average rating | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78) |
| 4 | Standard vs Express shipping | $58.46 vs $60.48 average purchase |
| 5 | Subscribers vs non-subscribers | $59.49 vs $59.87 average purchase |
| 6 | Products with the highest discount rate | Hat, Sneakers, Coat, Sweater, Pants (about 47–50%) |
| 7 | New vs returning vs loyal customers | Loyal 3,116 • Returning 701 • New 83 |
| 8 | Top 3 products in each category | Jewelry, Blouse, Pants, Sandals, Jacket and more |
| 9 | Are repeat buyers more likely to subscribe? | 958 of 3,476 repeat buyers subscribed (27.6%) |
| 10 | Revenue by age group | Young $62,143 • Middle-aged $59,197 • Adult $55,978 • Senior $55,763 |

---

## 📈 Step 3: Power BI Dashboard

An interactive dashboard connected to the PostgreSQL database lets stakeholders filter by category, age group, location, gender and subscription status.

📁 File: `https://github.com/Anshulpatidar06/Customer-Shopping-Behavior/blob/main/DashBoard/customer_behavior_dashboard.pbix`

---

## 💡 Key Insights

1. **Revenue by gender follows customer count, not spending.** Men generate about 68% of revenue because they are about 68% of customers (2,652 of 3,900). Revenue per customer is nearly equal: about $59.54 for men and $60.25 for women.
2. **Subscribers do not spend more.** The 1,053 subscribers (27% of customers) average $59.49 per purchase vs $59.87 for non-subscribers, so the subscription isn't changing spending behaviour.
3. **Express shipping adds little.** Express orders average only about $2 (3.5%) more than Standard orders.
4. **Repeat buyers are no more likely to subscribe.** 27.6% of customers with more than 5 previous purchases are subscribed, almost identical to the overall 27%.
5. **The customer base is highly loyal.** 80% of customers are "Loyal" (more than 10 previous purchases), 18% are "Returning", and only 2% are "New". That means very little new-customer acquisition.
6. **Revenue is spread evenly across age groups.** Young customers lead with 26.7% of revenue, and seniors contribute the least at 23.9%.
7. **Discounts are concentrated on a few products.** Hats, Sneakers, Coats and Sweaters are discounted in roughly half of their purchases.
8. **Product ratings are tightly clustered.** The top five products range only from 3.78 to 3.86, so no product stands out sharply on satisfaction.

> Spending per purchase is remarkably consistent across every segment (about $59 to $60). Growth is therefore more likely to come from **more customers and more frequent purchases** than from any single segment spending more.

---

## ✅ Business Recommendations

1. **Redesign the subscription program.** Subscribers spend no more than non-subscribers, so the current perks aren't driving value. Introduce stronger benefits such as free express shipping or early access, and track whether subscriber spend increases.
2. **Focus acquisition on women and new customers.** Women spend as much per purchase as men but are only about a third of customers, and new customers make up just 2% of the base. Targeted marketing to these groups is the clearest growth opportunity.
3. **Review discount strategy.** Hats, Sneakers, Coats and Sweaters are discounted about half the time. Test reducing discount frequency on these items and compare sales and margin before and after.
4. **Protect and reward the loyal base.** With 80% of customers loyal, a rewards program and personalised offers help defend the main revenue source.
5. **Position express shipping as a convenience, not a revenue driver.** The spend difference is small, so bundle it into subscriber perks instead of promoting it for upselling.
6. **Run a campaign for senior customers.** They contribute the least revenue, so a targeted offer could lift this group.

> ⚠️ This is observational data, so findings show association, not proof of cause.

---

## 🛠️ Tech Stack

- 🐍 **Python:** pandas, NumPy
- 📓 **Jupyter Notebook**
- 🐘 **PostgreSQL** and pgAdmin
- 🔗 **SQLAlchemy** and psycopg2
- 📊 **Power BI**
- 🎞️ Written report and presentation deck

---

## 📁 Repository Structure

```
├── Data/
│   ├── Raw/                               # original dataset
│   └── Processed/                         # cleaned dataset
├── images/
│   └── dashboard.png                      # dashboard screenshot
├── Dataset_Analysis.ipynb                 # cleaning and feature engineering
├── customer_behavior_sql_queries.sql      # SQL analysis
├── customer_behavior_dashboard.pbix       # Power BI dashboard
├── Project_Report.pdf                     # findings and recommendations
├── Presentation.pdf                       # slide deck
└── README.md
```

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. **Install the requirements**
   ```bash
   pip install pandas numpy sqlalchemy psycopg2-binary
   ```
3. **Run `Dataset_Analysis.ipynb`** to clean the data and load it into PostgreSQL. First create a database named `customer_behavior` and add your own credentials in the connection step.
4. **Run the queries** in `customer_behavior_sql_queries.sql` using pgAdmin.
5. **Open the `.pbix` file** in Power BI Desktop and connect it to your database.

---

## 👨‍💻 About the Author

Hi, I'm **Anshul Patidar**, an aspiring Data Analyst passionate about turning data into business decisions with Python, SQL and Power BI.

🔗 LinkedIn: [https://www.linkedin.com/in/anshulpatidar06/]
🔗 GitHub: [https://github.com/Anshulpatidar06]

⭐ If you found this project useful, feel free to star the repo!
