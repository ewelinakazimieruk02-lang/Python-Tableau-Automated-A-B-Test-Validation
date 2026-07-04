# ⚙️ The Statistical Engine

Full-Stack A/B Test Validation: SQL, Python & Tableau

👉 **[View the Live Interactive Dashboard on Tableau Public](https://public.tableau.com/views/ABAdditionalObservations/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

## I. Introduction

This project bridges the gap between data engineering, data science, and business intelligence by building an automated, scalable pipeline for A/B test evaluation. Moving away from manual, web-based statistical calculators, the goal is to extract experimental data directly from a cloud database, process it programmatically using Python, and deploy the results into a custom Tableau dashboard. It provides product and marketing teams with an immediate, visual answer to the most critical testing question: *Is this conversion lift real, or just statistical noise?*

## II. Project Details

The workflow is divided into three interconnected stages: data extraction, statistical computation, and visual reporting. First, inside a Google Colab environment, a direct API connection is established with **Google BigQuery**. A complex **SQL** query—utilizing Common Table Expressions (CTEs), multi-table joins, and UNIONs—is executed directly within the Python script to aggregate raw session and event data. 

Once this data is pulled and pivoted inside a Pandas DataFrame, the statistical engine takes over. Python calculates the statistical significance of the differences between the control and variant groups across multiple core metrics (e.g., adding payment info, beginning checkout, and creating accounts) using Two-Sided Z-Tests. Finally, the computed statistical flags are exported and flow into **Tableau Public**. Here, a simple and functional dashboard displays the raw conversion rates and uses basic conditional formatting to clearly highlight which metric shifts actually carry statistical weight.

## III. Challenges and Highlights

The absolute highlight of this project is the **seamless, end-to-end data pipeline**. By writing and executing the SQL extraction query directly inside the Python environment via the Google Cloud API, the project completely eliminates manual CSV downloads and creates a fully automated flow from the data warehouse to the statistical engine. 

Another major highlight is the **dynamic scalability of the Python architecture**. A strict constraint was avoiding manually typing fixed metric names directly into the code. By utilizing programmatic dictionaries and loops, the code is designed to automatically ingest and calculate significance for *any* number of KPIs. The Tableau dashboard then successfully translates these deep Python calculations (like p-values and Z-statistics) into a straightforward summary table, ensuring full transparency for non-technical stakeholders.

## IV. Technologies Used

* **SQL (Google BigQuery API)** - cloud data extraction and complex data aggregation using CTEs directly embedded in Python
* **Python (SciPy, Statsmodels, Pandas)** - executing programmatic loops, calculating statistical significance (Proportion Z-Tests), and dynamic DataFrame pivoting
* **Tableau Public** - building a clear, functional summary table with basic filtering and conditional formatting
