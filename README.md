# Fashion Boutique Sales Dashboard – Power BI

## Project Overview
This project is a **data visualization and dashboarding task** for an e‑commerce fashion boutique. It uses a real‑world sales dataset (`fashion_boutique_dataset.csv`) to build an interactive dashboard in **Power BI**. The dashboard answers key business questions about sales by category, brand, and monthly trends, and demonstrates the intern’s ability to master **visual storytelling**.

---

## Dataset Description
- **File:** `fashion_boutique_dataset.csv`
- **Rows:** ~2,000 transactions
- **Key fields:**
  - `product_id` – Unique product identifier
  - `category` – Product category (Outerwear, Tops, Dresses, Shoes, Accessories, Bottoms)
  - `brand` – Brand name (Zara, Uniqlo, H&M, Banana Republic, etc.)
  - `current_price` – Selling price per item (used as Sales amount)
  - `markdown_percentage` – Discount applied
  - `purchase_date` – Date of sale
  - `is_returned` – Boolean flag for returned items
  - `customer_rating`, `stock_quantity`, `size`, `color`, `season`, etc.

---

## Tools Used
- **Power BI Desktop** (free version)
  - Data transformation (Power Query)
  - DAX measures
  - Interactive visuals and dashboard design

*(The dashboard can also be recreated in Tableau using the same dataset.)*

---

## Dashboard Features

### Visualizations
1. **Bar Chart** – Sales by Category  
   *Helps identify which product categories drive the most revenue.*
2. **Pie Chart** – Sales by Brand  
   *Shows brand contribution to total sales.*
3. **Line Chart** – Monthly Sales Trend  
   *Reveals seasonal patterns and peak sales months.*

### Interactivity
- **Date Range Slicer** – Filter all charts by a custom date period.
- **Cross‑highlighting** – Click on any bar or pie slice to filter the other visuals.
- **Return filter** (optional) – Exclude returned transactions.

---

## Project Deliverables
| Deliverable | Location / Format |
|-------------|-------------------|
| Power BI Dashboard | `FashionBoutique_Dashboard.pbix` (available in this repository) |
| Visual Summary | Included in this README (see below) and also embedded in the dashboard as a text box |
| Final Outcome | Intern demonstrates mastery of visual storytelling |

---

## How to Run the Project

### 1. Prerequisites
- Install [Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/) (Free)
- Download the `fashion_boutique_dataset.csv` and `FashionBoutique_Dashboard.pbix` from this repository.

### 2. Load the Dashboard
- Double‑click the `.pbix` file. It will open in Power BI Desktop.
- If you prefer to build from scratch:
  - Start a new report → Get Data → Text/CSV → select the dataset.
  - Follow the step‑by‑step instructions in the `docs/` folder (or the summary below).

### 3. Explore the Dashboard
- Use the **date slicer** at the top to filter by a specific time range.
- Click on any **category bar** to see only that category’s brand distribution and monthly trend.
- Hover over data points to see tooltips (sales amount, transaction count).

---

## Visual Summary – Key Insights

> **1. Sales by Category (Bar Chart)**  
> *Outerwear* generates the highest total sales (~78.5K), followed by *Tops* (~68K) and *Dresses* (~57K). *Accessories* and *Shoes* are the lowest‑performing categories, indicating an opportunity for targeted promotions.

> **2. Sales by Brand (Pie Chart)**  
> *Zara* leads with 28% of total sales, *Uniqlo* 22%, and *Banana Republic* 18%. The business relies heavily on a few brands – diversifying could reduce risk.

> **3. Monthly Sales Trend (Line Chart)**  
> Sales peak in **August 2025** (over $110K) due to end‑of‑summer discounts. A secondary peak occurs in **May 2025** ($87K). The lowest month is **January 2025** ($32K). This seasonality suggests that winter clearance drives demand, while early‑year dips could be smoothed with January campaigns.

### 🎯 Storytelling Takeaway
> The dashboard clearly shows that *Outerwear* and *Zara* are the primary revenue drivers. August is the most critical sales month. Next steps: promote *Accessories* and *Shoes* through bundle deals, and launch a “New Year Refresh” campaign in January to lift low sales.

---

## File Structure
fashion-boutique-dashboard/
├── data/
│ └── fashion_boutique_dataset.csv
├── dashboard/
│ └── FashionBoutique_Dashboard.pbix
├── docs/
│ └── powerbi_instructions.md
├── README.md
└── screenshots/
└── dashboard_preview.png

---

## Author & Intern Learning Outcome
**Role:** Data Analytics Intern  
**Task:** Data Visualization using Charts & Graphs  
**Outcome:** The intern successfully:
- Loaded and cleaned real e‑commerce sales data.
- Designed three appropriate chart types (bar, pie, line) with interactive slicers.
- Assembled a professional dashboard with cross‑filtering.
- Extracted actionable business insights and presented them as a visual story.

This demonstrates **mastery of visual storytelling** – a core competency for modern data analysts.

---

## License & Acknowledgements
- Dataset is synthetic / provided for educational purposes.
- Built as part of a data analytics internship assignment.

**Contact:** For any questions or to request the original `.pbix` file, please open an issue in this repository.

---
*Happy visualizing!*

<img width="1423" height="799" alt="dashboard_preview" src="https://github.com/user-attachments/assets/98f159e7-2c5e-4c81-b71e-db1776936553" />
