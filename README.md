# UPI Transaction Analysis Dashboard

An interactive Power BI dashboard analyzing 20,000 UPI transaction records from `UPI Transactions.xlsx`, featuring dynamic chart switching via bookmarks and a detailed monthly matrix breakdown across cities and currencies.

---

## 📊 Project Overview

This repository contains a two-page Power BI report (`UPI Transaction.pbix`) built to analyze UPI transaction amounts, remaining balances, bank flows, payment methods, merchant activity, and customer demographics for the year 2024.

---

## 📁 Repository Structure

```text
├── UPI Transaction.pbix   # Main Power BI dashboard file (2 pages)
├── UPI Transactions.xlsx      # Source dataset (20,000 rows × 20 columns, Sheet1)
└── README.md                  # Project documentation
```

---

## 🖥️ Report Pages Breakdown (`UPI Transaction.pbix`)

### Page 1: Interactive Monthly Trends & Bookmark Switching
Designed for dynamic visual exploration of **2024 monthly transaction amounts** and **remaining balances**, powered by a **Bookmark Navigator** that lets users toggle between chart types seamlessly:

* **Bookmark Views (Interactive Toggle):**
  * **Column chart Amount:** *Transactions by month [Column] (Year 2024)* — Monthly sum of `Amount`.
  * **Line chart Amount:** *Transactions by month [Line] (Year 2024)* — Monthly trend line of `Amount`.
  * **Column chart balance:** *Balance by month [Column] (Year 2024)* — Monthly sum of `RemainingBalance`.
  * **Line chart balance:** *Balance by month [Line chart] (Year 2024)* — Monthly trend line of `RemainingBalance`.
* **Interactive Slicers (10 filters):** `BankNameSent`, `BankNameReceived`, `City`, `Gender`, `Age Groups`, `PaymentMethod`, `TransactionType`, `DeviceType`, `MerchantName`, and `Purpose`[cite: 3].

### Page 2: Detailed Matrix Summary (City & Currency Breakdown)
Designed for granular, tabular comparison of transaction amounts and remaining balances across time, geography, and currencies:

* **Matrix / Pivot Table:**
  * **Rows:** `TransactionDate` (Month hierarchy)
  * **Columns:** `City` and `Currency`
  * **Values:** Sum of `Amount` and Sum of `RemainingBalance`
* **Interactive Slicers (10 filters):** `BankNameSent`, `BankNameReceived`, `City`, `Gender`, `Age Groups`, `PaymentMethod`, `TransactionType`, `DeviceType`, `MerchantName`, and `Purpose`[cite: 3].

---

## 📋 Dataset Overview (`UPI Transactions.xlsx`)

The dataset (`Sheet1`) includes 20,000 records across 20 columns[cite: 3]:

* **Transaction Details:** `TransactionID`, `TransactionDate`, `TransactionTime`, `Amount`, `RemainingBalance`, `Currency`, `TransactionType`, `Status`, `Purpose`
* **Banking & Payment Info:** `BankNameSent`, `BankNameReceived`, `PaymentMethod` (e.g., QR Code, UPI ID, Phone Number), `PaymentMode` (e.g., Instant, Scheduled), `DeviceType`
* **Customer & Merchant Info:** `CustomerAccountNumber`, `MerchantAccountNumber`, `MerchantName`, `City`, `Gender`, `CustomerAge`
* **Calculated / Grouped Field in Report:** `Age Groups`

---

## 🛠️ Tools & Technologies

* **Microsoft Power BI Desktop** – Data modeling, bookmarks, bookmark navigator, and interactive visualizations
* **Microsoft Excel** – Raw data storage (`UPI Transactions.xlsx`)
* **DAX / Power Query** – Grouping (`Age Groups`) and aggregations (`Sum of Amount`, `Sum of RemainingBalance`)

---
