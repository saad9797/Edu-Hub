
# **AI-Powered Analytics Dashboard for Learning Management System (LMS)**

This project builds an end-to-end analytics pipeline for a Learning Management System (LMS). It integrates heterogeneous data sources, loads them into a PostgreSQL data warehouse (Star Schema), generates insights through Power BI dashboards, and enables AI-powered SQL query generation using the Google Gemini API.

---

## **📌 Project Overview**

The system processes LMS data including payments, feedback, program information, and academic records.
Using Python-based ETL pipelines, a clean analytics-ready warehouse is created on PostgreSQL (Neon Cloud).
Power BI visualizations provide KPIs, while a RAG-based interface allows natural-language SQL generation.

This project was implemented entirely in Google Colab.

---

## **🎯 Key Objectives**

* Build a normalized star schema for fast and efficient analytics.
* Automate extraction, cleaning, transformation, and loading (ETL) from CSV, Excel, and XML files.
* Perform comprehensive data validation and quality checks.
* Generate dashboards and KPIs in Power BI.
* Use the Gemini API to convert natural language prompts into SQL queries using RAG.

---

## **🛠 Tools & Technologies**

**Database:** PostgreSQL (Neon), MongoDB
**ETL:** Python (Pandas, NumPy, SQLAlchemy)
**Visualization:** Power BI, Plotly
**AI Querying:** Google Gemini API
**Data Formats:** CSV, XLSX, XML
**Environment:** Google Colab

---

## **🏗 System Architecture**

1. **Data Ingestion:**
   Files from multiple formats are uploaded and extracted in Colab.

2. **Data Cleaning:**

   * Standardized column names
   * Type conversions
   * Filling missing values
   * Duplicate removal

3. **Transformation:**
   Data structures mapped to the warehouse design; all files converted to CSV for consistent loading.

4. **Data Warehouse:**
   Loaded into the `analytics` schema on PostgreSQL using SQLAlchemy.

5. **Visualization Layer:**
   Power BI used to create dashboards including revenue, feedback, and participation metrics.

6. **AI Query Layer:**
   Gemini API converts natural language into SQL queries using schema-aware RAG.

---

## **⭐ Star Schema Design**

**Schema:** `analytics`

### **Dimension Tables**

* `dim_student(student_id, name, email, class_year, password)`
* `dim_instructor(instructor_id, name, email, department_id, password)`
* `dim_course(course_id, course_name, course_code)`
* `dim_department(department_id, name, head_of_department)`
* `dim_program(program_name, semester_fee, lab_fee, library_fee, admission_fee, misc_fee, total_fee)`

### **Fact Tables**

* `fact_payments(transaction_id, student_rollno, amount_paid, payment_date, payment_method, semester, status, receipt_no, program_name, course_id)`
* `fact_feedback(feedback_id, course_id, instructor_id, rating, comments, difficulty_level, attendance, term, program_name)`

---

## **📊 Power BI Dashboards**

The following KPIs and visualizations are included:

* Total revenue by program
* Revenue distribution by payment method
* Payment status and student participation
* Monthly revenue trend
* Average feedback rating
* Revenue and feedback KPIs

---

## **🤖 AI Query Interface (RAG + Gemini)**

The system enables natural language querying such as:

*"Show me the top 5 programs by revenue."*
*"What is the average feedback rating?"*

Gemini generates SQL automatically based on stored schema context.

---

## **📝 Sample SQL Queries**

**Top 5 Programs by Revenue**

```sql
SELECT program_name, SUM(amount_paid) AS total_revenue
FROM analytics.fact_payments
GROUP BY program_name
ORDER BY total_revenue DESC
LIMIT 5;
```

**Monthly Revenue Trend**

```sql
SELECT DATE_TRUNC('month', payment_date) AS month, SUM(amount_paid) AS total
FROM analytics.fact_payments
GROUP BY month
ORDER BY month;
```

**Average Payment per Student**

```sql
SELECT student_rollno, ROUND(AVG(amount_paid)::numeric, 2) AS avg_payment
FROM analytics.fact_payments
GROUP BY student_rollno;
```

---

## **📈 Key KPIs**

| KPI                       | Metric         |
| ------------------------- | -------------- |
| ⭐ Average Feedback Rating | **3.82**       |
| 💰 Total Revenue          | **4.3M PKR**   |
| 👩‍🎓 Paying Students     | **19**         |
| 💵 Avg Payment            | **87,700 PKR** |

---

## **🔍 Results & Insights**

* Successfully integrated heterogeneous data into a unified warehouse.
* Power BI revealed program-level revenue and performance trends.
* RAG-based SQL interface enabled intuitive, conversational analytics.
* Star Schema improved query performance and data retrieval efficiency.

---

## **🚀 Future Enhancements**

* Real-time ingestion from actual LMS platforms
* Predictive analytics (dropout risk, performance forecasting)
* Embedding-based RAG improvements
* Deployment using Streamlit or FastAPI for interactive querying

---

## **📚 References**

* PostgreSQL Documentation
* Google Gemini API Docs
* Power BI Modeling Guides
* Pandas, NumPy, SQLAlchemy
