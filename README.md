# Fast-Food Gross Profitability Analysis  
### “Cash is a fact, profit is an opinion.”

---

## 🧩 Project Summary

This project was developed to answer a real business question raised by the owner of a small fast-food restaurant:

> “Why am I not achieving the average gross profitability KPI I initially planned?”

To address this, an Excel model was created with four main sheets — COSTS, MENU, CASH, and SCENARIOS — following the client’s instructions:

simple, clear, without advanced formulas, and easy to update manually.

The analysis integrates real costs, selling prices, gross margins, raw-material purchases, and cash-flow behavior.

---

# 📁 File Structure (4 Sheets)

---

# 1️⃣ COSTS — Raw Material Cost Breakdown

The COSTS sheet contains a detailed breakdown of all raw materials used in each restaurant product.  
The yellow-highlighted cells represent:

- Cost per gram / Cost per unit  
- Cost factor (specifically for potatoes, the most volatile input)

Following the client’s request for simplicity, this sheet uses only basic operations: addition, multiplication, division, and averages.

### 🔍 Potatoes: The Key Volatile Input  
Potatoes are the restaurant’s most cost-volatile raw material. Additionally:

- They are peeled before frying, generating weight loss.  
- They lose even more weight during frying.

The cost factor represents how many fried grams are obtained from a 47,000-gram gross package.

**Formula:**  
(TOTAL GROSS GRAMS × FRIED GRAMS) / GROSS GRAMS

---

# 2️⃣ MENU — Product-Level Gross Profitability

The MENU sheet contains all relevant information per product:

- TOTAL COST, calculated using cost values taken directly from the COSTS sheet  
- Selling price  
- Gross margin  
- Gross profitability  

Consistent color coding improves readability.

A summary box shows:

- Average gross profitability by category (salchipapas, extras, drinks, etc.)  
- Overall average gross profitability, the main KPI the client aimed to analyze

As requested, all calculations are basic (sums, divisions, multiplications).

---

# 3️⃣ CASH — Monthly Cash Profitability

The CASH sheet consists of:

### 1. A formatted table with:
- MONTH  
- SALES REVENUE  
- RAW MATERIAL PURCHASES  
- GROSS CASH  
- GROSS MARGIN CASH  

The emphasis on cash reflects the client’s interest in understanding how much money remains after purchasing raw materials.

### 2. A chart including:
- Sales displayed as bars  
- Gross Margin Cash displayed as a line with its own scale  

### 3. A summary box including:
- KPI GROSS PROFITABILITY (from the MENU sheet)  
- AVERAGE GROSS MARGIN CASH (from the CASH table)  
- NON-COMPLIANCE: the difference between the two KPIs  

Conditional formatting highlights this value in red when it is negative.

---

# 4️⃣ SCENARIOS — Potato Cost Range

This sheet displays a table of historical potato prices:

- Sorted from lowest to highest  
- Labeled POTATO COST RANGE

Although only one variable is included, the table format maintains visual consistency with the CASH sheet.  
The client preferred to update the active price manually in the COSTS sheet.

---

# 🧾 Observations, Conclusions, and Recommendations

(Exact translation of the client's original text)

After a detailed analysis of the Excel document, the following observations are made:

The cost of lost raw material was not incorporated (because it is confidential information), meaning potatoes and sausages that are fried but not sold, or products that expire and cannot be used. Given that the costs are sufficiently detailed, it is recommended to calculate the real value of these losses.

The total raw material purchases include values that are not strictly raw material, such as transportation, stationery, cleaning supplies, etc. Although these amounts are not very significant, it is recommended to calculate them separately.

Since the Excel document explicitly displays raw material costs, calculating the two values mentioned above is essential to explaining part of the difference between the calculated KPI and the actual observed KPI.

The average profitability calculated both by product category and the overall average is assumed to be a simple average, which is not accurate in reality because each product has a different weight in total sales and also has a different profitability.

It is recommended to maintain clarity regarding the difference between the calculated cost of a product and the working capital required to acquire the raw material, given that much of it cannot be purchased in individual units but rather in full packages. Therefore, inventory will always exist, and its levels vary from month to month. It is optimal to define inventory levels that allow the restaurant to operate normally and anticipate increases in required quantities. In other words, part of the cash will always remain “trapped” in inventory.

Incorporating the above points into the analysis of this business case provides the answer to the client’s question about the difference between the calculated KPI and the actual observed KPI.

As a final point, it is recommended that the client implement a billing or invoicing system when possible, as it would provide multiple advantages. For example, the ability to build databases that gather information on customers, whether consumption occurs on-site or through delivery, which products are most in demand, peak sales days and hours, etc. Making decisions based on data is an invaluable advantage.

---

# 🛠 Technologies Used

- Microsoft Excel  
- Basic formulas (SUM, DIVISION, MULTIPLICATION, AVERAGE)  
- Simple tables and charts  

---

# 📂 How to Use This Project

1. Open the Excel file.  
2. Review the COSTS sheet.  
3. Check product gross profitability in MENU.  
4. Review monthly cash profitability in CASH.  
5. Consult price variations in SCENARIOS.  

**Note:** All values not generated by formulas can be updated manually, except those in the CASH sheet, which rely on automatic calculations based on sales and purchase data.

---

# 👤 Author

**Andrés Mauricio Ruiz Anturi**  
Finance Specialist and Data Analyst  
