# Credit-Card-Financial-Dashboard
Credit Card Transaction &amp; Customer Report Dashboards (Power BI)
# 💳 Credit Card Transaction & Customer Dashboards (Power BI)

Two interactive Power BI dashboards:

1. **Credit Card Transaction Report:** revenue, interest and transactions by quarter, card category, spending type and payment method.
2. **Credit Card Customer Report:** revenue by gender, age, income, education, state, marital status and dependents.

## 📌 Project Objective
To develop a comprehensive credit card weekly dashboard that provides real-time insights into key performance metrics and trends, enabling stakeholders to monitor and analyze credit card operations effectively.

## 🗄️ Import Data into SQL Database
1. **Prepare CSV files:** `credit_card.csv` (card and transaction data) and `customer.csv` (customer data), with one header row each.
2. **Create tables in SQL:** create the `ccdb` database with the `cc_detail` and `cust_detail` tables.
3. **Import CSV files into SQL:** load the files with `\copy` and check the row counts.

The full script is in [`credit_card.sql`](credit_card.sql) (PostgreSQL).

## 📊 Dashboard Preview

### Transaction Report
![Credit Card Transaction Report] <img width="1268" height="613" alt="Screenshot 2026-12-17 131323.png" src="Screenshot 2026-12-17 131323.png" />

### Customer Report
![Credit Card Customer Report] <img width="1268" height="613" alt="Screenshot 2026-12-17 131212.png" src="Screenshot 2026-12-17 131212.png" />

## 🔑 Key Metrics
| Metric | Value |
|---|---|
| Total Revenue | 56.5M |
| Total Interest Earned | 8.0M |
| Total Transaction Amount | 45.5M |
| Total Transaction Count | 667K |
| Total Customer Income | 588M |
| Customer Satisfaction Score (CSS) | 3.19 |

## 💡 Key Insights
- **Card category:** Blue cards generate about 83% of revenue. Blue and Silver together generate about 93%.
- **Gender:** Male customers contribute 31M and female customers 26M.
- **Payment method:** Swipe leads (36M), followed by Chip (17M) and Online (4M).
- **Customer job:** Businessmen are the top segment (17.7M).
- **Spending type:** Bills are the largest expense category (14M).
- **Age group:** Customers aged 40–50 bring in the most revenue (about 25M).
- **Education:** Graduates are the largest education segment (23M).
- **Geography:** TX, NY and CA are the leading states.
- **Quarterly trend:** Revenue was highest in Q4 (14.5M).

## 🎛️ Filters
Quarter, week start date, gender, card category, income group and payment method (availability varies by page).

## 🛠️ Tools Used
- **PostgreSQL** for data storage
- **Power BI** for data modelling and visualisation
- **DAX** for calculated measures and summaries

## 🚀 How to Use
1. Clone or download this repository.
2. View the dashboard screenshots in the `images` folder.

## 👤 Author
**Pranav Said** – <a href="https://linkedin.com/in/pranav-said-74a101286">LinkedIn</a> | <a href="https://github.com/pranavsaid34-bot">GitHub</a>
