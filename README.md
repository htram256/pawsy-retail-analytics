# 📊 Pawsy Pet Shop — Phân tích kết quả kinh doanh

![Tableau](https://img.shields.io/badge/Tableau-Business_Intelligence-E97627?style=for-the-badge&logo=tableau&logoColor=white) ![Python](https://img.shields.io/badge/Python-Data_Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white) ![RFM](https://img.shields.io/badge/RFM-Customer_Analytics-8B5CF6?style=for-the-badge) ![CLV](https://img.shields.io/badge/CLV-Predictive_Analytics-059669?style=for-the-badge)

**Học phần:** Trực quan hóa dữ liệu | 12/2025

**Lĩnh vực:** Retail Analytics | Business Intelligence | Customer Analytics

Dự án phân tích dữ liệu giao dịch bán lẻ nhằm đánh giá hiệu quả kinh doanh, danh mục sản phẩm, hành vi khách hàng và nhu cầu theo thời gian.

## Mục lục
- [1. Bối cảnh dự án](#1-bối-cảnh-dự-án)
- [2. Mục tiêu kinh doanh](#2-mục-tiêu-kinh-doanh)
- [3. Dữ liệu và KPI](#3-dữ-liệu-và-kpi)
- [4. Công cụ và phương pháp](#4-công-cụ-và-phương-pháp)
- [5. Dashboard và insights](#5-dashboard-và-insights)
- [6. Đề xuất chiến lược](#6-đề-xuất-chiến-lược)
- [7. Đóng góp và kỹ năng](#7-đóng-góp-và-kỹ-năng)- [8. Phạm vi kết quả](#8-phạm-vi-kết-quả)
- [9. Kết luận](#9-kết-luận)

## 1. Bối cảnh dự án
Pawsy là mô hình bán lẻ sản phẩm dành cho chó và mèo được nghiên cứu trong dự án học thuật. Nhóm xây dựng hệ thống BI nhằm tìm hiểu sự suy giảm doanh thu và lợi nhuận, cơ cấu sản phẩm, khả năng giữ chân khách hàng và biến động nhu cầu theo thời gian.

## 2. Mục tiêu kinh doanh
- Doanh thu và lợi nhuận biến động như thế nào giữa các năm?
- Nhóm hàng nào tạo doanh số lớn nhưng biên lợi nhuận thấp?
- Khách hàng nào đóng góp nhiều giá trị và cần ưu tiên giữ chân?
- Tháng, ngày và giờ nào cần tăng tồn kho, nhân sự và hoạt động marketing?

## 3. Dữ liệu và KPI
| Phạm vi | Giá trị theo báo cáo |
|---|---:|
| Thời gian | 01/2022–12/2024 |
| Đơn hàng | 1.691.168 |
| Khách hàng | 129.104 |
| Nhóm hàng | 10 |
| SKU | 58 |

> Số đơn lấy theo phần phạm vi dữ liệu của dự án (báo cáo có một vị trí ghi lệch 1.000 đơn).

| Trường dữ liệu | Ý nghĩa |
|---|---|
| Mã đơn, thời gian | Định danh giao dịch, phân tích mùa vụ |
| Mã khách, phân khúc | Phân tích hành vi và giá trị khách hàng |
| Nhóm hàng, SKU | Hiệu suất danh mục và mặt hàng |
| Số lượng, đơn giá, giá nhập | Doanh thu, giá vốn và lợi nhuận |
| RFM, CLV | Tần suất, mức chi tiêu và giá trị vòng đời |

| KPI | Cách diễn giải |
|---|---|
| Revenue | Tổng doanh thu |
| Gross profit | Doanh thu trừ giá vốn |
| Profit margin | Lợi nhuận / doanh thu |
| AOV | Doanh thu / số đơn |
| YoY, MoM | Tăng trưởng so với cùng kỳ, tháng trước |
| Sales velocity | Tốc độ bán theo thời gian |

## 4. Công cụ và phương pháp

- **Python:** Chuẩn bị dữ liệu, thống kê và đối soát KPI.
- **Tableau:** Xây dựng dashboard tương tác và trực quan hóa dữ liệu.
- **RFM, BG/NBD và Gamma-Gamma:** Phân khúc khách hàng và ước tính giá trị vòng đời (CLV).## 5. Dashboard và insights

🔗 **[Xem dashboard tương tác trên Tableau Public](https://public.tableau.com/shared/QYQ6SGRPG?:display_count=n&:origin=viz_share_link)**

### 💡 Key Insights

- Doanh thu và lợi nhuận giảm khoảng 30% YoY trong năm 2024.
- Hàng thiết yếu tạo khoảng 68% doanh thu; non-food đóng góp khoảng 40% lợi nhuận.
- A3 và B3 là hai phân khúc khách hàng trọng điểm.
- Nhu cầu đạt đỉnh cuối năm và đầu năm; ca tối có doanh thu trung bình gần gấp đôi ca sáng.


| Nhóm phân tích | Số dashboard |
|---|---:|
| Tổng quan kinh doanh | 1 |
| Nhóm hàng và SKU | 2 |
| Khách hàng và RFM/CLV | 2 |
| Mùa vụ dài hạn và ngắn hạn | 2 |
| **Tổng cộng** | **7** |

### 5.1. Tổng quan hiệu quả kinh doanh
![Dashboard tổng quan](https://htram256.github.io/pawsy-overview.png)

**Câu hỏi:** Tình hình kinh doanh đang tăng trưởng hay suy giảm?

- **Phân tích:** Theo dõi doanh thu, lợi nhuận theo tháng, đóng góp nhóm hàng và phân khúc, top khách hàng, số đơn và số khách.
- **Insight:** Doanh thu và lợi nhuận giảm khoảng 30% YoY trong báo cáo; số đơn gần bằng số khách ở nhiều tháng, gợi ý cơ hội cải thiện tần suất mua.
- **Hành động:** Theo dõi YoY theo danh mục và phân khúc, thử nghiệm chương trình khuyến khích mua lại thay vì chỉ tăng lượng khách mới.

### 5.2. Hiệu suất nhóm hàng
![Dashboard nhóm hàng](https://htram256.github.io/pawsy-category.png)

**Câu hỏi:** Danh mục nào tạo doanh thu và danh mục nào tạo lợi nhuận?

- **Phân tích:** So sánh tỷ trọng doanh thu, lợi nhuận, xác suất bán, tăng trưởng và thời điểm bán tốt.
- **Insight:** Thức ăn và cát vệ sinh đóng góp khoảng 68% doanh thu nhưng chỉ khoảng 31% lợi nhuận. Nhóm non-food đóng góp khoảng 20% doanh thu và 40% lợi nhuận.
- **Hành động:** Duy trì đủ hàng thiết yếu để kéo lưu lượng, kết hợp phụ kiện biên lợi nhuận cao theo combo; đo biên lợi nhuận và tỷ lệ bán kèm.

### 5.3. Hiệu suất SKU
![Dashboard SKU](https://htram256.github.io/pawsy-sku.png)

**Câu hỏi:** SKU nào đáng ưu tiên trong danh mục và tồn kho?

- **Phân tích:** Xếp hạng doanh thu, lợi nhuận, biên lợi nhuận, tốc độ bán, phân khúc giá và mức độ yêu thích.
- **Insight:** Hạt, cát và pate tạo sản lượng lớn; phụ kiện và đồ chơi có tiềm năng gia tăng lợi nhuận.
- **Hành động:** Sắp xếp danh mục theo tốc độ bán và biên lợi nhuận, kiểm tra hàng chậm luân chuyển trước khi bổ sung tồn kho.

### 5.4. Phân tích khách hàng và vòng đời
![Dashboard khách hàng](https://htram256.github.io/pawsy-customer.png)
![Dashboard RFM](https://htram256.github.io/pawsy-rfm.png)

**Câu hỏi:** Khách hàng nào tạo giá trị nhiều nhất và cần chăm sóc ra sao?

- **Phân tích:** So sánh phân khúc, hành vi, chu kỳ mua và RFM (Recency, Frequency, Monetary); sử dụng BG/NBD và Gamma-Gamma hỗ trợ ước tính CLV.
- **Insight:** A3 và B3 là hai phân khúc quan trọng; A3 đóng góp khoảng 87 tỷ đồng doanh thu theo báo cáo. Khách hàng mua thường xuyên có tiềm năng duy trì giá trị dài hạn.
- **Hành động:** Ưu tiên chăm sóc khách giá trị cao, nhắc mua định kỳ và tái kích hoạt khách ngừng mua; theo dõi tỷ lệ mua lại và CLV.

### 5.5. Mùa vụ dài hạn
![Dashboard mùa vụ dài hạn](https://htram256.github.io/pawsy-seasonal-long.png)

**Câu hỏi:** Nên chuẩn bị hàng hóa và lịch marketing vào những tháng nào?

- **Phương pháp:** So sánh xu hướng doanh thu theo tháng giữa 2022–2024, doanh thu theo mùa và phân khúc khách, nhóm hàng theo từng tháng, hiệu suất nhóm hàng qua các năm.
- **Insight:** Tháng 12 và tháng 1 đóng góp gần 40% doanh số năm theo báo cáo. Tháng 4–5 là giai đoạn thấp hơn; đồ chơi, phụ kiện và thời trang tăng mạnh trong Q4.
- **Biểu đồ đã xây dựng:** Xu hướng doanh thu theo tháng, heatmap mùa × phân khúc khách hàng, stacked area theo nhóm hàng và biểu đồ cột so sánh năm.
- **Ý nghĩa kinh doanh:** Nhu cầu không phân bổ đều theo thời gian; chuẩn bị tồn kho giống nhau giữa các tháng có thể gây thiếu hàng mùa cao điểm hoặc tồn dư mùa thấp điểm.
- **Hành động:** Chuẩn bị hàng thiết yếu trước cuối năm, thử nghiệm combo lễ/Tết cho nhóm non-food; thiết kế chương trình giữ chân khách trong tháng thấp điểm. Theo dõi fill rate, tốc độ bán và doanh thu YoY.

### 5.6. Mùa vụ ngắn hạn
![Dashboard mùa vụ ngắn hạn](https://htram256.github.io/pawsy-seasonal-short.png)

**Câu hỏi:** Khung giờ nào nên tăng năng lực phục vụ và triển khai ưu đãi?

- **Phương pháp:** Xây dựng heatmap số đơn theo thứ và giờ; so sánh bốn ca sáng/trưa/chiều/tối, xu hướng 24 giờ ngày thường và cuối tuần, cơ cấu sản phẩm và khách hàng theo ca.
- **Insight:** Ca tối 19–22h có doanh thu trung bình gần gấp đôi ca sáng 8–11h. Cuối tuần có nhu cầu cao; AOV tương đối ổn định, gợi ý số đơn là yếu tố đáng chú ý khi giải thích chênh lệch doanh thu.
- **Biểu đồ đã xây dựng:** Heatmap ngày × giờ, biểu đồ kết hợp cột và đường theo 4 ca, xu hướng 24 giờ và phân tích cơ cấu theo ca.
- **Ý nghĩa kinh doanh:** Có thể phân bổ nhân sự và tồn kho theo mật độ giao dịch thay vì chia đều nguồn lực.
- **Hành động:** Tăng năng lực phục vụ buổi tối và cuối tuần, chuyển công việc hậu cần sang giờ thấp điểm, thử nghiệm flash sale có đối chứng. Theo dõi số đơn/ca, AOV và thời gian chờ.

## 6. Đề xuất chiến lược
| Phát hiện | Hành động | KPI đánh giá |
|---|---|---|
| Thiết yếu doanh thu cao, lợi nhuận thấp | Bán kèm sản phẩm biên cao | Margin, attach rate |
| Khách A3/B3 có giá trị lớn | Chăm sóc và nhắc mua định kỳ | Repeat rate, CLV |
| Nhu cầu cao cuối năm | Chuẩn bị tồn kho và lịch khuyến mãi trước mùa | Fill rate, YoY |
| Buổi tối/cuối tuần đông khách | Điều phối nhân sự và năng lực phục vụ | Số đơn/ca, thời gian chờ |
| Mùa thấp điểm | Thử nghiệm ưu đãi có đối chứng | Doanh thu, lợi nhuận |

## 7. Đóng góp và kỹ năng
- Chuẩn bị dữ liệu đầu vào; xây dựng và diễn giải hai dashboard mùa vụ.
- Phát triển kỹ năng xác định KPI, phân tích chuỗi thời gian, trực quan hóa bằng Tableau và chuyển phát hiện dữ liệu thành đề xuất quản trị.
- Học cách kết nối nhu cầu khách hàng, kế hoạch tồn kho, marketing và điều phối vận hành.

## 8. Phạm vi kết quả

- Dự án học thuật về phân tích dữ liệu bán lẻ; phạm vi đóng góp được nêu tại mục 7.
- Các đề xuất vận hành là khuyến nghị từ phân tích, chưa được triển khai và đo lường thực tế.
- Repository hiện lưu phần mô tả và ảnh dashboard; dữ liệu và workbook gốc chưa công bố.




## 9. Kết luận

Phân tích kết quả kinh doanh Pawsy cho thấy tăng trưởng bền vững không chỉ phụ thuộc vào doanh thu mà còn vào cơ cấu lợi nhuận, giá trị khách hàng và khả năng đáp ứng nhu cầu theo thời gian. Các dashboard Tableau giúp chuyển hóa dữ liệu giao dịch thành những thông tin hữu ích, hỗ trợ định hướng tối ưu danh mục sản phẩm, chăm sóc khách hàng và phân bổ nguồn lực kinh doanh.
