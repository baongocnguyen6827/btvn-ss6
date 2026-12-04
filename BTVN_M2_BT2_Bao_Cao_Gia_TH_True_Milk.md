# BÁO CÁO PHÂN TÍCH BIẾN ĐỘNG GIÁ BÁN & ÁP LỰC BIÊN LỢI NHUẬN — TH TRUE MILK
**Mã báo cáo:** `BTVN_M2_BT2_Bao_Cao_Gia_TH_True_Milk`  
**Đơn vị thực hiện:** Pricing Data Analyst Agent — Tập đoàn TH (TH True Milk)  
**Nguồn kiểm toán:** `output/pricing_pipeline.py` (Python Deterministic Sandbox — khớp 100% Control Totals từ `DATA_DICTIONARY.md`)  
**Dữ liệu đầu vào:** `thtruemilk_regional_sales.csv` (360 dòng, 23 cột) `LEFT JOIN` `thtruemilk_product_master.csv` (25 dòng, 10 cột)

---

## 1. KIỂM ĐỊNH CHẤT LƯỢNG DỮ LIỆU & ĐỐI SOÁT CONTROL TOTALS

### 1.1. Tóm tắt Tiền kiểm định Dữ liệu (Pre-Audit Profiling)
- **Tính đầy đủ cấu trúc (Schema):** `100%` các trường bắt buộc trong bảng bán hàng (`Record_ID, Region, Sales_Channel, Product_SKU, Product_Name, Category, Prior_Volume, Current_Volume, Prior_Price, Current_Price, Prior_Revenue, Current_Revenue, Revenue_Variance, Actual_Margin_%`) và bảng danh mục sản phẩm (`SKU, Product_Name, Category, Std_Cost, Base_Price, Margin, Actual_Avg_Price, Target_Margin_Pct`) đều hiện diện và đúng kiểu dữ liệu (`str`, `int64`, `float64`).
- **Tỷ lệ khuyết thiếu (Null/NaN) & Trùng lặp:** `0` ô Null (`0.00%`), `0` bản ghi trùng lặp toàn phần, `0` trùng lặp khóa chính (`Record_ID` trên 360 dòng và `SKU` trên 25 dòng).
- **Tính toàn vẹn sau phép nối (`LEFT JOIN` theo `Product_SKU = SKU`):** Giữ nguyên tuyệt đối **360 dòng**, `0` SKU không khớp, `0` sai lệch tên sản phẩm hoặc ngành hàng, và **100% Control Totals không đổi**.
- **Tính nhất quán nghiệp vụ giá:** `Prior_Price == Base_Price` trên **360/360 bản ghi (100%)**. Do đó, về mặt toán học:
  $$\text{Price\_Change\_Pct} = \frac{\text{Current\_Price} - \text{Prior\_Price}}{\text{Prior\_Price}} \times 100\% \equiv -\text{Price\_Discount\_\%}$$
- **Sàng lọc ngoại lai ban đầu (Tukey $1.5 \times \text{IQR}$):**
  - `Prior_Price`, `Current_Price`, `Current_Volume`, `Actual_Margin_%`, `Price_Discount_%`: **0 giá trị ngoại lai** (`Price_Discount_%` nằm gọn trong dải `[-0.48%, +3.60%]`, biên IQR `[-2.21%, +5.26%]`).
  - `Revenue_Variance`: **12 điểm ngoại lai** (`< -63.83 triệu VNĐ`), toàn bộ là các cú sụt giảm doanh thu sâu tại kênh Modern Trade (MT).
  - `OOS_Rate_Pct`: **5 điểm ngoại lai** (`> 13.52%`), tập trung ở dòng *Sữa tươi thanh trùng* (`TH_SKU_02`).

### 1.2. Bảng Đối soát Control Totals (Khớp chuẩn 100%)

| Chỉ tiêu đối soát | Giá trị chuẩn (`DATA_DICTIONARY.md`) | Kết quả Python Audit (Trước & Sau Join) | Trạng thái |
| :--- | :---: | :---: | :---: |
| Số dòng `thtruemilk_regional_sales.csv` | `360` dòng | `360` dòng | **PASS (100%)** |
| Số dòng `thtruemilk_product_master.csv` | `25` dòng | `25` dòng | **PASS (100%)** |
| Tổng Doanh thu kế hoạch `SUM(Prior_Revenue)` | `100,000.00` triệu VNĐ | `100,000.00` triệu VNĐ | **PASS (100%)** |
| Tổng Doanh thu thực tế `SUM(Current_Revenue)` | `91,500.00` triệu VNĐ | `91,500.00` triệu VNĐ | **PASS (100%)** |
| Tổng Biến động doanh thu `SUM(Revenue_Variance)` | `-8,500.00` triệu VNĐ | `-8,500.00` triệu VNĐ | **PASS (100%)** |
| Tổng Sản lượng thực tế `SUM(Current_Volume)` | `255,741` thùng | `255,741` thùng | **PASS (100%)** |
| Tỷ lệ đứt hàng bình quân `MEAN(OOS_Rate_Pct)` | `6.83%` | `6.83%` | **PASS (100%)** |

---

## 2. TỔNG HỢP BIẾN ĐỘNG GIÁ & BÀO MÒN BIÊN LỢI NHUẬN THEO KÊNH PHÂN PHỐI

### 2.1. Bảng Tổng hợp Chính theo `Sales_Channel` (Mean, Median, Min, Max)

*(Công thức: $\text{Price\_Discount\_\%} = \frac{\text{Base\_Price} - \text{Current\_Price}}{\text{Base\_Price}} \times 100\%$; $\text{Price\_Change\_Pct} = \frac{\text{Current\_Price} - \text{Prior\_Price}}{\text{Prior\_Price}} \times 100\%$. Lưu ý: giá trị `Price_Discount_%` âm tương ứng bán cao hơn giá niêm yết tối đa `+0.476%`).*

| Kênh phân phối (`Sales_Channel`) | Số bản ghi | Dòng hạ giá (`< Base`) | Chiết khấu sâu (`> 2%`) | `Price_Discount_%` Mean | `Price_Discount_%` Median | `Price_Discount_%` Min | `Price_Discount_%` Max | Chiết khấu gia quyền SL (%) | `Price_Change_Pct` Mean / Median / Min / Max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Siêu thị MT (`Modern Trade (MT)`)** | 120 | **104 (86.7%)** | **47 (39.2%)** | **1.552%** | 1.535% | -0.476% | **3.600%** | **1.527%** | **-1.552%** / -1.535% / **-3.600%** / +0.476% |
| **TH True Mart** | 120 | 99 (82.5%) | 40 (33.3%) | 1.467% | 1.404% | -0.476% | 3.509% | 1.429% | -1.467% / -1.404% / -3.509% / +0.476% |
| **Đại lý GT (`General Trade (GT)`)** | 120 | 99 (82.5%) | 41 (34.2%) | 1.436% | **1.538%** | -0.476% | 3.529% | 1.468% | -1.436% / -1.538% / -3.529% / +0.476% |
| **TOÀN CHUỖI (360 DÒNG)** | **360** | **302 (83.9%)** | **128 (35.6%)** | **1.485%** | **1.471%** | **-0.476%** | **3.600%** | **1.473%** | **-1.485%** / **-1.471%** / **-3.600%** / **+0.476%** |

### 2.2. Bảng Tác động lên Biên Lợi nhuận Gộp & Tài chính theo Kênh

| Kênh phân phối (`Sales_Channel`) | `Actual_Margin_%` TB | `Margin` chuẩn TB | `Target_Margin_Pct` TB | Bào mòn vs Target (điểm %) | Bào mòn vs Base Margin (điểm %) | Price Effect (triệu VNĐ) | `GP_Variance` (triệu VNĐ) | Tỷ lệ Promo / Doanh thu (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Siêu thị MT (`Modern Trade (MT)`)** | **34.449%** | 36.740% | 38.240% | **-3.791 đ%** | **-2.291 đ%** | -433.14 | **-1,803.19** *(55.0%)* | 5.53% |
| **TH True Mart** | 34.511% | 36.740% | 38.240% | -3.729 đ% | -2.229 đ% | -454.71 | -731.89 *(22.3%)* | 5.39% |
| **Đại lý GT (`General Trade (GT)`)** | 34.525% | 36.740% | 38.240% | -3.715 đ% | -2.215 đ% | **-479.76** | -740.79 *(22.6%)* | **5.56%** |
| **TOÀN CHUỖI (360 DÒNG)** | **34.495%** | **36.740%** | **38.240%** | **-3.745 đ%** | **-2.245 đ%** | **-1,367.60** | **-3,275.87 (100%)** | **5.49%** |

### 2.3. Biểu đồ So sánh Biến động Giá & Bào mòn Biên Lợi nhuận theo Kênh
![Biểu đồ phân phối chiết khấu và bào mòn biên lợi nhuận theo kênh phân phối TH True Milk](./channel_price_variance.png)

### 2.4. Khoan sâu Bổ sung theo Ngành hàng, Kênh × Ngành hàng & Vùng miền

#### A. Theo Ngành hàng & SKU
| Ngành hàng (`Category`) | SKU | `Base_Price` (VNĐ) | `Current_Price` TB (VNĐ) | `Price_Discount_%` TB | Max Discount (%) | Dòng CK > 2% | `Actual_Margin_%` TB | `Target_Margin_Pct` | Bào mòn vs Target | Price Effect (tr VNĐ) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sữa hạt cao cấp** | `TH_SKU_04` | 520,000 | 512,028 | **1.533%** | 3.462% | 24 / 72 | 38.239% | 41.880% | -3.641 đ% | **-402.21** |
| **Sữa tươi tiệt trùng** | `TH_SKU_01` | 340,000 | 334,792 | 1.532% | 3.529% | **32 / 72** | **31.441%** | 35.320% | **-3.879 đ%** | -261.27 |
| **Sữa tươi tiệt trùng** | `TH_SKU_05` | 250,000 | 246,194 | 1.522% | **3.600%** | 22 / 72 | 31.630% | 35.500% | **-3.870 đ%** | -190.34 |
| **Sữa chua ăn** | `TH_SKU_03` | 285,000 | 280,931 | 1.428% | 3.509% | 25 / 72 | 36.454% | 40.100% | -3.646 đ% | -209.31 |
| **Sữa tươi thanh trùng** | `TH_SKU_02` | 420,000 | 414,069 | 1.412% | 3.333% | 25 / 72 | 34.711% | 38.400% | -3.689 đ% | -304.48 |

#### B. Top 6 Giao điểm Kênh × Ngành hàng có Mức Chiết khấu Cao nhất
| Hạng | Kênh × Ngành hàng | Số dòng | `Price_Discount_%` TB | Median (%) | Max (%) | Dòng CK > 2% | `Actual_Margin_%` TB | Bào mòn vs Target | `GP_Variance` (tr VNĐ) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **Siêu thị MT × Sữa chua ăn** | 24 | **1.740%** | 1.754% | 3.158% | 10 | 36.255% | -3.845 đ% | -304.64 |
| **2** | **Siêu thị MT × Sữa tươi tiệt trùng** | 48 | **1.702%** | **2.000%** | **3.600%** | **21** | **31.414%** | **-3.996 đ%** | **-524.24** |
| **3** | **TH True Mart × Sữa hạt cao cấp** | 24 | **1.635%** | 1.538% | 3.269% | 8 | 38.176% | -3.704 đ% | -230.47 |
| **4** | **TH True Mart × Sữa tươi thanh trùng** | 24 | **1.627%** | 1.786% | 3.333% | 10 | 34.569% | -3.831 đ% | -148.66 |
| **5** | **Đại lý GT × Sữa tươi tiệt trùng** | 48 | 1.602% | 1.682% | 3.529% | 20 | 31.484% | -3.926 đ% | -288.09 |
| **6** | **Đại lý GT × Sữa hạt cao cấp** | 24 | 1.587% | 1.538% | 3.269% | 7 | 38.205% | -3.675 đ% | -209.03 |

#### C. Theo Vùng miền (Phát hiện điểm nóng khu vực)
| Vùng miền (`Region`) | Số dòng | `Price_Discount_%` TB | Median (%) | Max (%) | Dòng CK > 2% | `Actual_Margin_%` TB | Bào mòn vs Target | Price Effect (tr VNĐ) | `GP_Variance` (tr VNĐ) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Miền Trung** | 90 | **1.680%** | **1.760%** | 3.529% | **39 (43.3%)** | **34.359%** | **-3.881 đ%** | **-379.42** | -829.52 |
| **Tây Nguyên** | 90 | 1.479% | 1.505% | 3.462% | 28 (31.1%) | 34.500% | -3.740 đ% | -344.34 | -795.41 |
| **Miền Nam** | 90 | 1.442% | 1.471% | **3.600%** | 32 (35.6%) | 34.525% | -3.715 đ% | -330.43 | **-833.68** |
| **Miền Bắc** | 90 | 1.341% | 1.183% | 3.269% | 29 (32.2%) | 34.595% | -3.645 đ% | -313.41 | -817.26 |

---

## 3. PHÁT HIỆN ĐỊNH LƯỢNG CỐT LÕI (QUANTITATIVE INSIGHTS)

### Phát hiện 1: Siêu thị MT (`Modern Trade (MT)`) là tâm điểm hạ giá sâu nhất, bào mòn biên lợi nhuận mạnh nhất (-3.791 điểm %) và chiếm 55.04% tổng hụt lợi nhuận gộp toàn chuỗi
- **Hạ giá phổ biến và sâu nhất:** `Modern Trade (MT)` dẫn đầu cả 3 kênh về chiết khấu bình quân (**1.552%**; gia quyền sản lượng **1.527%**; `Price_Change_Pct = -1.552%`), tần suất bán dưới `Base_Price` (**104/120 bản ghi = 86.7%**) và tỷ lệ giao dịch chiết khấu sâu `> 2.0%` (**47/120 bản ghi = 39.2%**). Mức giảm giá sâu nhất toàn dữ liệu rơi vào **MT Miền Nam** (`TH_REC_0160`, `TH_SKU_05` — *Sữa tươi tiệt trùng Ít Đường 110ml*: giảm từ `250,000` xuống `241,000 đ/thùng`, chiết khấu **3.600%**, khiến biên lợi nhuận rơi xuống `30.17%` — **thụt -5.33 điểm %** so với mục tiêu `35.50%`).
- **Tác động cộng hưởng lên biên lợi nhuận:** `Actual_Margin_%` tại MT chỉ đạt **34.449%** so với `Target_Margin_Pct = 38.240%` — tương ứng mức bào mòn **-3.791 điểm %** (sâu hơn TH True Mart `-3.729 điểm %` và GT `-3.715 điểm %`), đồng thời thấp hơn cả `Base Margin` chuẩn (`36.740%`) tới **-2.291 điểm %**. Kết hợp áp lực khuyến mãi thương mại (`5.53%` doanh thu) và suy giảm sản lượng, riêng kênh MT gây hụt **-1,803.19 triệu VNĐ** lợi nhuận gộp (`GP_Variance`), chiếm tới **55.04%** toàn bộ mức giảm lợi nhuận gộp của công ty (`-3,275.87 triệu VNĐ`).

### Phát hiện 2: Nhóm *Sữa tươi tiệt trùng* bị bào mòn biên nặng nhất toàn danh mục (-3.874 điểm %), còn *Sữa hạt cao cấp* gánh mức thất thoát giá tuyệt đối cao nhất từng SKU (-402.21 triệu VNĐ)
- **Sữa tươi tiệt trùng (`TH_SKU_01` & `TH_SKU_05`):** Chiết khấu bình quân đạt **1.527%** (`54/144` bản ghi vượt ngưỡng `2%`, đỉnh `3.600%`), kéo biên lợi nhuận gộp từ mục tiêu `35.410%` xuống chỉ còn `31.536%` — **bào mòn -3.874 điểm %** (nặng nhất trong 4 ngành hàng). Đặc biệt tại giao điểm **MT × Sữa tươi tiệt trùng**, trung vị chiết khấu chạm đúng **2.000%** (`Mean = 1.702%`), bào mòn tới **-3.996 điểm %** biên lợi nhuận và gây hụt **-524.24 triệu VNĐ** lợi nhuận gộp (nút suy giảm GP lớn nhất toàn ma trận Kênh × Ngành hàng).
- **Sữa hạt cao cấp (`TH_SKU_04`):** Dù là sản phẩm định vị cao cấp nhất (`Base_Price = 520,000 đ/thùng`), dòng này lại có mức chiết khấu bình quân **cao nhất danh mục (1.533%**, giảm còn `512,028 đ/thùng`, đỉnh `3.462%` tại `TH_REC_0234` — MT Tây Nguyên). Do đơn giá gốc cao, chỉ riêng SKU này đã làm bốc hơi **-402.21 triệu VNĐ** từ hiệu ứng giá (chiếm **29.4%** tổng Price Effect toàn hệ thống) và kéo biên LN giảm **-3.641 điểm %** (`38.239%` vs `41.880%`).
- **Siêu thị MT × Sữa chua ăn (`TH_SKU_03`):** Là giao điểm có tỷ lệ chiết khấu trung bình cao nhất toàn ma trận (**1.740%**, bào mòn **-3.845 điểm %** biên lợi nhuận từ `40.100%` xuống `36.255%`).

### Phát hiện 3 (Bổ sung giá trị cao): Nghịch lý rò rỉ giá tại chuỗi bán lẻ riêng `TH True Mart` & Điểm nóng kỷ luật giá tại Miền Trung
- **Rò rỉ giá không đáng có tại `TH True Mart`:** Dù là chuỗi cửa hàng thuộc sở hữu trực tiếp (toàn quyền kiểm soát giá bán lẻ), `TH True Mart` vẫn để **82.5% giao dịch (`99/120`)** bán dưới `Base_Price`, chiết khấu TB **1.467%** (thậm chí cao hơn Đại lý GT `1.436%`). Nghịch lý lớn nhất là 2 dòng biên cao **Sữa hạt cao cấp (1.635%)** và **Sữa tươi thanh trùng (1.627%)** lại bị chiết khấu **SÂU NHẤT** chính tại `TH True Mart` (sâu hơn cả MT và GT!), trực tiếp làm mất **-247.85 triệu VNĐ** hiệu ứng giá và bào mòn biên từ **-3.704 đến -3.831 điểm %**.
- **Điểm nóng địa lý — Miền Trung:** Miền Trung là vùng có tỷ lệ chiết khấu cao bất thường nhất toàn quốc (**1.680%** vs Miền Bắc **1.341%**), với **39/90 bản ghi (`43.3%`)** chiết khấu sâu `> 2.0%`, gây bào mòn biên nặng nhất vùng (**-3.881 điểm %**) và thất thoát Price Effect lớn nhất (**-379.42 triệu VNĐ**).

---

## 4. KHUYẾN NGHỊ HÀNH ĐỘNG QUẢN TRỊ CHO BAN GIÁM ĐỐC

### Khuyến nghị 1: Thiết lập Khung Sàn Giá & Cơ chế Phê duyệt Chiết khấu theo Tầng (Price Corridor & Discount Governance)
- **Đối tượng áp dụng:** Trọng tâm là kênh **Siêu thị MT** (ưu tiên *Sữa tươi tiệt trùng* `TH_SKU_01`, `TH_SKU_05` và *Sữa chua ăn* `TH_SKU_03`), toàn bộ khu vực **Miền Trung** (39 nút chiết khấu `> 2%`), và nhóm **Đại lý GT** (*Sữa tươi tiệt trùng* & *Sữa hạt cao cấp*).
- **Cơ chế kiểm soát thực thi:**
  1. Ban hành **Sàn giá hóa đơn cứng (Hard Invoice Price Floor)**: giới hạn mức chiết khấu trực tiếp trên đơn giá tối đa **≤ 1.2%** cho giao dịch thường kỳ và **khóa hệ thống ERP/DMS** đối với mọi mức chiết khấu `> 2.0%` (chỉ mở khi có phê duyệt điện tử của Giám đốc Thương mại & CFO kèm tính toán ROI).
  2. Chuyển dịch từ giảm giá trực tiếp (`On-invoice Discount` làm sụt ngay biên gộp) sang cơ chế **Thưởng hồi tố theo sản lượng đạt mốc (`Off-invoice Tiered Rebate`)** gắn điều kiện trưng bày đầu kệ & tuân thủ giá bán lẻ đề xuất tại MT/GT.
- **KPI theo dõi (Chu kỳ 60–90 ngày):**
  - Giảm tỷ lệ giao dịch chiết khấu sâu `> 2.0%` toàn hệ thống từ **35.6% (128 dòng)** xuống **≤ 10.0% (≤ 36 dòng)**; riêng Miền Trung từ **43.3%** xuống **≤ 12.0%**.
  - Kéo mức chiết khấu bình quân kênh MT từ **1.552%** xuống **≤ 1.00%**, thu hồi **+450 đến +600 triệu VNĐ/quý** từ Price Effect.

### Khuyến nghị 2: Khóa Giá Niêm yết tại Chuỗi riêng `TH True Mart` & Bảo vệ Định vị Cao cấp cho `TH_SKU_04`, `TH_SKU_02`
- **Đối tượng áp dụng:** Toàn bộ chuỗi cửa hàng **TH True Mart** trên cả 4 vùng, tập trung ngay vào **Sữa hạt cao cấp (`TH_SKU_04`)** và **Sữa tươi thanh trùng (`TH_SKU_02`)**.
- **Cơ chế kiểm soát thực thi:**
  1. **Khóa giá bán lẻ chuẩn bằng `Base_Price` (`Price_Discount_% = 0%`)** cho các đơn hàng mua lẻ thường ngày đối với `TH_SKU_04` (`520,000 đ/thùng`) và `TH_SKU_02` (`420,000 đ/thùng`) tại TH True Mart — chấm dứt tình trạng chuỗi nội bộ tự hạ giá sâu hơn cả siêu thị MT và đại lý GT.
  2. Thay thế giảm giá đơn lẻ bằng **Gói thành viên (Loyalty Cashback/Points)** và **Combo bán chéo giá trị cao** (mua Sữa tươi tiệt trùng kèm Sữa hạt cao cấp/Sữa thanh trùng) để giữ nguyên giá niêm yết trên hóa đơn và kích thích tăng giá trị giỏ hàng.
- **KPI theo dõi (Chu kỳ 30–60 ngày):**
  - Giảm `Price_Discount_%` bình quân tại `TH True Mart` từ **1.467%** xuống **≤ 0.50%** (riêng `TH_SKU_04` và `TH_SKU_02` từ `1.63%` xuống **≤ 0.40%**).
  - Nâng `Actual_Margin_%` kênh `TH True Mart` từ **34.51%** lên **≥ 36.20%** (thu hẹp độ bào mòn biên tối thiểu **+1.70 điểm %**) và khôi phục **+250 đến +320 triệu VNĐ/quý** lợi nhuận gộp.

### Khuyến nghị 3: Chuyển đổi Quản trị sang KPI Kép (Net Revenue + Margin Realization) & Giám sát Cảnh báo Giá Tự động Hàng tuần
- **Đối tượng áp dụng:** Ban Thương mại, Bộ phận Pricing/FP&A và Giám đốc Kinh doanh 4 vùng (ưu tiên kiểm toán ngay Miền Trung & Miền Nam).
- **Cơ chế kiểm soát thực thi:**
  1. Tích hợp kịch bản kiểm toán tự động `output/pricing_pipeline.py` vào báo cáo quản trị tuần để phát hiện tức thời mọi giao dịch có `Price_Discount_% > 2.0%` hoặc `Actual_Margin_%` tụt quá **-3.5 điểm %** so với `Target_Margin_Pct`.
  2. Tái thiết kế chính sách thưởng đội ngũ bán hàng: giảm trọng số doanh số thô, gắn tối thiểu **40% trọng số KPI thưởng** với **Biên lợi nhuận thực đạt sau khuyến mãi (`Net Margin Realization`)** và hiệu quả chi tiêu Trade Promo (`Promo_Rate_Pct` hiện ở mức `5.49%`).
- **KPI theo dõi (Chu kỳ 90 ngày):**
  - Nâng `Actual_Margin_%` bình quân toàn chuỗi từ **34.50%** lên **≥ 35.80% – 36.30%** (thu hẹp độ hụt so với `Target_Margin_Pct = 38.24%` ít nhất **+1.3 đến +1.8 điểm %**).
  - Giữ trần chi phí khuyến mãi `Promo_Spend / Current_Revenue ≤ 5.00%` (giảm `-0.49 điểm %`, tiết kiệm thêm **~450 triệu VNĐ/quý**).

---
*Phụ lục kiểm toán: Dữ liệu hợp nhất đầy đủ các chỉ số giá và biên lợi nhuận được lưu tại `output/thtruemilk_pricing_analysis.csv`; mã nguồn tái lập 100% tại `output/pricing_pipeline.py`; biểu đồ trực quan tại `output/channel_price_variance.png`.*
