# Kế hoạch Thực hiện Giai đoạn 2 – Tổng quan Nghiên cứu (Literature Review)

**Người thực hiện:** Châu Gia An – MSSV: `24520037`  
**Phối hợp cùng:** Nguyễn Nữ Trà Giang – MSSV: `24520418`  
**Đề tài đồ án (Hướng 2):** Dự báo số lượng đơn hàng theo ngày trên sàn thương mại điện tử Olist  
**Thời gian dự kiến:** Tuần 1 sau báo cáo tiến độ  
**Sản phẩm đầu ra:** Tài liệu tổng quan (đoạn văn chuẩn bị cho Mục 1 báo cáo IEEE) + Danh mục tài liệu tham khảo chuẩn IEEE

---

## 1. Yêu cầu của Giảng viên đối với phần Tổng quan (GĐ 2)

Theo `2026- HƯỚNG DẪN THỰC HIỆN ĐỒ ÁN MÔN MÁY HỌC THỐNG KÊ.pdf` (Hướng 2) và bảng kế hoạch của nhóm, phần tổng quan bài toán cần đáp ứng đầy đủ 4 tiêu chí sau:

1. **Phạm vi khảo sát (Trong nước & Quốc tế):**
   - Tìm hiểu tình hình nghiên cứu **trong nước** và **ngoài nước** về bài toán dự báo nhu cầu / số lượng đơn hàng thương mại điện tử (e-commerce demand / order forecasting).
2. **4 trụ cột nội dung bắt buộc phải phân tích cho mỗi công trình:**
   - **Các công bố:** Bài báo khoa học (IEEE, Springer, Elsevier, MDPI...), tạp chí trong nước hoặc nghiên cứu trên bộ dữ liệu TMĐT (đặc biệt là các nghiên cứu dùng dữ liệu Olist hoặc chuỗi thời gian bán lẻ).
   - **Thuật toán sử dụng:** Các nhóm phương pháp chính mà nhóm đang định hướng ở GĐ 3:
     1. Mô hình thống kê cổ điển (`ARIMA`, `SARIMA`, `SARIMAX`, `Holt-Winters`).
     2. Mô hình phân rã chuỗi thời gian (`Prophet`).
     3. Mô hình Học máy dạng bảng (`Ridge/ElasticNet`, `Random Forest`, `XGBoost`, `LightGBM`).
     4. Mô hình lai (`Hybrid Prophet + XGBoost`, `ARIMA + ML`, hoặc `Deep Learning` như `LSTM` để đối chiếu).
   - **Độ chính xác / Độ đo:** Ghi nhận kết quả thực nghiệm (`RMSE`, `MAE`, `MAPE`, `SMAPE`...) và điểm mạnh/hạn chế của từng hướng.
   - **Ứng dụng thực tế:** Cách các sàn TMĐT (Amazon, Shopee, Lazada, Tiki, Olist...) dùng kết quả dự báo để tối ưu tồn kho, điều phối kho bãi, nhân sự giao nhận và chiến dịch khuyến mãi.
3. **Quy chuẩn viết & Trích dẫn (Chuẩn bị cho báo cáo IEEE 5–6 trang):**
   - **Viết thành câu văn, đoạn văn mạch lạc, súc tích** (tránh liệt kê gạch đầu dòng khô không có dẫn nhập).
   - **Không đạo văn:** Tuyệt đối không chép quá 3 câu liên tục; phải diễn giải lại bằng văn phong của mình và dẫn nguồn đầy đủ.
   - **Quy tắc trích dẫn IEEE:** Chỉ đưa vào danh mục tài liệu tham khảo những bài **mình thực sự có đọc**, và mọi tài liệu trong danh mục **đều phải được trích dẫn `[1]`, `[2]`...** trong phần nội dung.

---

## 2. Các bước thực hiện chi tiết cho Châu Gia An

### Bước 1: Chốt phân chia phạm vi tìm kiếm với Trà Giang (Ngày 1)
- Thống nhất để không tìm trùng nguồn, ví dụ:
  - **Châu Gia An:** Tập trung khảo sát **nghiên cứu quốc tế (IEEE, ScienceDirect, Springer, arXiv)** về dự báo chuỗi thời gian TMĐT, mô hình `Prophet`, `XGBoost`, và hướng **mô hình lai (Hybrid)** + các bài liên quan trực tiếp đến **Olist**.
  - **Nguyễn Nữ Trà Giang:** Tập trung khảo sát **nghiên cứu trong nước** (Tạp chí KHCN, các trường ĐH tại Việt Nam về dự báo bán lẻ/TMĐT), nhóm mô hình thống kê (`SARIMAX`, `ARIMA`) và ứng dụng thực tế tại Việt Nam/quốc tế.
- Thống nhất một bảng theo dõi chung (Excel/Markdown) lưu thông tin các bài đã đọc.

### Bước 2: Tìm kiếm và chọn lọc nguồn tài liệu uy tín (Ngày 1 – Ngày 2)
- **Từ khóa tìm kiếm gợi ý:**
  - Quốc tế (Google Scholar, IEEE Xplore, ScienceDirect, Springer):
    - `"e-commerce" "order forecasting" OR "demand forecasting" "time series"`
    - `"Olist" "order" OR "sales" "forecasting" machine learning`
    - `"Prophet" "XGBoost" hybrid time series forecasting e-commerce`
    - `"SARIMAX" vs "XGBoost" daily demand forecasting`
  - Trong nước (Google Scholar, VJOL - Tạp chí KH&CN Việt Nam):
    - `"dự báo nhu cầu" "thương mại điện tử" học máy`
    - `"dự báo doanh số" OR "dự báo đơn hàng" chuỗi thời gian`
- **Tiêu chí lọc bài (mục tiêu cá nhân đọc kỹ 5–7 bài chất lượng, ghép nhóm thành ~10–12 tài liệu):**
  - Ưu tiên bài từ năm **2019–2026** (cộng thêm 1–2 bài nền tảng kinh điển như bài gốc về `Prophet` của Taylor & Letham 2018 hoặc `XGBoost` của Chen & Guestrin 2016 nếu cần dẫn phương pháp).
  - Có số liệu thực nghiệm rõ ràng (`RMSE`, `MAE`, `MAPE`), nêu rõ đặc trưng đầu vào và hạn chế của mô hình.

### Bước 3: Đọc hiểu & Tóm tắt có cấu trúc từng bài (Ngày 2 – Ngày 4)
Với mỗi bài đọc được, ghi chú ngắn gọn theo mẫu 6 ý để đảm bảo **mình hiểu và đọc thật**:
1. **Thông tin trích dẫn:** Tác giả, năm, tên bài, hội nghị/tạp chí, link/DOI.
2. **Bối cảnh & Dữ liệu:** Dự báo cấp độ nào (theo ngày/tuần, sàn TMĐT nào, độ dài chuỗi).
3. **Thuật toán & Đặc trưng:** Dùng mô hình gì, biến trễ (`lag`), biến lịch, sự kiện khuyến mãi?
4. **Kết quả & Độ đo:** `RMSE` / `MAE` / `MAPE` đạt bao nhiêu, mô hình nào thắng?
5. **Hạn chế tác giả nêu:** Ví dụ mô hình cây không ngoại suy xu hướng, chuỗi ngắn khó bắt mùa vụ năm...
6. **Liên hệ với đồ án Olist của nhóm:** Ý tưởng nào áp dụng được cho GĐ 3 (so sánh Baseline, SARIMAX, Prophet, XGBoost, Hybrid)?

### Bước 4: Tổng hợp thành bài viết Tổng quan (Related Work) & Chốt bảng so sánh (Ngày 5)
- Viết thành **2–3 đoạn văn hoàn chỉnh** (dự kiến chiếm khoảng **0.7 – 1.0 trang** trong file IEEE 2 cột ở GĐ 5):
  - **Đoạn 1 – Bối cảnh & Ứng dụng:** Tầm quan trọng của dự báo đơn hàng theo ngày trong TMĐT (quản trị tồn kho, logistics, giảm chi phí lưu kho/thiếu hàng) và thực trạng tại quốc tế/Việt Nam.
  - **Đoạn 2 – Các hướng thuật toán & Độ chính xác:** Tổng hợp từ phương pháp thống kê (`ARIMA`/`SARIMAX`, `Prophet`) đến học máy (`Random Forest`, `XGBoost`) và mô hình lai (`Hybrid`), lồng ghép trích dẫn `[1]`, `[2]`... và nêu rõ ưu/nhược điểm từng nhóm.
  - **Đoạn 3 – Khoảng trống nghiên cứu & Động lực của nhóm:** Chỉ ra thách thức trên chuỗi dữ liệu thực tế như Olist (chuỗi 595 ngày < 2 năm, không dừng, có biến động mạnh dịp Black Friday) $\rightarrow$ dẫn dắt tự nhiên sang lý do nhóm thực hiện benchmark đa mô hình và kiểm chứng ở GĐ 3.
- Lập 1 **Bảng tổng hợp so sánh các nghiên cứu liên quan** (cột: Tài liệu, Dữ liệu/Bối cảnh, Thuật toán, Độ đo chính, Kết luận rút ra) để dễ đưa vào báo cáo hoặc slide.

### Bước 5: Chuẩn hóa Danh mục Tài liệu tham khảo theo chuẩn IEEE (Ngày 6)
- Kiểm tra chéo 100%:
  - Mọi nguồn `[1]`, `[2]`... trong văn bản đều có trong danh mục cuối.
  - Mọi mục trong danh mục đều được nhắc tới ít nhất 1 lần trong phần văn bản.
- **Định dạng mẫu chuẩn IEEE:**
  - *Bài báo tạp chí:* `[1] A. B. Author, "Title of paper," Journal Name, vol. X, no. Y, pp. 1–10, Month Year.`
  - *Bài báo hội nghị:* `[2] C. D. Author, "Title of paper," in Proc. Conf. Name, City, Country, Year, pp. 100–105.`
  - *Bài liên quan Prophet/XGBoost (nếu trích dẫn):* Taylor & Letham (2018), Chen & Guestrin (2016).

---

## 3. Cấu trúc lưu trữ đề xuất trong `GD2/ChauGiaAn/`

Sau khi bắt đầu triển khai, bạn nên tổ chức các file trong thư mục này để dễ ghép với phần của Trà Giang ở cuối GĐ 2:

```text
GD2/ChauGiaAn/
├── PLAN_GD2_ChauGiaAn.md       # File kế hoạch này
├── notes_papers.md             # Ghi chú tóm tắt các bài báo đã đọc (theo mẫu 6 ý ở Bước 3)
├── tong_quan_nghien_cuu.md     # Bản viết hoàn chỉnh (đoạn văn mạch lạc + bảng so sánh)
└── references_ieee.txt         # Danh sách tài liệu tham khảo chuẩn IEEE đã kiểm tra chéo
```

---

## 4. Checklist hoàn thành Giai đoạn 2
- [ ] Thống nhất & ghép phần nghiên cứu trong nước với Nguyễn Nữ Trà Giang.
- [x] Đọc và tóm tắt đủ 7 nghiên cứu quốc tế uy tín (có DOI) về: Thống kê (`SARIMA`/`Prophet`), ML (`XGBoost`/`RF`), Hybrid và TMĐT/Olist (`notes_papers.md`).
- [x] Hoàn thiện đoạn văn tổng quan mạch lạc, tự diễn giải chuẩn báo cáo IEEE (`tong_quan_nghien_cuu.md`).
- [x] Tạo bảng tóm tắt so sánh các công bố (thuật toán, độ đo, kết quả, ứng dụng).
- [x] Kiểm tra chéo 100% trích dẫn `[1]..[7]` giữa bài viết và danh mục tài liệu tham khảo chuẩn IEEE (`references_ieee.txt`).
