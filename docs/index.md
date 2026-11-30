# 📖 PyDataClean Documentation

Chào mừng bạn đến với tài liệu chính thức của **PyDataClean** – thư viện Python siêu nhẹ giúp tự động hóa quá trình xử lý giá trị khuyết thiếu (Missing Values) và chuẩn hóa kiểu dữ liệu cho Pandas DataFrame chỉ trong 1 dòng lệnh.

Tài liệu được xây dựng và tổ chức theo chuẩn kiến trúc tài liệu **Diátaxis**, chia làm 4 góc nhìn phục vụ các nhu cầu khác nhau:

---

## 🧭 Cấu trúc tài liệu (Diátaxis Framework)

```text
docs/
├── index.md                  # Trang chủ giới thiệu
├── tutorials/
│   └── first-clean.md        # Miền 1: Tutorial (Từng bước nhập môn cho người mới)
├── how-to/
│   └── handle-custom-null.md # Miền 2: How-To (Giải quyết tác vụ xử lý giá trị Null riêng)
├── reference/
│   └── api-autocleaner.md    # Miền 3: Reference (Tra cứu thông số API, hàm, tham số)
└── explanation/
    └── architecture-design.md# Miền 4: Explanation (Giải thích lý do chọn thuật toán)
```

| Phân loại | Mục tiêu | Đối tượng hướng tới | Bắt đầu tại |
| :--- | :--- | :--- | :--- |
| **Tutorials** *(Hướng dẫn từng bước)* | Học tập qua thực hành, hướng tới người mới bắt đầu làm quen | Người mới tiếp cận thư viện | [first-clean.md](file:///Volumes/Data/Leon/SchoolStudy/DUT_Bachelor/Year4FirstTerm/OSS/BaiThucHanh11/Code/docs/tutorials/first-clean.md) |
| **How-To Guides** *(Hướng dẫn giải quyết vấn đề)* | Giải quyết một bài toán hoặc tình huống cụ thể trong công việc | Người đã biết cơ bản, cần giải quyết task cụ thể | [handle-custom-null.md](file:///Volumes/Data/Leon/SchoolStudy/DUT_Bachelor/Year4FirstTerm/OSS/BaiThucHanh11/Code/docs/how-to/handle-custom-null.md) |
| **Reference** *(Tài liệu tra cứu)* | Mô tả chi tiết kỹ thuật, tham số API, kiểu dữ liệu, ngoại lệ | Lập trình viên tra cứu khi viết code | [api-autocleaner.md](file:///Volumes/Data/Leon/SchoolStudy/DUT_Bachelor/Year4FirstTerm/OSS/BaiThucHanh11/Code/docs/reference/api-autocleaner.md) |
| **Explanation** *(Giải thích kiến trúc)* | Làm rõ bối cảnh, lý do thiết kế, thuật toán và đánh đổi kỹ thuật | Người muốn hiểu sâu về cách hoạt động bên trong | [architecture-design.md](file:///Volumes/Data/Leon/SchoolStudy/DUT_Bachelor/Year4FirstTerm/OSS/BaiThucHanh11/Code/docs/explanation/architecture-design.md) |

---

## ⚡ Bắt đầu nhanh (Quickstart)

Tạo môi trường ảo và cài đặt thư viện qua `uv`:

```bash
uv venv
uv pip install pydataclean
```

Chạy thử trong 1 dòng lệnh:

```python
from pydataclean import AutoCleaner
import pandas as pd

df = pd.DataFrame({"name": ["Alice", "Bob", None], "age": [25, None, 30]})
clean_df = AutoCleaner().fit_transform(df)
print(clean_df)
```
