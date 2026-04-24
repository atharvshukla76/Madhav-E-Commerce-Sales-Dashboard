# 🛒 Madhav E-Commerce Sales Dashboard

An interactive **Power BI Dashboard** built to analyse the sales performance of Madhav Store — an Indian e-commerce business. The dashboard uncovers insights across states, product categories, payment modes, and time periods to support data-driven business decisions.

---

## 📸 Dashboard Preview

![Madhav E-Commerce Sales Dashboard](dashboard-preview.png)

### 🔗 View / Open the Dashboard

| Option | Link |
|---|---|
| 📂 **View file on GitHub** | [Open Dashboard File](https://github.com/atharvshukla76/Madhav-E-Commerce-Sales-Dashboard/blob/main/MADHAV%20ECOMMERCE%20SALES%20DASHBOARD.pbix) |
| ⬇️ **Download & open locally** | [Download .pbix](https://github.com/atharvshukla76/Madhav-E-Commerce-Sales-Dashboard/raw/main/MADHAV%20ECOMMERCE%20SALES%20DASHBOARD.pbix) |

> 💡 **Power BI Desktop** (free) is required to open the `.pbix` file locally.  
> To view it **online without installing anything**, publish the report to [Power BI Service](https://app.powerbi.com) and share the link.

---

## 📁 Repository Structure

```
Madhav-E-Commerce-Sales-Dashboard/
│
├── MADHAV ECOMMERCE SALES DASHBOARD.pbix   # Main Power BI report file
├── Orders.csv                               # 500 customer orders (Order ID, Date, Customer, State, City)
├── Details.csv                              # 1500 order line items (Amount, Profit, Qty, Category, Sub-Category, Payment Mode)
├── dark-gradient (1).jpg                    # Background image used in the dashboard
├── dashboard-preview.png                    # Dashboard screenshot shown in this README
│
├── README.md
├── .gitignore
└── requirements.txt
```

---

## 📊 Dataset Overview

### `Orders.csv` — 500 rows
| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date | Date the order was placed (DD-MM-YYYY) |
| CustomerName | Name of the customer |
| State | Indian state the order was shipped to |
| City | City of delivery |

**States covered:** Andhra Pradesh, Bihar, Delhi, Goa, Gujarat, Haryana, Himachal Pradesh, Jammu & Kashmir, Karnataka, Kerala, Madhya Pradesh, Maharashtra, Nagaland, Punjab, Rajasthan, Sikkim, Tamil Nadu, Uttar Pradesh, West Bengal

### `Details.csv` — 1500 rows
| Column | Description |
|---|---|
| Order ID | Links to Orders.csv |
| Amount | Revenue generated (₹) |
| Profit | Profit earned (₹) |
| Quantity | Units sold |
| Category | Product category (Clothing / Electronics / Furniture) |
| Sub-Category | Detailed product type |
| PaymentMode | COD / UPI / Credit Card / Debit Card / EMI |

---

## 🔍 Key Insights & KPIs Tracked

- **Total Sales Amount** and **Total Profit**
- **Monthly profit trend** — peak and low months
- **Top states** by sales volume
- **Category & Sub-category** breakdown
- **Payment mode** distribution
- **Customer-level** sales performance
- **Quantity sold** by category

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Dashboard development & data modelling |
| **Power Query (M Language)** | Data cleaning & transformation |
| **DAX (Data Analysis Expressions)** | Calculated columns, measures & KPIs |
| **CSV** | Raw data source files |

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free) — Windows only
- Minimum: Windows 10 / Windows Server 2016

### Steps to Run

1. **Clone this repository**
   ```bash
   git clone https://github.com/atharvshukla76/Madhav-E-Commerce-Sales-Dashboard.git
   cd Madhav-E-Commerce-Sales-Dashboard
   ```

2. **Open the dashboard**
   - Launch **Power BI Desktop**
   - Click `File → Open report → Browse`
   - Select `MADHAV ECOMMERCE SALES DASHBOARD.pbix`

3. **Refresh data** *(if needed)*
   - Go to `Home → Refresh`
   - Ensure `Orders.csv` and `Details.csv` are in the same folder as the `.pbix` file

---

## 📌 Data Model

The two tables are linked by a **one-to-many relationship** on `Order ID`:

```
Orders (1) ──────── (many) Details
  │                           │
Order ID                   Order ID
Order Date                 Amount
CustomerName               Profit
State                      Quantity
City                       Category
                           Sub-Category
                           PaymentMode
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Open an [Issue](https://github.com/atharvshukla76/Madhav-E-Commerce-Sales-Dashboard/issues) for bugs or suggestions
- Submit a [Pull Request](https://github.com/atharvshukla76/Madhav-E-Commerce-Sales-Dashboard/pulls) with improvements

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Atharv Shukla**  
[GitHub](https://github.com/atharvshukla76)

---

> ⭐ If you found this project helpful, please consider giving it a star!
