# mini-project-HR-Analytics-Excel-Dashboard
# 📊 Phân tích nghỉ việc nhân sự & Dashboard tương tác (Excel)

## 1. Tổng quan dự án
Mini-project phân tích dữ liệu nhân sự dựa trên bộ dữ liệu **IBM HR Analytics (1.470 nhân sự)** nhằm tìm ra các nhóm nhân sự có rủi ro nghỉ việc cao và đề xuất giải pháp giữ chân nhân sự cho phòng Nhân sự (HR).

- **Công cụ sử dụng:** **Microsoft Excel** (Power Query để làm sạch & biến đổi dữ liệu, kết hợp Pivot Table, biểu đồ cột, Slicer lọc tương tác và KPI Cards)
- **Tỷ lệ nghỉ việc toàn công ty:** **16,1%** (237 / 1.470 nhân sự)

## 2. Giao diện Dashboard
![Giao diện HR Analytics Dashboard](HR-Analytics-Excel-Dashboard/dashboard_preview.png)

## 3. Quy trình xử lý & Cấu trúc các sheet trong file Excel
- **`Power Query (ETL)`**: Kết nối dữ liệu gốc, kiểm tra chất lượng dữ liệu (*Data Quality*), xử lý giá trị thiếu/trùng lặp, chuẩn hóa kiểu dữ liệu và tạo các cột phân nhóm điều kiện (`Tenure_Group`, `Income_Group`) trước khi tải ra bảng tính.
- **`clean_dataset`**: Bảng dữ liệu sạch đầu ra từ Power Query (1.470 dòng), sẵn sàng phục vụ tính toán và tổng hợp.
- **`kpi_summary`**: Bảng tính các chỉ số theo nhóm thu nhập và công cụ tra cứu nhanh thông tin nhân sự theo mã ID.
- **`Pivot_Analysis`**: Các bảng Pivot tổng hợp tỷ lệ nghỉ việc theo từng chiều phân tích để cấp dữ liệu cho biểu đồ và Slicer.
- **`Dashboard`**: Trang tổng quan gồm dải thẻ KPI, 4 biểu đồ phân tích theo nhóm thu nhập, phòng ban, chức danh và thâm niên; cụm Slicer lọc tương tác (`Department`, `JobRole`, `Tenure_Group`, `OverTime`, `Gender`) cùng hộp *Key Insights & Recommendations*.
- **`data_notes`**: Ghi chú nguồn dữ liệu, quy ước tính toán chỉ số và các lưu ý khi đọc kết quả phân tích.

## 4. Kết luận chính & Đề xuất cho HR
- **Phòng ban & chức danh:** Phòng **Sales** có tỷ lệ nghỉ việc cao nhất (**20,63%**), nổi bật nhất ở vị trí **Sales Representative** (**39,76%**).
- **Thu nhập & thâm niên:** Nhóm lương **< 3.000/tháng** ghi nhận tỷ lệ nghỉ việc **28,6%**; nhóm thâm niên **< 2 năm** có tỷ lệ nghỉ việc cao nhất (**34,88%**), sau đó giảm dần khi gắn bó lâu hơn.
- **Đề xuất hành động:** Rà soát lại cơ chế lương, hoa hồng và KPI cho đội ngũ *Sales Representative* cũng như nhóm thu nhập thấp; tăng cường đào tạo hội nhập (*onboarding*) và kèm cặp (*mentoring*) trong 2 năm đầu tiên.
  
## 5. Hướng dẫn xem & sử dụng file
- **Xem nhanh trực quan:** Xem ảnh giao diện ở mục *2. Giao diện Dashboard* hoặc mở trực tiếp sheet **`Dashboard`** trong file Excel.
- **Tải & mở file Excel:** Vào thư mục `HR-Analytics-Excel-Dashboard`, bấm vào file `HR_Analytics_Attrition_Dashboard.xlsx` rồi chọn **Download** (hoặc **View raw**), sau đó mở bằng Microsoft Excel (nên dùng Excel bản có hỗ trợ đầy đủ **Power Query** và **Slicer** để thao tác mượt nhất).
- **Trải nghiệm tương tác:** Bấm vào các nút trên cụm **Slicer** (`Department`, `JobRole`, `Tenure_Group`, `OverTime`, `Gender`) để lọc dữ liệu động trên các biểu đồ Pivot; bấm biểu tượng phễu có dấu gạch chéo ở góc trên mỗi Slicer để xóa bộ lọc và quay về trạng thái ban đầu.
