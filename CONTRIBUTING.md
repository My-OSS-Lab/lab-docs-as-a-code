# Contributing Guide

Cảm ơn bạn đã quan tâm và đóng góp cho dự án! Tài liệu này hướng dẫn cách thiết lập môi trường phát triển, quy chuẩn commit và quy trình kiểm thử trước khi gửi Pull Request (PR).

## 1. Development Environment Setup

### 1.1. Clone repository

```bash
git clone <repository-url>
cd <project-directory>
```

### 1.2. Create virtual environment

Sử dụng `uv` để tạo môi trường Python độc lập cho dự án (cài đặt `uv` trước nếu máy chưa có):

```bash
uv venv
```

Kích hoạt virtual environment (tuỳ chọn nếu bạn dùng `uv run` để chạy lệnh):

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 1.3. Install dependencies

Cài đặt các dependencies cần thiết bằng `uv`:

```bash
uv pip install -r requirements.txt
```

Nếu dự án sử dụng file `requirements-dev.txt`, cài đặt thêm các dependencies phục vụ phát triển và kiểm thử:

```bash
uv pip install -r requirements-dev.txt
```

## 2. Commit Message Convention

Dự án áp dụng quy chuẩn **Conventional Commits** nhằm thống nhất lịch sử Git và giúp việc theo dõi thay đổi dễ dàng hơn.

Cấu trúc commit message:

```text
<type>: <description>
```

Các loại commit phổ biến:

| Type       | Description                                     |
| ---------- | ----------------------------------------------- |
| `feat`     | Thêm tính năng mới                              |
| `fix`      | Sửa lỗi                                         |
| `docs`     | Thay đổi hoặc bổ sung tài liệu                  |
| `refactor` | Tái cấu trúc mã nguồn, không thay đổi chức năng |
| `test`     | Thêm hoặc cập nhật kiểm thử                     |
| `chore`    | Công việc bảo trì, cấu hình hoặc công cụ        |

**Examples:**

```bash
git commit -m "feat: add user authentication"
git commit -m "fix: resolve invalid input validation"
git commit -m "docs: update installation instructions"
git commit -m "test: add unit tests for user service"
git commit -m "refactor: simplify repository implementation"
```

Lưu ý:

- Sử dụng tiếng Anh cho commit message.
- Mô tả ngắn gọn, rõ ràng và tập trung vào mục đích thay đổi.
- Sử dụng động từ nguyên mẫu sau dấu `:`.
- Không gộp nhiều thay đổi không liên quan vào cùng một commit.

## 3. Testing Requirements

Trước khi gửi Pull Request, contributor phải chạy toàn bộ test suite để đảm bảo các thay đổi không làm ảnh hưởng đến chức năng hiện có.

Chạy kiểm thử bằng `pytest` thông qua `uv`:

```bash
uv run pytest
```

Để hiển thị chi tiết từng test case:

```bash
uv run pytest -v
```

Nếu muốn kiểm tra mức độ bao phủ kiểm thử (khi đã cài `pytest-cov`):

```bash
uv run pytest --cov
```

**Requirements:**

- Tất cả test case phải chạy thành công trước khi gửi PR.
- Bổ sung hoặc cập nhật test case tương ứng khi thêm tính năng hoặc sửa lỗi.
- Không bỏ qua hoặc vô hiệu hóa test case chỉ để làm cho bộ kiểm thử vượt qua.

## 4. Pull Request Guidelines

Trước khi tạo Pull Request, hãy thực hiện các bước sau:

1. Đồng bộ nhánh làm việc với nhánh chính (`main` hoặc `develop`).
2. Kiểm tra và đảm bảo các thay đổi không chứa mã nguồn hoặc file không cần thiết.
3. Viết commit message theo Conventional Commits.
4. Chạy `uv run pytest` và đảm bảo toàn bộ test case đều thành công.
5. Tạo Pull Request với tiêu đề và mô tả rõ ràng về những thay đổi.

Một Pull Request tốt nên:

- Có phạm vi thay đổi rõ ràng.
- Mô tả mục đích và nội dung thay đổi.
- Đính kèm thông tin kiểm thử đã thực hiện.
- Tham chiếu đến Issue liên quan (nếu có).

---

Cảm ơn bạn đã đóng góp và giúp dự án ngày càng hoàn thiện!
