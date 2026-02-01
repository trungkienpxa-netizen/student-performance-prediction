# Student Performance Prediction

Dự án này tập trung vào việc dự đoán điểm số học tập của sinh viên bằng các phương pháp học máy có giám sát.  
Mục tiêu là phân tích mức độ ảnh hưởng của các yếu tố học tập, hành vi và lối sống đến kết quả thi, từ đó xây dựng mô hình hồi quy có độ chính xác cao.

## Tổng quan dự án
- Thực hiện khám phá dữ liệu, làm sạch và phân tích đặc trưng.
- Xây dựng và so sánh nhiều mô hình hồi quy khác nhau.
- Áp dụng kỹ thuật tạo đặc trưng đa thức để mô hình hóa các mối quan hệ phi tuyến.
- Đánh giá hiệu năng mô hình bằng các chỉ số hồi quy tiêu chuẩn.

## Kết quả
Mô hình tốt nhất đạt được:
- R² ≈ 0.88 trên tập kiểm tra
- RMSE ≈ 3.1
- MAE ≈ 2.4

## Cấu trúc thư mục
- `ProjectML.ipynb`: Notebook chính chứa toàn bộ quá trình phân tích, huấn luyện và đánh giá mô hình.
- `README.md`: Tài liệu mô tả dự án.
- `.gitignore`: Cấu hình các tệp không theo dõi bởi Git.

## Công nghệ sử dụng
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
