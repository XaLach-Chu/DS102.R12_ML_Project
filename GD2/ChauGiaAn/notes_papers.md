# Ghi chú Tóm tắt Các Bài báo Quốc tế Đã Đọc (GĐ 2)

**Người thực hiện:** Châu Gia An – MSSV: `24520037`  
**Phạm vi:** Các công bố quốc tế nền tảng và thực nghiệm về dự báo nhu cầu / đơn hàng thương mại điện tử và bán lẻ (`Prophet`, `XGBoost`, `ARIMA/SARIMA`, mô hình tổ hợp/lai và bộ dữ liệu Olist).

---

## Bài [1]: Taylor & Letham (2018) – Nền tảng mô hình Prophet

1. **Thông tin trích dẫn:** S. J. Taylor and B. Letham, "Forecasting at Scale," *The American Statistician*, vol. 72, no. 1, pp. 37–45, Jan. 2018. DOI: `10.1080/00031305.2017.1380080`
2. **Bối cảnh & Dữ liệu:** Xây dựng hệ thống dự báo tự động ở quy mô lớn cho chuỗi thời gian kinh doanh (nhu cầu, lưu lượng sự kiện) vốn có nhiều chu kỳ mùa vụ (tuần, năm), ngày lễ đặc biệt, giá trị khuyết và các điểm đổi chiều xu hướng (changepoints).
3. **Thuật toán & Đặc trưng:** Đề xuất mô hình cộng tính phân rã (Generalized Additive Model – GAM) gồm 3 thành phần chính: xu hướng tuyến tính/logistic từng đoạn $g(t)$, mùa vụ chuỗi Fourier $s(t)$ và hiệu ứng ngày lễ/sự kiện $h(t)$, ước lượng bằng Stan.
4. **Kết quả & Độ đo:** Đánh giá qua kiểm định cuốn chiếu theo thời gian (Simulated Historical Forecasts – Rolling-Origin CV) với độ đo MAPE; cho kết quả ổn định, dễ giải thích và vượt các mô hình tự động cơ bản (như `auto.arima`, `ets`) trên nhiều chuỗi thời gian kinh doanh có sự kiện đột biến.
5. **Hạn chế:** Với chuỗi lịch sử ngắn dưới 2 năm (< 730 ngày), thành phần mùa vụ năm (`yearly_seasonality`) dễ bị thiếu dữ liệu nhận dạng và ước lượng thiếu ổn định; ngoài ra cấu trúc cộng tính đơn thuần khó nắm bắt các tương tác phi tuyến ngắn hạn trong phần dư.
6. **Liên hệ với đồ án Olist:** Là cơ sở lý thuyết trực tiếp để nhóm đưa `Prophet` vào nhóm mô hình phân rã ở GĐ 3, đồng thời giải thích lý do phải thận trọng với mùa vụ năm trên chuỗi Olist 595 ngày (< 2 năm) và kiểm tra phần dư để cân nhắc hướng lai (Hybrid).

---

## Bài [2]: Chen & Guestrin (2016) – Nền tảng thuật toán XGBoost

1. **Thông tin trích dẫn:** T. Chen and C. Guestrin, "XGBoost: A Scalable Tree Boosting System," in *Proc. 22nd ACM SIGKDD Int. Conf. Knowledge Discovery and Data Mining (KDD)*, San Francisco, CA, USA, Aug. 2016, pp. 785–794. DOI: `10.1145/2939672.2939785`
2. **Bối cảnh & Dữ liệu:** Thiết kế thuật toán tăng cường độ dốc cây quyết định (Gradient Boosted Decision Trees) hiệu năng cao cho dữ liệu dạng bảng quy mô lớn, dữ liệu thưa và nhiều đặc trưng tương tác phi tuyến.
3. **Thuật toán & Đặc trưng:** Cải tiến hàm mục tiêu có điều chuẩn $L_1 / L_2$ trên trọng số lá để kiểm soát overfitting, sử dụng xấp xỉ Taylor bậc hai, cơ chế xử lý dữ liệu khuyết tự động (sparsity-aware split finding) và tối ưu tính toán song song.
4. **Kết quả & Độ đo:** Đạt hiệu năng dẫn đầu trên hàng loạt bài toán hồi quy và phân loại bảng (trong đó có nhiều cuộc thi Kaggle về dự báo doanh số bán lẻ), tốc độ huấn luyện nhanh hơn đáng kể so với các cài đặt GBDT truyền thống.
5. **Hạn chế:** Vì bản chất dự báo của cây quyết định là tổ hợp trung bình các giá trị tại nút lá trong miền tập huấn luyện, XGBoost đứng độc lập không thể ngoại suy mượt xu hướng tăng/giảm vượt ra ngoài phạm vi lịch sử của tập Train.
6. **Liên hệ với đồ án Olist:** Là nền tảng cho mô hình `XGBoost` trên bộ 21 đặc trưng (`lag`, `rolling`, lịch, thuộc tính đơn) ở GĐ 3; đồng thời lý giải vì sao với chuỗi Olist không dừng có xu hướng tăng, nhóm cần kiểm tra hiện tượng lệch mức nền (bias) hoặc kết hợp khử xu hướng/mô hình lai.

---

## Bài [3]: Makridakis, Spiliotis & Assimakopoulos (2022) – Cuộc thi dự báo bán lẻ M5

1. **Thông tin trích dẫn:** S. Makridakis, E. Spiliotis, and V. Assimakopoulos, "M5 accuracy competition: Results, findings, and conclusions," *International Journal of Forecasting*, vol. 38, no. 4, pp. 1346–1364, Oct.–Dec. 2022. DOI: `10.1016/j.ijforecast.2021.11.013`
2. **Bối cảnh & Dữ liệu:** Nghiên cứu tổng kết cuộc thi dự báo bán lẻ chuẩn mực nhất hiện nay (M5), sử dụng dữ liệu bán hàng theo ngày của hệ thống Walmart (hơn 42,840 chuỗi thời gian phân cấp kèm biến giá, lịch và sự kiện đặc biệt).
3. **Thuật toán & Đặc trưng:** So sánh toàn diện giữa các mô hình thống kê cổ điển (`ARIMA`, `ETS`, `Naive`/`Seasonal Naive`), Học máy cây quyết định tăng cường (`LightGBM`, `XGBoost`), Deep Learning và các phương pháp kết hợp (Ensemble/Hybrid) sử dụng đặc trưng trễ (`lag`), trung bình trượt (`rolling`) và biến lịch/sự kiện.
4. **Kết quả & Độ đo:** Đánh giá theo WRMSSE (và đối chiếu RMSE/MAE); kết quả khẳng định nhóm **Gradient Boosted Trees (GBDT)** và các mô hình **kết hợp (Combination/Hybrid)** vượt trội rõ rệt so với các phương pháp thống kê đơn biến truyền thống nhờ tận dụng tốt biến ngoại sinh và quan hệ phi tuyến.
5. **Hạn chế:** Các mô hình học máy mạnh đòi hỏi kỹ thuật tạo đặc trưng cẩn thận (chọn cửa sổ lag/rolling phù hợp), tinh chỉnh siêu tham số kỹ và thiết lập đánh giá cuốn chiếu chặt chẽ để tránh học vẹt theo thời gian.
6. **Liên hệ với đồ án Olist:** Cung cấp bằng chứng khoa học vững chắc cho thiết kế thực nghiệm của nhóm ở GĐ 3–4: bắt buộc có Baseline (`Naive`/`Seasonal Naive`), so sánh đa họ mô hình (Thống kê vs ML cây vs Hybrid), và đánh giá bằng Rolling-Origin CV kèm phân tích đóng góp đặc trưng (Ablation Study).

---

## Bài [4]: Mitra et al. (2022) – So sánh mô hình ML và hướng lai trong bán lẻ đa kênh

1. **Thông tin trích dẫn:** A. Mitra, A. Jain, A. Kishore, and P. Kumar, "A Comparative Study of Demand Forecasting Models for a Multi-Channel Retail Company: A Novel Hybrid Machine Learning Approach," *Operations Research Forum*, vol. 3, no. 4, art. no. 58, Sep. 2022. DOI: `10.1007/s43069-022-00166-4`
2. **Bối cảnh & Dữ liệu:** Bài toán dự báo nhu cầu bán hàng theo tuần cho doanh nghiệp bán lẻ đa kênh nhằm hỗ trợ quản trị tồn kho và phân bổ nguồn lực giữa các cửa hàng, kết hợp dữ liệu bán hàng lịch sử và biến ngoại sinh (nhiệt độ khu vực, quy mô cửa hàng).
3. **Thuật toán & Đặc trưng:** So sánh các mô hình đơn lẻ gồm `Random Forest (RF)`, `XGBoost`, `Gradient Boosting`, `AdaBoost`, mạng nơ-ron (`ANN`) và đề xuất mô hình lai **`RF-XGBoost-LR`** (kết hợp hai mô hình cây với Hồi quy tuyến tính).
4. **Kết quả & Độ đo:** Đánh giá bằng `MAE`, `MSE`/`RMSE` và hệ số xác định $R^2$; kết quả thực nghiệm chứng minh mô hình lai `RF-XGBoost-LR` vượt trội hơn tất cả các mô hình học máy đứng độc lập trên các thước đo sai số chính.
5. **Hạn chế:** Nghiên cứu thực hiện ở tần suất tuần thay vì ngày, nên chưa phản ánh hết độ nhiễu cao và chu kỳ dao động mạnh theo từng thứ trong tuần như trên dữ liệu TMĐT cấp độ ngày.
6. **Liên hệ với đồ án Olist:** Gợi ý trực tiếp cho việc kết hợp điểm mạnh của mô hình tuyến tính (`Ridge`/`Linear Regression`) với mô hình cây (`Random Forest`, `XGBoost`) để giảm cả phương sai lẫn độ lệch khi dự báo nhu cầu đơn hàng.

---

## Bài [5]: Ratre & Jayaraj (2023) – So sánh trực tiếp ARIMA, Prophet và XGBoost

1. **Thông tin trích dẫn:** S. Ratre and J. Jayaraj, "Sales Prediction Using ARIMA, Facebook's Prophet and XGBoost Model of Machine Learning," in *Machine Learning, Image Processing, Network Security and Data Sciences (MIND 2021)*, Springer Nature Singapore, 2023, pp. 101–111. DOI: `10.1007/978-981-19-5868-7_9`
2. **Bối cảnh & Dữ liệu:** Nghiên cứu thực nghiệm dự báo doanh số bán lẻ theo ngày trên bộ dữ liệu Rossmann Store Sales nhằm hỗ trợ tối ưu kế hoạch nhập hàng và nhân sự bán hàng.
3. **Thuật toán & Đặc trưng:** So sánh trực tiếp 3 đại diện tiêu biểu cho 3 trường phái: mô hình thống kê cổ điển (`ARIMA`), mô hình phân rã cộng tính (`Prophet`) và mô hình cây tăng cường (`XGBoost`) với các đặc trưng ngày/tháng, khuyến mãi và lịch sử bán hàng.
4. **Kết quả & Độ đo:** Sử dụng độ đo `RMSE` làm tiêu chí so sánh chính (ví dụ `ARIMA` đạt RMSE = `739.06` trên tập thử nghiệm Rossmann); phân tích cho thấy `ARIMA` gặp khó khăn khi chuỗi có nhiều biến ngoại sinh và biến động phi tuyến, trong khi `Prophet` xử lý mùa vụ/ngày lễ tốt hơn và `XGBoost` khai thác hiệu quả đặc trưng đa biến.
5. **Hạn chế:** Bài báo dừng ở việc so sánh các mô hình đơn lẻ mà chưa kết hợp phân rã cấu trúc của `Prophet` với học phần dư phi tuyến của `XGBoost`, cũng chưa thực hiện kiểm định thống kê sai khác dự báo (như Diebold-Mariano).
6. **Liên hệ với đồ án Olist:** Khớp gần như hoàn toàn với danh sách mô hình benchmark của nhóm (Thống kê `SARIMAX` – Phân rã `Prophet` – Cây tăng cường `XGBoost`), đồng thời chỉ ra điểm nâng cấp của nhóm ở GĐ 3–4 (bổ sung kiểm định Diebold-Mariano và kiểm tra phần dư để đánh giá mô hình lai).

---

## Bài [6]: Huang, Chen & Yu (2022) – Dự báo chuỗi ngày trên chính dữ liệu Olist

1. **Thông tin trích dẫn:** J. Huang, Q. Chen, and C. Yu, "A New Feature Based Deep Attention Sales Forecasting Model for Enterprise Sustainable Development," *Sustainability*, vol. 14, no. 19, art. no. 12224, Sep. 2022. DOI: `10.3390/su141912224`
2. **Bối cảnh & Dữ liệu:** Nghiên cứu sử dụng trực tiếp bộ dữ liệu công khai **Olist Brazilian E-Commerce** (~100,000 đơn hàng giai đoạn 2016–2018), tổng hợp thành chuỗi thời gian theo ngày (500 điểm dữ liệu liên tục sau khi lọc vùng nhiễu) kèm các đặc trưng giao dịch và danh mục sản phẩm phục vụ quản trị chuỗi cung ứng bền vững.
3. **Thuật toán & Đặc trưng:** Trích xuất hệ thống đặc trưng giao dịch theo ngày từ các bảng quan hệ của Olist, đề xuất kiến trúc học sâu chú ý `TCN-Q-Reformer` và so sánh với các mô hình học máy/thống kê truyền thống (`MLR`, `SVM` và các biến thể lai).
4. **Kết quả & Độ đo:** Đánh giá đồng thời trên 3 thước đo chuẩn `RMSE`, `MAE` và `MAPE`; mô hình có khai thác đặc trưng giao dịch đa biến đạt sai số thấp hơn đáng kể so với các mô hình thống kê và hồi quy tuyến tính cơ sở.
5. **Hạn chế:** Các kiến trúc học sâu có cơ chế chú ý (`Transformer`/`Reformer`) đòi hỏi chi phí tính toán cao, khó giải thích trực tiếp đóng góp từng đặc trưng và dễ quá khớp khi chuỗi ngày của Olist chỉ có khoảng 500–600 quan sát.
6. **Liên hệ với đồ án Olist:** Xác nhận cách tiền xử lý chuẩn trên bộ dữ liệu Olist (cắt bỏ nhiễu biên để tạo chuỗi ngày liên tục, tổng hợp đặc trưng giao dịch từ các bảng quan hệ và dùng bộ 3 thước đo `RMSE`, `MAE`, `MAPE`), đồng thời củng cố lý do nhóm chọn các mô hình Học máy thống kê gọn nhẹ, dễ giải thích và phù hợp quy mô 595 ngày thay vì Deep Learning phức tạp.

---

## Bài [7]: Ni, Huang & Fu (2025) – Khung lai Stacking kết hợp GBDT và SARIMA trong TMĐT

1. **Thông tin trích dẫn:** L. Ni, Z. Huang, and N. Fu, "A Stacking-Based Fusion Framework for Dynamic Demand Forecasting in E-Commerce," *Mathematics*, vol. 13, no. 21, art. no. 3436, Oct. 2025. DOI: `10.3390/math13213436`
2. **Bối cảnh & Dữ liệu:** Giải quyết bài toán dự báo nhu cầu động trong thương mại điện tử hiện đại (chịu ảnh hưởng mạnh của các đợt bùng nổ đơn hàng theo mùa vụ, sự kiện bán hàng và vận hành kho bãi).
3. **Thuật toán & Đặc trưng:** Đề xuất khung tích hợp `Stacking` gồm các mô hình cây tăng cường (`XGBoost`, `LightGBM`, `CatBoost`) làm bộ học cơ sở được tinh chỉnh siêu tham số qua Grid Search + Cross-Validation, kết hợp với mô hình thống kê `SARIMA` để học đồng thời thành phần phụ thuộc thời gian/phần dư mùa vụ.
4. **Kết quả & Độ đo:** Đánh giá bằng `RMSE`, `MAE`, `MAPE` và $R^2$; khung lai Stacking đạt sai số `RMSE` và `MAE` thấp hơn mọi mô hình đơn lẻ (`SARIMA` hay từng mô hình cây riêng biệt), đồng thời đạt độ tương đồng cosine trung bình `0.986` giữa chuỗi dự báo và thực tế, cho thấy độ ổn định cao trước biến động nhu cầu.
5. **Hạn chế:** Cấu trúc xếp tầng nhiều mô hình boosting + SARIMA làm tăng độ phức tạp triển khai và thời gian huấn luyện, đòi hỏi quy trình kiểm định chéo chặt chẽ để tránh quá khớp lớp meta-learner.
6. **Liên hệ với đồ án Olist:** Là minh chứng mới nhất (2025) cho xu hướng kết hợp mô hình chuỗi thời gian thống kê (`SARIMA`/`Prophet`) với nhóm cây tăng cường (`XGBoost`) trong dự báo nhu cầu TMĐT, định hướng trực tiếp cho bước kiểm tra tự tương quan phần dư và đánh giá mô hình lai ở GĐ 3–4 của nhóm.
