# Supply Chain Business Optimization Dashboard

### Dashboard Link : https://app.powerbi.com/groups/me/reports/edf311d8-8c18-4424-9b00-3f855cd60dbc/e8d1c85edeb548cebb62?experience=power-bi

## Problem Statement

This dashboard helps supply chain managers, inventory planners, business analysts, and decision-makers monitor the overall performance of supply chain operations by analyzing key business metrics such as profit, loss, product demand, inventory availability, and supply shortages. It provides valuable insights into operational efficiency, allowing organizations to identify performance gaps and optimize inventory management strategies.

The dashboard combines multiple operational KPIs into a centralized interactive report, enabling users to evaluate supply chain performance from different business perspectives. Through dynamic visualizations and KPI cards, users can compare demand with product availability, measure financial performance, monitor daily operational losses, and identify supply shortages that impact business operations.

By continuously monitoring inventory availability, daily demand, profitability, and supply shortages, businesses can make informed decisions regarding inventory replenishment, demand forecasting, procurement planning, and operational improvements. The dashboard supports proactive decision-making and helps organizations improve resource utilization while minimizing losses and maximizing overall business performance.

---

## Steps Followed

* Step 1 : Connected Power BI Desktop to the MySQL database and imported the required supply chain dataset for analysis.

* Step 2 : Opened Power Query Editor to inspect the imported dataset by verifying column names, data types, data quality, and overall consistency before building the report.

* Step 3 : It was observed that the dataset contains information related to supply chain operations including product demand, inventory availability, profit, loss, supply shortages, and other operational business metrics.

* Step 4 : Required data type conversions were performed to ensure numerical, categorical, and date fields were properly recognized by Power BI.

* Step 5 : Data preprocessing and cleaning were carried out by handling missing values, correcting inconsistencies, and preparing the dataset for reporting.

* Step 6 : After completing all necessary transformations, the cleaned dataset was loaded into Power BI Desktop.

* Step 7 : A custom report theme with a modern dark background and purple accent colors was designed to provide a visually appealing and professional dashboard experience.

* Step 8 : Required relationships between the imported tables were verified within the data model to ensure accurate filtering and aggregation across report visuals.

* Step 9 : Built-in aggregation functions such as **Sum**, **Average**, and **Count** were used to calculate important business metrics without creating unnecessary calculated measures.

* Step 10 : Multiple KPI card visuals were added to display key business metrics including:

  (a) Total Profit

  (b) Total Loss

  (c) Average Daily Loss

  (d) Average Demand per Day

  (e) Average Availability per Day

  (f) Total Supply Shortage

* Step 11 : Appropriate visual-level formatting, labels, titles, and number formatting were applied to improve dashboard readability and user experience.

* Step 12 : Card visuals were designed using custom backgrounds, rounded corners, and consistent typography to maintain a professional appearance throughout the report.

* Step 13 : Interactive report pages were created to present financial performance metrics separately from operational supply chain metrics, improving report organization and navigation.

* Step 14 : Dynamic filtering and cross-interaction between visuals were configured to ensure that report elements respond appropriately during user interaction.

* Step 15 : Consistent spacing, alignment, color themes, icons, and branding elements were applied across all report pages to maintain a clean and modern dashboard layout.

* Step 16 : Business metrics were validated to ensure accurate representation of operational performance before publishing the report.

* Step 17 : Final formatting adjustments, dashboard optimization, and visual enhancements were completed to improve usability and presentation quality.

* Step 18 : The completed dashboard was published to Power BI Service, allowing users to securely access, interact with, and share the report online.* **Step 19 :** Several analytical visuals were created using Power BI's built-in aggregation functions and formatting options to calculate and compare key supply chain business metrics used throughout the dashboard.

The following analyses were performed for the same,

---

## Total Profit

A KPI card was created by applying the **Sum** aggregation on the **Profit** field to calculate the overall profit generated from supply chain operations.

This KPI provides a quick overview of the total profit earned during the selected reporting period.

---

## Total Loss

A KPI card was designed by applying the **Sum** aggregation on the **Loss** field to display the cumulative business loss.

This visual helps users monitor financial losses and evaluate operational performance.

---

## Average Daily Loss

A KPI card was created by applying the **Average** aggregation on the **Daily Loss** field to determine the average loss incurred per day.

This metric enables businesses to monitor operational efficiency and identify opportunities for reducing losses.

---

## Average Demand per Day

A KPI card was designed using the **Average** aggregation on the **Demand** field to calculate the average daily product demand.

This KPI helps businesses understand customer demand patterns and supports inventory planning.

---

## Average Availability per Day

A KPI card was created by applying the **Average** aggregation on the **Availability** field to measure the average daily inventory availability.

This analysis assists businesses in evaluating stock availability and maintaining an efficient supply chain.

---

## Total Supply Shortage

A KPI card was designed by applying the **Sum** aggregation on the **Supply Shortage** field to calculate the total inventory shortage.

This metric highlights the overall supply gap and helps organizations identify areas requiring inventory replenishment.

---

* **Step 20 :** The dashboard was designed using a modern dark theme with purple accent colors to create a clean and professional business intelligence report.

Consistent fonts, rounded KPI cards, icons, spacing, alignment, and branding elements were applied throughout the dashboard to improve readability and enhance the overall user experience.

The report contains two interactive dashboard pages:

(a) Financial Performance Dashboard

(b) Supply Chain Operations Dashboard

Each report page focuses on a different business objective while maintaining consistent design, navigation, and visual appearance.

---

* **Step 21 :** After completing dashboard development, formatting, testing, and validation, the report was published to **Power BI Service**, allowing users to securely access and interact with the dashboard online.

# Snapshot of Dashboard (Power BI Service)

![Power BI Service Dashboard](YOUR_POWERBI_SERVICE_IMAGE_LINK)

---

# Report Snapshot (Power BI Desktop)

### Financial Performance Dashboard

![Dashboard 1](YOUR_GITHUB_IMAGE_LINK_1)

---

### Supply Chain Operations Dashboard

![Dashboard 2](YOUR_GITHUB_IMAGE_LINK_2)

# Insights

A two-page interactive supply chain analytics report was created on Power BI Desktop and was later published to Power BI Service.

Following inferences can be drawn from the dashboard;

---

### [1] Overall Supply Chain Performance

* Total Profit = **301K**

* Total Loss = **8M**

* Average Daily Loss = **2.97K**

* Average Demand per Day = **48.65**

* Average Availability per Day = **24.70**

* Total Supply Shortage = **61K**

These KPIs provide a quick overview of the organization's financial and operational performance and automatically update whenever report filters or slicers are applied.

---

### [2] Financial Performance Analysis

The dashboard provides valuable insights into the financial health of the supply chain by monitoring both profit and loss.

* The business generated an overall profit of **301K**.

* Total recorded loss reached **8M**, indicating significant operational costs or inefficiencies.

* The Average Daily Loss of **2.97K** enables decision-makers to monitor daily business performance and identify opportunities for cost optimization.

Monitoring these financial indicators helps businesses evaluate operational efficiency and improve profitability.

---

### [3] Demand Analysis

The dashboard measures customer demand by analyzing the average daily demand for products.

* Average Demand per Day is **48.65** units.

* This metric provides valuable information for demand forecasting and inventory planning.

* Understanding customer demand helps businesses maintain optimal stock levels while minimizing inventory-related costs.

---

### [4] Inventory Availability Analysis

Inventory availability is one of the key operational indicators within the dashboard.

* Average Availability per Day is **24.70** units.

* Comparing inventory availability with customer demand allows businesses to evaluate whether current stock levels are sufficient to meet operational requirements.

* Maintaining adequate inventory availability helps reduce order delays and improve customer satisfaction.

---

### [5] Supply Shortage Analysis

The dashboard monitors supply shortages to identify inventory gaps that may impact business operations.

* Total Supply Shortage recorded is **61K** units.

* Supply shortages may indicate inventory imbalances, procurement delays, or increased customer demand.

* Monitoring shortages enables organizations to improve replenishment planning and inventory management.

---

### [6] Operational Performance

The dashboard combines financial and operational KPIs into a centralized reporting solution.

Business users can simultaneously monitor:

* Profit

* Loss

* Daily Operational Loss

* Product Demand

* Inventory Availability

* Supply Shortage

This integrated view supports faster and more informed business decisions.

---

### [7] Dashboard Design & User Experience

The report was designed using a modern dark theme with purple accent colors to provide a clean and professional business intelligence experience.

The dashboard includes:

* KPI Cards

* Interactive Report Pages

* Professional Branding

* Consistent Layout Design

* Modern Visual Formatting

These design elements improve readability while providing an intuitive reporting experience.

---

### [8] Interactive Dashboard Features

The report includes multiple interactive business intelligence features including:

* Interactive KPI Cards

* Dynamic Visual Filtering

* Cross-Filtering Between Visuals

* Multi-Page Report Navigation

* Professional Dashboard Theme

These features allow users to explore business performance efficiently while maintaining a consistent analytical experience.

---

### [9] Business Outcome

Using this dashboard, business users can:

* Monitor overall financial performance.

* Track operational losses.

* Compare customer demand with inventory availability.

* Identify supply shortages affecting business operations.

* Improve inventory planning and replenishment strategies.

* Support demand forecasting using operational KPIs.

* Monitor daily business performance through interactive reports.

* Make informed decisions using data-driven business intelligence.

Overall, this dashboard provides a comprehensive supply chain business intelligence solution that enables managers, analysts, and decision-makers to monitor financial performance, evaluate inventory efficiency, optimize supply chain operations, and support strategic business planning through interactive visualizations and actionable insights.
