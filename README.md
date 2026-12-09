# Đồ án môn Học máy thống kê (DS102)

**Đề tài:** Dự báo số lượng đơn hàng theo ngày trên sàn thương mại điện tử Olist
**Hướng thực hiện:** Hướng 2 - Xây dựng hệ thống máy học với tập dữ liệu có sẵn

## Cấu trúc thư mục

```text
.
├── docs/                                        # Tài liệu môn học và hướng dẫn đồ án
│   ├── 2026- HƯỚNG DẪN THỰC HIỆN ĐỒ ÁN MÔN MÁY HỌC THỐNG KÊ.pdf
│   └── Chương 2_Quy trình thực hiện dự án máy học.pdf
├── data/
│   ├── raw/                                     # Dữ liệu gốc Olist (6 bảng CSV + 1 XLSX)
│   └── processed/                               # Chuỗi thời gian chuẩn hóa và các tập tách riêng
│       ├── olist_daily_full.csv                 # Toàn bộ 595 ngày (kèm cột split)
│       ├── train.csv                            # Tập Train: 420 ngày (05/01/2017 - 28/02/2018, 70.6%)
│       ├── val.csv                              # Tập Validation: 91 ngày (01/03/2018 - 30/05/2018, 15.3%)
│       └── test.csv                             # Tập Test: 84 ngày (31/05/2018 - 22/08/2018, 14.1%)
├── notebooks/
│   └── 01_Bao_cao_tien_do_EDA_va_Chia_tap.ipynb # Báo cáo tiến độ (Bước 1 - Bước 4)
├── outputs/
│   └── figures/                                 # Biểu đồ thống kê EDA (PNG, 150 DPI)
└── README.md
```
