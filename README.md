# 🏥 Telangana Healthcare Claims Analytics — End-to-End Replication Guide

> A complete, step-by-step guide to rebuild the **CV_Project.pbix** Power BI dashboard from the raw **Claims Data master.xlsx** dataset.

---

## 📋 Table of Contents

- [Introduction](#-introduction)
- [Prerequisites](#-prerequisites)
- [Phase 1: Data Ingestion & Transformation (Power Query)](#-phase-1-data-ingestion--transformation-power-query)
- [Phase 2: Data Modeling](#-phase-2-data-modeling)
- [Phase 3: DAX Measures Creation](#-phase-3-dax-measures-creation)
- [Phase 4: Dashboard Layout & Visualization](#-phase-4-dashboard-layout--visualization)
- [Final Verification](#-final-verification)

---

## 📖 Introduction

Welcome to the User Documentation Guide for the **Telangana Healthcare Claims Analytics** project. This guide is designed to help a completely new user replicate the final output (`CV_Project.pbix`) from scratch using the raw dataset (`Claims Data master.xlsx`).

This project directly addresses the client problem statement (`Final Assignment_Health Analytics.docx`) by creating a **3-page interactive dashboard** focusing on:

1. Healthcare Service Utilization
2. Suspicious / Fraudulent Transactions (Risk Analytics)
3. Geriatric (60+) Healthcare Delivery

---

## ✅ Prerequisites

| Requirement | Details |
|---|---|
| **Software** | Microsoft Power BI Desktop (Latest Version) |
| **Input File** | `Claims Data master.xlsx` |

---

## 🔧 Phase 1: Data Ingestion & Transformation (Power Query)

To ensure the dashboard runs quickly without memory errors, we must transform the flat Excel file into an optimized **Star Schema** and add necessary custom columns.

### Step 1: Load the Data

1. Open Power BI Desktop and click **Get Data → Excel Workbook**.
2. Select `Claims Data master.xlsx`.
3. Check the box for **Claims_Data** (the main sheet) and click **Transform Data**. This opens the Power Query Editor.

### Step 2: Build the Star Schema (Dimensional Modeling)

Instead of keeping one massive table, split the data into a central **Fact table** and surrounding **Dimension tables**. Right-click the `Claims_Data` query on the left and select **Reference** to create the following tables:

#### 1. `Dim_Patients` (Patient Demographics)
- **Keep Columns:** `Patient_Card_No`, `Age`, `Sex`, `Caste`, `Patient_Village`, `Mandal_Name`, `Patient_District`
- **Remove Duplicates:** Right-click `Patient_Card_No` → Remove Duplicates
- **Add Custom Column** (`Is_Elderly`): Go to **Add Column → Custom Column**

  ```
  if [Age] >= 60 then "Yes" else "No"
  ```

#### 2. `Dim_Providers` (Hospital Data)
- **Keep Columns:** `Hospital_Name`, `Hospital_Type`, `Hospital_Location`, `Hospital_District`, `Treating Doctor`
- **Remove Duplicates:** Highlight all columns → Remove Duplicates

#### 3. `Fact_Claims` (Core Transactions)
- **Keep Columns:** `Patient_Card_No`, `Hospital_Name`, `Preauth_Date`, `Preauth_Amount`, `Claim_Date`, `Claim_Amount`, `Surgery_Date`, `Discharge_Date`, `Category_Name`, `Surgery_Name`, `Mortality_Yes/No`
- **Add Custom Column** (`Is_Outlier`): Go to **Add Column → Custom Column** *(then change Data Type to Whole Number)*

  ```
  if [Claim_Amount] > 120000 then 1 else 0
  ```

### Step 3: Create a Calendar Table (`Dim_Date`)

1. In Power Query, right-click in the empty space on the left pane → **New Query → Blank Query**.
2. Go to **Advanced Editor** and paste standard M-code for a Date table, **OR** close Power Query and create it in DAX later using `CALENDARAUTO()`.

Once done, click **Close & Apply** on the Home Ribbon.

---

## 🔗 Phase 2: Data Modeling

1. Go to **Model View** (the relationship icon on the far left).
2. Drag and drop to connect the tables:
   - `Dim_Patients[Patient_Card_No]` → `Fact_Claims[Patient_Card_No]` (1-to-Many)
   - `Dim_Providers[Hospital_Name]` → `Fact_Claims[Hospital_Name]` (1-to-Many)
   - `Dim_Date[Date]` → `Fact_Claims[Claim_Date]` (1-to-Many)

---

## 📐 Phase 3: DAX Measures Creation

Create a dedicated table/folder named `_All_Measures` to keep things organized. Right-click it and select **New Measure** to create the following calculations:

```dax
Total Claims Count = COUNT(Fact_Claims[Patient_Card_No])

Total Claims Value = SUM(Fact_Claims[Claim_Amount])

Average Claim Amount = AVERAGE(Fact_Claims[Claim_Amount])

Anomaly Count = CALCULATE([Total Claims Count], Fact_Claims[Is_Outlier] = 1)

Outlier Rate = DIVIDE([Anomaly Count], [Total Claims Count], 0)

Preauth vs Claim Variance = SUM(Fact_Claims[Claim_Amount]) - SUM(Fact_Claims[Preauth_Amount])

Elderly Claims Count = CALCULATE([Total Claims Count], Dim_Patients[Is_Elderly] = "Yes")

Elderly Claims Value = CALCULATE([Total Claims Value], Dim_Patients[Is_Elderly] = "Yes")

Elderly Critical Claims Count = CALCULATE([Total Claims Count], Dim_Patients[Is_Elderly] = "Yes", Fact_Claims[Claim_Amount] > 50000)

Average Senior Length of Stay = CALCULATE(AVERAGEX(Fact_Claims, DATEDIFF(Fact_Claims[Surgery_Date], Fact_Claims[Discharge_Date], DAY)), Dim_Patients[Is_Elderly] = "Yes")
```

---

## 🎨 Phase 4: Dashboard Layout & Visualization

Apply a consistent theme (e.g., **Executive** or **Slate** under the View tab) and turn **Data Labels On** for all charts. Create three separate worksheet tabs.

### 📄 Page 1: Healthcare Service Utilization

**4 Mandatory Slicers (Top Banner):**

| # | Field | Slicer Style |
|---|---|---|
| 1 | `Dim_Date[Date]` | Between Slider |
| 2 | `Dim_Patients[Patient_District]` | Dropdown |
| 3 | `Dim_Providers[Hospital_Type]` | Tile / Buttons |
| 4 | `Dim_Patients[Caste]` | Vertical List |

**4 Mandatory Visuals:**

1. **Cards:** Total Claims Value, Total Claims Count, Average Claim Amount
2. **Line Chart:** X-Axis: `YearMonth` · Y-Axis 1: Total Claims Value · Y-Axis 2: Total Claims Count
3. **Donut Chart:** Legend: `Category_Name` · Values: Total Claims Value
4. **Clustered Bar Chart:** Y-Axis: `Patient_District` · X-Axis: Total Claims Count

### 📄 Page 2: Fraud & Risk Analytics

**4 Mandatory Slicers (Left Sidebar):**

| # | Field | Slicer Style |
|---|---|---|
| 1 | `Fact_Claims[Is_Outlier]` | Vertical List — users click `1` to isolate fraud |
| 2 | `Dim_Providers[Hospital_Location]` | Dropdown |
| 3 | `Fact_Claims[Category_Name]` | Dropdown |
| 4 | `Dim_Providers[Treating Doctor]` | Dropdown with Search Enabled |

**4 Mandatory Visuals:**

1. **Cards:** Anomaly Count, Outlier Rate, Preauth vs Claim Variance
2. **Clustered Bar Chart:** Y-Axis: `Hospital_Name` · X-Axis: Anomaly Count *(Filter to Top 10)*
3. **Scatter Chart:** Values: `Patient_Card_No` · X-Axis: `Preauth_Amount` · Y-Axis: `Claim_Amount` *(Dots above the 45° line indicate inflation)*
4. **Table (Audit Ledger):** Columns: `Patient_Card_No`, `Hospital_Name`, `Treating Doctor`, `Surgery_Name`, `Claim_Amount`, `Is_Outlier` *(Apply Conditional Formatting to highlight outliers in red)*

### 📄 Page 3: Geriatric Care Delivery (Ages 60+)

**4 Mandatory Slicers (Top Banner):**

| # | Field | Slicer Style |
|---|---|---|
| 1 | `Dim_Patients[Is_Elderly]` | Vertical List — force set to `"Yes"` |
| 2 | `Dim_Patients[Sex]` | Tile / Buttons |
| 3 | `Dim_Patients[Mandal_Name]` | Dropdown |
| 4 | `Fact_Claims[Category_Name]` | Dropdown |

**Visuals (At least 4):**

1. **Cards:** Elderly Claims Count, Elderly Claims Value, Elderly Critical Claims Count
2. **Clustered Column Chart:** X-Axis: `Age` · Y-Axis: Elderly Claims Count
3. **Stacked Bar Chart:** Y-Axis: `Category_Name` · X-Axis: Elderly Claims Value · Legend: `Sex`
4. **Map:** Location: `Patient_District` · Bubble Size: Elderly Claims Count
5. **Donut Chart:** Legend: `Sex` · Values: Elderly Claims Count

---

## ✔️ Final Verification

Once completed, save your file as **`CV_Project.pbix`**. Your dashboard will match the exact specifications requested by the client, featuring an optimized backend and highly interactive, granular reporting capabilities.
