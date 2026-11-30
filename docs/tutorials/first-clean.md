# 🎓 Làm sạch tập dữ liệu đầu tiên với PyDataClean

> **Miền Diátaxis:** Tutorial (Hướng dẫn từng bước dành cho người mới)  
> **Mục tiêu:** Giúp bạn làm quen với PyDataClean, cài đặt thư viện và thực hiện pipeline làm sạch dữ liệu đầu tiên từ DataFrame chứa giá trị khuyết thiếu.

---

## 1. Yêu cầu tiên quyết

Đảm bảo bạn đã cài đặt `uv`, Python (phiên bản `>= 3.8`) và Pandas (`>= 2.0`).

Tạo môi trường ảo và cài đặt `pydataclean` bằng `uv`:

```bash
uv venv
uv pip install pydataclean
```

---

## 2. Bước 1: Chuẩn bị dữ liệu mẫu

Hãy bắt đầu bằng việc tạo một DataFrame chứa các dữ liệu thường gặp trong thực tế: giá trị số thiếu (`None`/`NaN`), chuỗi rỗng và kiểu dữ liệu chưa đồng nhất.

Tạo file `tutorial_demo.py` và dán đoạn mã sau:

```python
import pandas as pd
import numpy as np

# Tạo DataFrame mẫu mô phỏng dữ liệu khách hàng chưa làm sạch
raw_data = {
    "customer_id": [101, 102, 103, 104],
    "name": ["Alice", "Bob", None, "David"],
    "age": [25, np.nan, 30, 22],
    "income": [50000.0, 62000.0, None, 48000.0]
}

df = pd.DataFrame(raw_data)
print("--- Dữ liệu gốc ban đầu ---")
print(df)
print("\nSố lượng giá trị null ban đầu:")
print(df.isnull().sum())
```

---

## 3. Bước 2: Khởi tạo và sử dụng AutoCleaner

PyDataClean cung cấp lớp `AutoCleaner` theo chuẩn giao diện `fit_transform` quen thuộc.

Bổ sung các dòng sau vào file `tutorial_demo.py`:

```python
from pydataclean import AutoCleaner

# Khởi tạo instance AutoCleaner với cấu hình mặc định
cleaner = AutoCleaner()

# Thực hiện làm sạch và chuẩn hóa dữ liệu
clean_df = cleaner.fit_transform(df)

print("\n--- Dữ liệu sau khi làm sạch ---")
print(clean_df)
print("\nSố lượng giá trị null sau làm sạch:")
print(clean_df.isnull().sum())
```

---

## 4. Bước 3: Quan sát kết quả

Chạy script trên terminal bằng `uv`:

```bash
uv run python tutorial_demo.py
```

**Kết quả thu được:**

- Các cột dạng số như `age` và `income` đã được tự động điền giá trị khuyết (mặc định theo trung vị hoặc trung bình của cột).
- Các cột phân loại/chuỗi như `name` được điền giá trị đại diện (mặc định là giá trị xuất hiện nhiều nhất hoặc nhãn `"Unknown"`).
- Toàn bộ dữ liệu sạch sẵn sàng đưa vào mô hình phân tích hoặc Machine Learning mà không phát sinh ngoại lệ `NaN`.

---

## 5. Tiếp theo là gì?

Chúc mừng bạn đã hoàn thành pipeline làm sạch dữ liệu đầu tiên! Tiếp theo, bạn có thể tham khảo:

- Cần tự định nghĩa cách xử lý null cho từng cột? Đọc [How-To: Xử lý giá trị Null riêng](file:///Volumes/Data/Leon/SchoolStudy/DUT_Bachelor/Year4FirstTerm/OSS/BaiThucHanh11/Code/docs/how-to/handle-custom-null.md).
- Tra cứu danh sách các tham số của AutoCleaner? Xem [Reference: API AutoCleaner](file:///Volumes/Data/Leon/SchoolStudy/DUT_Bachelor/Year4FirstTerm/OSS/BaiThucHanh11/Code/docs/reference/api-autocleaner.md).
