# 🚀 PyDataClean: Thư viện làm sạch dữ liệu tự động cho Python

![CI Status](https://github.com/My-OSS-Lab/lab-docs-as-a-code/actions/workflows/docs-ci.yml/badge.svg)
![Coverage](https://img.shields.io/badge/coverage-95%25-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![PyPI Version](https://img.shields.io/badge/pypi-v1.2.0-orange)

PyDataClean là thư viện Python siêu nhẹ giúp tự động hóa quá trình xử lý giá trị khuyết thiếu (Missing Values) và chuẩn hóa kiểu dữ liệu cho Pandas Dataframe trong 1 dòng lệnh.

## ⚡ QuickStart (Minimal Working Example - MWE)

```python
from pydataclean import AutoCleaner
import pandas as pd

# 1. Khởi tạo dữ liệu mẫu
df = pd.DataFrame({"name": ["Alice", "Bob", None], "age": [25, None, 30]})

# 2. Xử lý làm sạch tự động trong 1 dòng lệnh
clean_df = AutoCleaner().fit_transform(df)

print(clean_df)
```

## 📦 Cài đặt

```bash
uv venv
uv pip install pydataclean
```

## 📚 Tài liệu chi tiết

Đọc tài liệu đầy đủ tại: <https://my-org.github.io/pydataclean/>

## 🤝 Đóng góp

Vui lòng đọc CONTRIBUTING.md trước khi gửi Pull Request.

## 📜 Giấy phép

Dự án được phát hành theo giấy phép MIT License.
