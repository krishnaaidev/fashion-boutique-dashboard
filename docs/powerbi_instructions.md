
---

## 4. Build the Three Core Charts

### 🔹 Bar Chart – Sales by Category

1. Click the **Stacked Bar Chart** icon in the Visualizations pane.
2. Drag `category` to **Axis**.
3. Drag `Total Sales` (or `Net Sales`) to **Values**.
4. Sort descending: click the three dots (…) on the top right of the visual → **Sort by** → `Total Sales` → **Descending**.
5. Optional: enable **Data labels** (Format pane → Data labels → On).

### 🔹 Pie Chart – Sales by Brand

1. Click the **Pie Chart** icon.
2. Drag `brand` to **Legend**.
3. Drag `Total Sales` to **Values**.
4. Format: turn on **Detail labels** (Format → Detail labels → On → select **Percentage of total**).
5. Adjust colors if desired (Format → Data colors).

### 🔹 Line Chart – Monthly Sales Trend

1. Click the **Line Chart** icon.
2. Drag `purchase_date` (or `Calendar[Date]`) to **Axis**.
   - By default, Power BI may show a date hierarchy (Year > Quarter > Month). To get a clean month‑only axis:
     - Right‑click the date field on the Axis → **Date Hierarchy** → **Month**.
     - Or, in the Axis field, click the down arrow next to the field and uncheck **Date Hierarchy** – then select the date field as a simple date.
3. Drag `Total Sales` to **Values**.
4. For a smoother line, go to Format → **Lines** → adjust stroke width.

---

## 5. Add Interactivity (Slicers & Filters)

### Date Range Slicer

1. Click the **Slicer** visual.
2. Drag `purchase_date` (or `Calendar[Date]`) to the **Field**.
3. In the slicer settings (top right of the slicer visual), change the style to **Between** (range slider).
4. Resize the slicer so it spans the top of the dashboard.

### Filter Out Returns (Optional)

1. In the **Filters** pane (to the right of the canvas), drag `is_returned` to **Filters on this page**.
2. Select **False** to exclude returned transactions from all visuals.

> *Cross‑highlighting is enabled by default in Power BI. Click on any bar in the bar chart – the pie chart and line chart will automatically filter to that category.*

---

## 6. Design the Dashboard Layout

1. **Arrange visuals** on the canvas:
   - **Top row:** Place the **Date Slicer** (full width).
   - **Middle row, left:** **Bar chart** (width ~40%).
   - **Middle row, right:** **Pie chart** (width ~40%).
   - **Bottom row:** **Line chart** (full width).

2. **Add a Title**:
   - Click **Insert** → **Text box**.
   - Type: `Fashion Boutique Sales Dashboard`
   - Format font (size 24, bold, center alignment).

3. **Optional enhancements**:
   - Add a **Shapes** background for visual separation.
   - Use **Buttons** to reset filters or navigate between pages.
   - Add **Tooltips** to the bar chart showing `Transactions` or `Avg Price`.

---

## 7. Validate the Dashboard

Check the following:
- The date slicer correctly filters all three visuals.
- Clicking on a bar in the bar chart highlights the corresponding brand slice in the pie chart and the monthly trend.
- The line chart shows a clear monthly pattern (e.g., August peak).
- No errors appear in the visuals.

---

## 8. Publish & Share

### Save Locally
- `Ctrl + S` and save the file as `FashionBoutique_Dashboard.pbix`.

### Publish to Power BI Service (Optional)
1. Click **Publish** (top right).
2. Sign in to your Power BI account.
3. Choose a workspace (e.g., “My Workspace”).
4. Once published, open the report in the Power BI service.
5. Click **Share** and copy the link to include in your deliverables.

### Share via OneDrive/Google Drive
- Upload the `.pbix` file to a cloud drive and share the link with view or download permissions.

---

## 9. Write the Visual Summary

Add a **text box** on the dashboard page (or as a separate page) with insights like:

> **Key Insights:**  
> - Outerwear is the top category, contributing 28% of total sales.  
> - Zara is the leading brand (28% market share).  
> - Sales peak in August ($110K) due to end‑of‑summer discounts.  
> - January has the lowest sales – an opportunity for a “New Year” campaign.

This completes the visual storytelling requirement.

---

## Troubleshooting Common Issues

| Problem | Solution |
|---------|----------|
| Line chart shows only one year/hierarchy | Right‑click the date axis → **Date Hierarchy** → **Month** and remove Year/Quarter. |
| Pie chart labels overlap | Increase the visual size or turn on **Legend** instead of detail labels. |
| Cross‑highlighting not working | Go to **Format** → **Edit interactions** and ensure all visuals have the filter icon enabled. |
| Date slicer doesn’t filter line chart | Check that the relationship between `Calendar` and the sales table is correctly set. |

---

**Now you are ready to master visual storytelling with Power BI!**