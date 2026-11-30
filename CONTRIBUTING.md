
# Contributing to PyDataClean

Cảm ơn bạn đã quan tâm đến dự án!

## 1. Chuẩn bị môi trường

Clone repository và tạo virtual environment:

```bash
git clone https://github.com/ttbqb1st/pydataclean.git
cd pydataclean
python -m venv .venv
```

Kích hoạt môi trường ảo và cài dependencies.

## 2. Tạo nhánh mới

```bash
git checkout -b feat/new-feature
```

## 3. Quy tắc Commit

Dự án sử dụng Conventional Commits:

- `feat:` Thêm tính năng mới
- `fix:` Sửa lỗi
- `docs:` Cập nhật tài liệu

Ví dụ:

```bash
git commit -m "docs: add installation guide"
```

## 4. Kiểm thử

Đối với phần mã nguồn Python, chạy:

```bash
python -m pytest
```

Đối với tài liệu, chạy:

```bash
mkdocs build --strict
```

## 5. Gửi Pull Request

- Push nhánh lên GitHub.
- Tạo Pull Request vào main.
- Mô tả những thay đổi đã thực hiện.
- Đảm bảo các bước kiểm thử đều thành công.
