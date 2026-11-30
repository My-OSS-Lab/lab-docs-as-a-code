# 📚 Tham khảo API: `AutoCleaner`

> **Miền Diátaxis:** Reference (Tra cứu thông số kỹ thuật, chữ ký hàm, tham số và giá trị trả về)  
> **Module:** `pydataclean`  
> **Lớp:** `AutoCleaner`

---

## 1. Định nghĩa lớp

```python
class pydataclean.AutoCleaner(
    numeric_strategy: str = "median",
    categorical_strategy: str = "mode",
    detect_outliers: bool = True,
    outlier_method: str = "iqr",
    null_rules: Optional[Dict[str, Dict[str, Any]]] = None,
    missing_values: Optional[List[Any]] = None,
    copy: bool = True
)
```

Lớp chính chịu trách nhiệm phân tích schema, phát hiện ngoại lai (outliers), và tự động xử lý các giá trị khuyết thiếu trong Pandas DataFrame.

---

## 2. Tham số khởi tạo (`__init__`)

### `numeric_strategy`

- **Kiểu:** `str`, mặc định `"median"`
- **Lựa chọn hợp lệ:** `"median"`, `"mean"`, `"constant"`, `"drop"`
- **Mô tả:** Chiến lược mặc định dùng để điền giá trị khuyết thiếu cho các cột có kiểu dữ liệu số (`int64`, `float64`).

### `categorical_strategy`

- **Kiểu:** `str`, mặc định `"mode"`
- **Lựa chọn hợp lệ:** `"mode"`, `"constant"`, `"drop"`
- **Mô tả:** Chiến lược mặc định dùng để điền giá trị khuyết thiếu cho các cột chuỗi/phân loại (`object`, `string`, `category`).

### `detect_outliers`

- **Kiểu:** `bool`, mặc định `True`
- **Mô tả:** Có tự động phát hiện và đánh dấu/xử lý các điểm ngoại lai hay không (được thêm từ phiên bản 1.2.0 theo thuật toán IQR).

### `outlier_method`

- **Kiểu:** `str`, mặc định `"iqr"`
- **Lựa chọn hợp lệ:** `"iqr"`, `"zscore"`
- **Mô tả:** Thuật toán dùng để nhận diện ngoại lai. Mặc định là phương pháp khoảng tứ phân vị (Interquartile Range - IQR).

### `null_rules`

- **Kiểu:** `Optional[Dict[str, Dict[str, Any]]]`, mặc định `None`
- **Mô tả:** Từ điển định nghĩa các quy tắc xử lý riêng theo tên từng cột, ghi đè lên `numeric_strategy` và `categorical_strategy`.
- **Cấu trúc mẫu:**

  ```python
  {
      "col_name": {"action": "fill_constant", "value": 0}
  }
  ```

### `missing_values`

- **Kiểu:** `Optional[List[Any]]`, mặc định `None`
- **Mô tả:** Danh sách các ký hiệu hoặc chuỗi bổ sung cần coi là giá trị thiếu ngoài các giá trị chuẩn của Pandas (`NaN`, `None`). Ví dụ: `["?", "N/A", "--"]`.

### `copy`

- **Kiểu:** `bool`, mặc định `True`
- **Mô tả:** Nếu `True`, việc biến đổi sẽ tạo ra một bản sao DataFrame mới. Nếu `False`, thao tác sẽ thực hiện trực tiếp (in-place) để tiết kiệm bộ nhớ với tập dữ liệu lớn.

---

## 3. Các phương thức (Methods)

### `fit(df: pd.DataFrame) -> "AutoCleaner"`

Tính toán và học các thống kê cần thiết (trung vị, mode, tứ phân vị Q1/Q3) từ DataFrame đầu vào.

- **Tham số:**
  - `df` (`pandas.DataFrame`): DataFrame dữ liệu huấn luyện/gốc.
- **Trả về:**
  - `self` (`AutoCleaner`): Trả về chính instance của bộ lọc đã được khớp dữ liệu.
- **Ngoại lệ:**
  - `TypeError`: Nếu `df` không phải kiểu `pandas.DataFrame`.
  - `ValueError`: Nếu `df` rỗng (`df.empty == True`).

---

### `transform(df: pd.DataFrame) -> pd.DataFrame`

Áp dụng các tham số đã học từ phương thức `fit()` lên DataFrame mục tiêu để trả về dữ liệu đã làm sạch.

- **Tham số:**
  - `df` (`pandas.DataFrame`): DataFrame cần được làm sạch.
- **Trả về:**
  - `pandas.DataFrame`: DataFrame đã được xử lý khuyết thiếu và chuẩn hóa.
- **Ngoại lệ:**
  - `NotFittedError`: Nếu gọi `transform()` trước khi gọi `fit()`.

---

### `fit_transform(df: pd.DataFrame) -> pd.DataFrame`

Thực hiện đồng thời `fit()` và `transform()` trên cùng một DataFrame. Phương thức tiện ích tương thích với Scikit-Learn Pipeline.

- **Tham số:**
  - `df` (`pandas.DataFrame`): DataFrame cần khớp và biến đổi.
- **Trả về:**
  - `pandas.DataFrame`: Dữ liệu đã làm sạch hoàn chỉnh.

---

## 4. Thuộc tính (Attributes)

Sau khi gọi `fit()` hoặc `fit_transform()`, các thuộc tính sau sẽ khả dụng:

- `statistics_` (`Dict[str, Any]`): Lưu trữ các giá trị đại diện đã tính toán cho từng cột (ví dụ: trung vị của cột `age`).
- `outliers_summary_` (`Dict[str, int]`): Thống kê số lượng điểm ngoại lai phát hiện được trên từng cột số.
- `schema_` (`Dict[str, str]`): Kiểu dữ liệu chuẩn hóa của các cột sau khi phân tích.

---

## 5. Khả năng tương thích (Compatibility)

- **Python:** `>= 3.8`
- **Pandas:** Tương thích đầy đủ với Pandas `1.x` và `2.0+` (tối ưu hóa Copy-on-Write).
- **NumPy:** `>= 1.26.4` (đã vá lỗi tràn bộ nhớ đệm).
