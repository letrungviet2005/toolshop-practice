# Toolshop Practice - Buổi 1

Bài thực hành Page Object Model với Python 3.12, pytest và Playwright.

Cài đặt bằng Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
Copy-Item .env.example .env
python tools/doctor.py
pytest tests/buoi1
```

Cấu hình URL qua BASE_URL, API_URL và ROUTE_PREFIX trong .env; biến môi trường trong terminal được ưu tiên. Không commit .env.

- pages/: locator và thao tác của từng trang.
- tests/buoi1/test_b1_spaghetti.py: 4 test mẫu trước khi áp dụng POM.
- tests/buoi1/test_b1_pom.py: 9 trường hợp kiểm thử B1.1-B1.7, gồm hai chiều sắp xếp giá.
- B1.8: đếm product-name để đối chiếu số vị trí cần sửa trước và sau POM; không có test bổ sung.

Repo cá nhân: https://github.com/letrungviet2005/toolshop-practice.

Remote `origin` trỏ đến repo cá nhân; `upstream` trỏ đến repo lớp.
Nhánh bài giải của lớp có tại `upstream/bai-giai`. Cập nhật riêng bài buổi 1 theo hướng dẫn:

```powershell
git fetch upstream
git diff HEAD upstream/bai-giai -- pages tests/buoi1/test_b1_pom.py
git checkout upstream/bai-giai -- pages tests/buoi1/test_b1_pom.py
```
