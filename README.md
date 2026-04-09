# 📊 Product Financial Performance Analytics

> **Dự án cá nhân phân tích hiệu suất tài chính sản phẩm** — từ một file CSV thô đến hệ thống analytics hoàn chỉnh gồm Jupyter Notebook và Power BI Dashboard.

---

## 🗂 Mục lục

- [Tổng quan dự án](#-tổng-quan-dự-án)
- [Cấu trúc thư mục](#-cấu-trúc-thư-mục)
- [Dataset](#-dataset)
- [Kiến trúc dữ liệu](#-kiến-trúc-dữ-liệu--star-schema)
- [Phân tích Python (Jupyter Notebook)](#-phân-tích-python--jupyter-notebook)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Engineered Fields](#-engineered-fields)
- [DAX Measures — Bảng _Measures](#-dax-measures--bảng-_measures)
- [Kết quả kinh doanh chính](#-kết-quả-kinh-doanh-chính)
- [Khuyến nghị chiến lược](#-khuyến-nghị-chiến-lược)
- [Yêu cầu cài đặt](#-yêu-cầu-cài-đặt)
- [Cách chạy dự án](#-cách-chạy-dự-án)
- [Tác giả](#-tác-giả)

---

## 🎯 Tổng quan dự án

Dự án này xây dựng một hệ thống phân tích tài chính **end-to-end** từ tập dữ liệu giao dịch bán lẻ Superstore (2014–2017) với mục tiêu trả lời 4 câu hỏi kinh doanh cốt lõi:

| # | Câu hỏi kinh doanh | Công cụ |
|---|---|---|
| 1 | **Tối đa hóa lợi nhuận** — không chỉ doanh thu | Python EDA + Power BI |
| 2 | **Xác định điểm rò rỉ lợi nhuận** (Profit Leakage) | Python + BCG Matrix |
| 3 | **Tối ưu hóa chiến lược chiết khấu** | Regression + Discount Analysis |
| 4 | **Cải thiện quyết định danh mục sản phẩm** | BCG Matrix + Customer Segmentation |

### Deliverables

```
✅  Jupyter Notebook (.ipynb)   — Phân tích Python đầy đủ, có thể tái tạo
✅  Power BI dashboard (.pbix)  — dashboard BI
✅  README.md                   — Tài liệu dự án này
```

---

## 📁 Cấu trúc thư mục

```
product-financial-performance/
│
├── Financial_Performance.csv       # Dữ liệu gốc (9,994 dòng, 21 cột)
│
├── Financial_Performance_Analysis.ipynb   # Jupyter Notebook chính
│
├── Product Financial Performance.pbix   # Power BI dashboard
│
└── README.md                           # File này
```

---

## 📦 Dataset

### Thông tin file

| Thuộc tính | Giá trị |
|---|---|
| **Tên file** | `Financial_Performance.csv` |
| **Encoding** | Latin-1 (ISO 8859-1) — cần chỉ định khi đọc |
| **Số dòng** | 9,994 giao dịch |
| **Số cột** | 21 cột gốc |
| **Khoảng thời gian** | 3/1/2014 – 30/12/2017 |
| **Giá trị thiếu** | Không có |
| **Trùng lặp** | Không có |

### Các cột gốc

```
Order ID       | Order Date    | Ship Date     | Ship Mode
Customer ID    | Customer Name | Segment       | Country
City           | State         | Postal Code   | Region
Product ID     | Category      | Sub-Category  | Product Name
Sales          | Quantity      | Discount      | Profit
```

### Thống kê nhanh

| Chỉ số | Giá trị |
|---|---|
| Tổng doanh thu (Sales) | $2,297,201 |
| Tổng lợi nhuận (Profit) | $286,397 |
| Biên lợi nhuận tổng | 12.47% |
| Số đơn hàng duy nhất | 5,009 |
| Số khách hàng | 793 |
| Số sản phẩm (SKU) | 1,862 |
| Số giao dịch lỗ | 1,871 (18.7%) |
| Danh mục sản phẩm | Furniture, Office Supplies, Technology |
| Phân khúc khách hàng | Consumer, Corporate, Home Office |
| Khu vực | South, West, Central, East |
| Chế độ vận chuyển | Standard Class, Second Class, First Class, Same Day |
| Số tiểu bang | 49 |

---

## 🏗 Kiến trúc dữ liệu — Star Schema

Dữ liệu được tổ chức theo mô hình **Star Schema** trong Power BI, gồm 1 bảng Fact và 4 bảng Dimension:

```
                    +------ _Measures ------+
                    |  [Total Sales]        |  ← Bảng DAX measure
                    |  [Total Profit]       |     (không chứa dữ liệu)
                    |  [Profit Margin %]    |
                    |  ... 22 measures      |
                    +-----------------------+

        +-- DimDate --+              +-- DimProduct --+
        | DateKey (PK)|              | ProductKey (PK)|
        | Year, Qtr   |              | Category       |
        | Month, YrMon|              | Sub-Category   |
        +------+------+              | BCG Class      |
               | 1:N                 +-------+--------+
               |                            | 1:N
    +--DimCustomer--+      +====== FactSales ======+
    | CustomerKey   | 1:N  ‖ OrderDateKey          ‖
    | Name, Segment +------‖ CustomerKey           ‖
    | CohortMonth   |      ‖ ProductKey            ‖
    | CustomerSeg   |      ‖ LocationKey           ‖
    +---------------+      ‖ Sales, Quantity       ‖
                           ‖ Discount, Profit      ‖
                           ‖ COGS, UnitPrice       ‖
                           ‖ IsLossOrder (flag)    ‖
                           +=======================+
                                    | 1:N
                           +-- DimLocation --+
                           | LocationKey (PK)|
                           | City, State     |
                           | Region, Country |
                           +-----------------+
```

> **Lưu ý:** `_Measures` là bảng tổ chức, không chứa dữ liệu thực — chỉ là nơi lưu tất cả DAX measures.

---

## 🐍 Phân tích Python — Jupyter Notebook

### Cấu trúc Notebook

```
1. Business Understanding         — Khung câu hỏi kinh doanh
2. Data Loading & Cleaning        — Đọc, kiểm tra, làm sạch
3. Feature Engineering            — Tạo các trường phân tích
4. Exploratory Data Analysis      — EDA với visualization
5. Advanced Business Analysis     — 6 phân tích nâng cao
6. Predictive Modelling           — Mô hình dự báo lợi nhuận
7. Insights & Recommendations     — Kết luận và chiến lược
```

### Thư viện Python sử dụng

```python
# Xử lý dữ liệu
import pandas as pd
import numpy as np

# Trực quan hóa
import matplotlib.pyplot as plt
import seaborn as sns

# Thống kê & mô hình
from scipy import stats
from sklearn.linear_model import Ridge
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.metrics import r2_score, mean_squared_error
from sklearn.preprocessing import LabelEncoder, OneHotEncoder
```

### Kết quả mô hình dự báo

| Mô hình | R² Score | RMSE |
|---|---|---|
| Gradient Boosting Regressor | **~0.97** | ~$55 |
| Ridge Regression (baseline) | ~0.82 | ~$120 |

---

## 📊 Power BI Dashboard

### 6 Trang Dashboard

| Trang | Tên | Mục đích |
|---|---|---|
| 1 | **Executive Overview** | Tổng quan KPI, xu hướng, phân phối theo vùng/danh mục |
| 2 | **Profitability Analysis** | Phân tích lợi nhuận chi tiết, rò rỉ lợi nhuận |
| 3 | **Discount Analysis** | Hiệu quả chiết khấu, mối quan hệ discount–margin |
| 4 | **Customer Segmentation** | Ma trận 2×2, cohort heatmap |
| 5 | **Product Strategy (BCG)** | BCG Matrix theo Sub-Category |
| 6 | **Time Series & Trends** | Xu hướng theo thời gian, dự báo 6 tháng |

![product finance BI](./assets/productFinanceBI.png)

### KPI Cards — Trang Executive Overview

| KPI | Giá trị thực | Mục tiêu | Trạng thái |
|---|---|---|---|
| Total Sales | $2,297,201 | $2,300,000+ | 🟡 Gần đạt |
| Total Profit | $286,397 | $300,000+ | 🔴 Chưa đạt |
| Profit Margin % | 12.47% | 15.0% | 🔴 Dưới mục tiêu |
| Avg Order Value | $458.61 | $500+ | 🟡 Gần đạt |
| Loss Order % | 18.7% | < 15% | 🔴 Vượt ngưỡng |
| Order Count | 5,009 | 5,000+ | 🟢 Đạt |

---

## 🔧 Engineered Fields

Mỗi trường được tạo ra thuộc một trong hai hành động Power BI:

### Transform Data (Power Query)
> Tạo cột vật lý, lưu trong bảng, hiển thị được trong slicer/axis

| Trường | Công thức | Lưu tại |
|---|---|---|
| `COGS` | `[Sales] - [Profit]` | FactSales |
| `UnitPrice` | `[Sales] / [Quantity]` | FactSales |
| `UnitCost` | `[COGS] / [Quantity]` | FactSales |
| `DiscountBucket` | `if [Discount]=0 then "No Discount" else if [Discount]<=0.10 then "1-10%" ...` | FactSales |
| `OrderYear` | `Date.Year([Order Date])` | FactSales |
| `OrderMonth` | `Date.Month([Order Date])` | FactSales |
| `OrderQuarter` | `Date.QuarterOfYear([Order Date])` | FactSales |
| `YearMonth` | `Text.From([OrderYear]) & "-" & Text.PadStart(...)` | FactSales |
| `IsLossOrder` | `[Profit] < 0` | FactSales |

### Create Measure (DAX — trong bảng _Measures)
> Tính toán động theo filter context, không chiếm bộ nhớ mô hình

| Measure | DAX |
|---|---|
| `[Profit Margin %]` | `DIVIDE([Total Profit], [Total Sales])` |
| `[Avg Discount]` | `AVERAGE(FactSales[Discount])` |

> **Quy tắc phân biệt:** Nếu trường cần xuất hiện trong slicer, axis hoặc filter → **Transform Data**. Nếu trường tổng hợp số liệu theo filter context → **Create Measure**.

---

## 📐 DAX Measures — Bảng `_Measures`

### Cách tạo bảng _Measures

```
Home tab → Enter Data
  → Đặt tên bảng: _Measures
  → Thêm 1 cột tên "placeholder", 1 dòng trống
  → Click Load
  → Fields pane: chuột phải cột placeholder → Hide
  → Từ nay: chuột phải _Measures → New Measure cho mọi DAX measure
```

### Nhóm 1 — Core Financial (11 measures)

```dax
[Total Sales]       = SUM(FactSales[Sales])
[Total Profit]      = SUM(FactSales[Profit])
[Total COGS]        = SUM(FactSales[COGS])
[Total Quantity]    = SUM(FactSales[Quantity])
[Order Count]       = DISTINCTCOUNT(FactSales[OrderID])
[Customer Count]    = DISTINCTCOUNT(FactSales[CustomerKey])
[Avg Order Value]   = DIVIDE([Total Sales], [Order Count])
[Avg Discount]      = AVERAGE(FactSales[Discount])
[Profit Margin %]   = DIVIDE([Total Profit], [Total Sales])
[COGS Ratio %]      = DIVIDE([Total COGS], [Total Sales])
[Avg Unit Price]    = AVERAGE(FactSales[UnitPrice])
```

### Nhóm 2 — Loss & Leakage (7 measures)

```dax
[Loss Order Count]      = COUNTROWS(FILTER(FactSales, FactSales[IsLossOrder] = TRUE()))
[Loss Order %]          = DIVIDE([Loss Order Count], [Order Count])
[Loss Order Sales]      = CALCULATE([Total Sales],  FactSales[IsLossOrder] = TRUE())
[Loss Order Profit]     = CALCULATE([Total Profit], FactSales[IsLossOrder] = TRUE())
[Leakage Count]         = COUNTROWS(FILTER(FactSales, FactSales[IsLeakageOrder] = TRUE()))
[Leakage Profit]        = CALCULATE([Total Profit], FactSales[IsLeakageOrder] = TRUE())
[Profit Recovery Est.]  = SUMX(
    FILTER(FactSales, FactSales[Discount] > 0.20),
    FactSales[Sales] * (0.20 - FactSales[Discount])
)
```

### Nhóm 3 — Time Intelligence (9 measures)

> ⚠️ Yêu cầu: Đánh dấu DimDate là **Date Table** (Table Tools → Mark as Date Table)

```dax
[YoY Sales Growth %]   = DIVIDE(
    [Total Sales] - CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DimDate[Date])),
    ABS(CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DimDate[Date])))
)
[YoY Profit Growth %]  = -- cấu trúc tương tự cho [Total Profit]
[MoM Sales Change]     = DIVIDE(
    [Total Sales] - CALCULATE([Total Sales], DATEADD(DimDate[Date], -1, MONTH)),
    ABS(CALCULATE([Total Sales], DATEADD(DimDate[Date], -1, MONTH)))
)
[YTD Sales]            = CALCULATE([Total Sales],  DATESYTD(DimDate[Date]))
[YTD Profit]           = CALCULATE([Total Profit], DATESYTD(DimDate[Date]))
[Rolling 3M Profit]    = CALCULATE([Total Profit],
    DATESINPERIOD(DimDate[Date], LASTDATE(DimDate[Date]), -3, MONTH))
[Rolling 12M Sales]    = CALCULATE([Total Sales],
    DATESINPERIOD(DimDate[Date], LASTDATE(DimDate[Date]), -12, MONTH))
[Prior Year Profit]    = CALCULATE([Total Profit], SAMEPERIODLASTYEAR(DimDate[Date]))
[Profit Variance vs PY]= [Total Profit] - [Prior Year Profit]
```

### Nhóm 4 — Advanced Analytics (4 measures)

```dax
[Customer LTV]              = SUMX(VALUES(DimCustomer[CustomerKey]), CALCULATE([Total Profit]))
[Avg Profit Per Customer]   = DIVIDE([Total Profit], [Customer Count])
[High Value Customer Count] = COUNTROWS(
    FILTER(DimCustomer, DimCustomer[CustomerSegment] = "Champions")
)
[BCG Revenue Growth %]      = DIVIDE(
    [Total Sales] - CALCULATE([Total Sales], FILTER(DimDate, DimDate[Year] = MIN(DimDate[Year]))),
    ABS(CALCULATE([Total Sales], FILTER(DimDate, DimDate[Year] = MIN(DimDate[Year]))))
)
```

---

## 💡 Kết quả kinh doanh chính

### Hiệu suất theo danh mục

| Danh mục | Doanh thu | Lợi nhuận | Biên lợi nhuận |
|---|---|---|---|
| Technology | $836,154 | $145,455 | **17.4%** ✅ |
| Office Supplies | $719,047 | $122,491 | **17.0%** ✅ |
| Furniture | $742,000 | $18,451 | **2.5%** ⚠️ |

### Hiệu suất theo khu vực

| Khu vực | Doanh thu | Lợi nhuận | Biên LN |
|---|---|---|---|
| West | $725,458 | $108,418 | 15.0% ✅ |
| East | $678,781 | $91,523 | 13.5% ✅ |
| South | $391,722 | $46,749 | 11.9% 🟡 |
| Central | $501,240 | $39,706 | 7.9% 🔴 |

### Hiệu suất theo chiết khấu

| Mức chiết khấu | Số đơn | Doanh thu | Lợi nhuận | Biên LN |
|---|---|---|---|---|
| Không chiết khấu | 4,798 | $1,087,908 | $320,988 | **29.5%** ✅ |
| 1–10% | 94 | $54,369 | $9,029 | 16.6% ✅ |
| 11–20% | 3,709 | $792,153 | $91,756 | 11.6% 🟡 |
| **>20%** | **1,393** | **$362,770** | **-$135,376** | **-37.3%** 🔴 |

### BCG Matrix — Sub-Category

| Nhóm | Sub-Category | Lợi nhuận | Biên LN |
|---|---|---|---|
| ⭐ **Star** | Copiers, Paper, Phones, Labels | $55,618 / $34,054 / $44,516 | 37% / 43% / 14% |
| 🐄 **Cash Cow** | Accessories, Binders, Storage | $41,937 / $30,222 / $21,279 | 25% / 15% / 13% |
| ❓ **Question Mark** | Chairs, Machines, Art | $26,590 / $3,385 / $6,528 | 9% / 2% / 27% |
| 🐕 **Dog** | **Tables, Bookcases, Supplies** | **-$17,725 / -$3,473 / -$1,189** | **-9% / -3% / -3%** |

---

## 🎯 Khuyến nghị chiến lược

| # | Khuyến nghị | Ưu tiên | Tác động ước tính |
|---|---|---|---|
| 1 | Áp đặt giới hạn cứng 20% chiết khấu toàn công ty | 🔴 Khẩn cấp | +$135K lợi nhuận/năm |
| 2 | Xem xét ngừng bán hoặc định giá lại Tables & Bookcases | 🔴 Khẩn cấp | +$21K lợi nhuận/năm |
| 3 | Triển khai mô hình chấm điểm "profit-at-risk" trước khi xác nhận đơn hàng | 🟡 Cao | Ngăn ~19% đơn lỗ |
| 4 | Tăng giá có chọn lọc 5–10% cho sản phẩm Technology (kém đàn hồi giá) | 🟡 Cao | +8–15% margin |
| 5 | Kiểm tra chiết khấu theo khu vực Central — đặc biệt Texas, Ohio | 🟡 Trung bình | Cải thiện 7pp margin |
| 6 | Xây dựng chương trình loyalty cho nhóm khách hàng Champions | 🟢 Trung bình | Tăng LTV |

---

## ⚙️ Yêu cầu cài đặt

### Python Environment

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn nbformat jupyter
```

### Phiên bản khuyến nghị

```
Python        >= 3.9
pandas        >= 2.0
scikit-learn  >= 1.3
matplotlib    >= 3.7
seaborn       >= 0.12
```

### Power BI

```
Power BI Desktop  — phiên bản mới nhất (tải miễn phí từ Microsoft)
Power BI Service  — Premium Per User (PPU) để publish và scheduled refresh
```

---

## 🚀 Cách chạy dự án

### 1. Clone / tải về

```bash
git clone https://github.com/lieubachthanh/product-financial-performance.git
cd product-financial-performance
```

### 2. Cài đặt thư viện

```bash
pip install -r requirements.txt
```

### 3. Chạy Jupyter Notebook

```bash
jupyter notebook Financial_Performance_Analysis.ipynb
```

### 4. Xây dựng Power BI

```
Mở Power BI Desktop
→ Home → Get Data → Text/CSV
→ Chọn data/Financial_Performance.csv
→ Encoding: 1252 (Windows Latin 1)
→ Transform Data (Power Query) → thực hiện các bước trong Section 7.1 của Design Doc
→ Xây dựng các trang dashboard theo đặc tả trong PowerBI_Dashboard_Design_Specification_v3.docx
```




---

## 👤 Tác giả
Liêu Bách Thành

Dự án phân tích tài chính sản phẩm — Portfolio Project  
Công nghệ: Python · Power BI · DAX · Power Query (M)

---

## 📄 Giấy phép

Dự án này được xây dựng cho mục đích học tập và portfolio.  
Dataset: Product_Financial_Performance — phổ biến trong cộng đồng data analytics.

---