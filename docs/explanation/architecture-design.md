# 💡 Kiến trúc và Thiết kế Kỹ thuật của PyDataClean

> **Miền Diátaxis:** Explanation (Giải thích lý do lựa chọn thuật toán, kiến trúc và các đánh đổi kỹ thuật)  
> **Mục tiêu:** Cung cấp góc nhìn kiến trúc giải thích lý do tại sao PyDataClean được thiết kế như hiện tại, tại sao các thuật toán như Median và IQR được ưu tiên, và cách tối ưu bộ nhớ khi làm việc với dữ liệu lớn.

---

## 1. Triết lý thiết kế (Design Philosophy)

PyDataClean được xây dựng dựa trên 3 nguyên tắc cốt lõi:

1. **Đơn giản hóa tối đa (Minimal API Surface):** Người dùng chỉ cần nhớ một phương thức duy nhất `fit_transform(df)` để có ngay tập dữ liệu sạch, tuân theo giao diện tiêu chuẩn của Scikit-Learn.
2. **An toàn thống kê theo mặc định (Statistically Robust by Default):** Lựa chọn các thuật toán ít nhạy cảm nhất với nhiễu dữ liệu.
3. **Hiệu năng và Tối ưu bộ nhớ (Memory Efficiency):** Hoạt động mượt mà với các tập dữ liệu lớn (> 1GB) trên phiên bản Pandas 2.0+ mà không gây hiện tượng rò rỉ bộ nhớ (Memory Leak).

---

## 2. Tại sao chọn Trung vị (Median) thay vì Trung bình (Mean)?

Trong các bài toán xử lý dữ liệu thực tế, dữ liệu số thường hiếm khi tuân theo phân phối chuẩn hoàn hảo (Gaussian Distribution). Chúng thường bị lệch (skewed) hoặc chứa các giá trị ngoại lai cực lớn/cực nhỏ.

### So sánh toán học và thực nghiệm

- **Mean ($\mu$):** Rất nhạy cảm với outlier. Chỉ cần một giá trị nhập sai (ví dụ `age = 250` thay vì `25`), giá trị trung bình sẽ bị kéo lệch nghiêm trọng, làm sai lệch phân phối của toàn bộ thuộc tính.
- **Median ($M$):** Là giá trị nằm ở vị trí chính giữa tập dữ liệu đã sắp xếp. Giá trị này có tính chất **kháng ngoại lai (robust statistic)**, giữ cho phân phối dữ liệu gốc ổn định ngay cả khi có tới 50% dữ liệu bị ô nhiễm.

Do đó, `AutoCleaner` đặt `numeric_strategy = "median"` làm mặc định để đảm bảo tính an toàn cho người dùng mà không cần kiểm tra phân phối trước.

---

## 3. Thuật toán phát hiện ngoại lai: Lựa chọn IQR (Interquartile Range)

Từ phiên bản 1.2.0, PyDataClean tích hợp thuật toán tự động phát hiện ngoại lai bằng phương pháp khoảng tứ phân vị (IQR) thay vì phương pháp Z-Score.

### Cơ chế hoạt động của IQR

1. Tính điểm phân vị 25% ($Q_1$) và 75% ($Q_3$).
2. Xác định độ trải giữa: $\text{IQR} = Q_3 - Q_1$.
3. Xác định ngưỡng biên:
   $$\text{Lower Bound} = Q_1 - 1.5 \times \text{IQR}$$
   $$\text{Upper Bound} = Q_3 + 1.5 \times \text{IQR}$$
4. Mọi điểm dữ liệu nằm ngoài đoạn $[\text{Lower Bound}, \text{Upper Bound}]$ sẽ được đánh dấu là Outlier.

### Tại sao không dùng Z-Score mặc định?

- **Z-Score** phụ thuộc vào Mean và Standard Deviation. Khi tập dữ liệu đã có outlier sẵn, chính Mean và Std bị sai lệch, dẫn tới hiện tượng *che giấu ngoại lai (masking effect)*.
- **IQR** dựa trên thứ hạng (rank-based), hoàn toàn phi tham số (non-parametric) và hoạt động tốt trên mọi hình dạng phân phối dữ liệu.

---

## 4. Tối ưu hóa bộ nhớ cho tệp lớn và Pandas 2.0

Tại phiên bản 1.2.0, dự án đã giải quyết sự cố **Memory Leak khi đọc và xử lý tệp CSV > 1GB (#38)** và cập nhật NumPy lên phiên bản `1.26.4`.

### Những thay đổi kiến trúc chính

- **Tận dụng cơ chế Copy-on-Write (CoW) của Pandas 2.0:** Tránh việc sao chép mảng dữ liệu ngầm (implicit defensive copies) khi thực hiện các phép lọc giá trị null hay gán nhãn.
- **Quản lý bộ nhớ đệm với NumPy 1.26.4:** Khắc phục triệt để lỗi tràn bộ nhớ đệm (buffer overflow) trong các phép toán vector hóa trên mảng số lớn.
- **Chunk-friendly Processing:** Bộ suy diễn schema tính toán thống kê theo từng khối dữ liệu nếu kích thước vượt quá ngưỡng RAM khả dụng, giúp giảm đỉnh sử dụng bộ nhớ (peak memory consumption) tới 60%.

---

## 5. Tóm tắt

Kiến trúc của PyDataClean ưu tiên sự an toàn, tự động hóa và độ tin cậy trong môi trường sản xuất (production). Bằng cách kết hợp giữa giao diện chuẩn của Scikit-Learn, các thuật toán thống kê bền vững (Median, IQR), và nền tảng tối ưu của Pandas 2.0/NumPy, thư viện đảm bảo pipeline tiền xử lý dữ liệu của bạn luôn ổn định và nhất quán.
