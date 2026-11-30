# 🛠️ Cách cấu hình chiến lược xử lý giá trị Null tùy biến

> **Miền Diátaxis:** How-To Guide (Hướng dẫn giải quyết bài toán cụ thể)  
> **Mục tiêu:** Cung cấp giải pháp định cấu hình các chiến lược thay thế (imputation strategies) khác nhau cho từng cột cụ thể hoặc theo nhóm kiểu dữ liệu.

---

## 1. Bối cảnh bài toán

Theo mặc định, `AutoCleaner` tự động suy diễn chiến lược làm sạch chung cho toàn bộ tập dữ liệu (ví dụ: dùng `median` cho dữ liệu số, `mode` cho phân loại). Tuy nhiên, trong thực tế bạn thường gặp các yêu cầu nghiệp vụ chuyên biệt:

- Điền cột điểm số (`score`) bằng một hằng số xác định (ví dụ: `0.0`).
- Điền cột giá trị tiền tệ (`salary`) bằng trung vị (`median`) để tránh ảnh hưởng của ngoại lai.
- Điền cột ngày tháng (`join_date`) bằng phương pháp nội suy trước/sau (`bfill` hoặc `ffill`).
- Loại bỏ các dòng nếu cột định danh chính (`user_id`) bị thiếu.

---

## 2. Giải pháp: Sử dụng tham số `strategy` và `custom_rules`

Bạn có thể truyền cấu hình tùy biến thông qua tham số khởi tạo của `AutoCleaner`.

### Ví dụ mã nguồn

```python
import pandas as pd
import numpy as np
from pydataclean import AutoCleaner

# 1. Tập dữ liệu mô phỏng
data = {
    "user_id": [1, 2, np.nan, 4, 5],
    "department": ["IT", "HR", "IT", None, "Sales"],
    "salary": [1000, 1200, 1100, None, 5000],
    "bonus": [100, None, 150, None, 200]
}
df = pd.DataFrame(data)

# 2. Định nghĩa quy tắc xử lý riêng biệt cho từng cột
custom_null_rules = {
    "user_id": {"action": "drop"},                 # Xóa hàng nếu thiếu user_id
    "department": {"action": "fill_constant", "value": "Chưa phân bổ"}, # Điền nhãn cố định
    "salary": {"action": "fill_median"},          # Điền giá trị trung vị chống lệch
    "bonus": {"action": "fill_constant", "value": 0} # Điền 0 nếu không có thưởng
}

# 3. Khởi tạo AutoCleaner với chiến lược tùy biến
cleaner = AutoCleaner(null_rules=custom_null_rules)

# 4. Thực thi biến đổi
cleaned_df = cleaner.fit_transform(df)

print("Kết quả sau xử lý theo quy tắc tùy biến:")
print(cleaned_df)
```

---

## 3. Các chiến lược (Actions) được hỗ trợ

| Action | Mô tả chi tiết | Tham số kèm theo |
| :--- | :--- | :--- |
| `"fill_mean"` | Điền bằng giá trị trung bình cộng | Không |
| `"fill_median"` | Điền bằng giá trị trung vị (khuyên dùng khi có outlier) | Không |
| `"fill_mode"` | Điền bằng giá trị có tần suất xuất hiện cao nhất | Không |
| `"fill_constant"` | Điền bằng một giá trị cố định cụ thể | `value` (bắt buộc) |
| `"drop"` | Xóa các hàng có chứa giá trị thiếu tại cột này | Không |
| `"ffill"` / `"bfill"` | Truyền giá trị liền trước / liền sau | Không |

---

## 4. Xử lý các chuỗi đại diện giá trị Null (Custom Missing Values)

Nếu tệp dữ liệu của bạn có các chuỗi như `"N/A"`, `"missing"`, `"?"`, `"-"` chưa được nhận diện là `np.nan`:

```python
cleaner = AutoCleaner(
    missing_values=["N/A", "missing", "?", "-"],
    null_rules={"salary": {"action": "fill_median"}}
)
cleaned_df = cleaner.fit_transform(df)
```

---

## 5. Tài liệu liên quan

- Để tra cứu toàn bộ các tham số của hàm khởi tạo, vui lòng xem [Reference: API AutoCleaner](file:///Volumes/Data/Leon/SchoolStudy/DUT_Bachelor/Year4FirstTerm/OSS/BaiThucHanh11/Code/docs/reference/api-autocleaner.md).
- Để hiểu tại sao `median` được ưu tiên hơn `mean`, vui lòng đọc [Explanation: Architecture & Design](file:///Volumes/Data/Leon/SchoolStudy/DUT_Bachelor/Year4FirstTerm/OSS/BaiThucHanh11/Code/docs/explanation/architecture-design.md).
