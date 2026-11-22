# Buổi 6 - Docker, Testing, CI

## Môi trường
- OS: Windows 11
- Docker version: Docker 29.2.1, Docker Compose v5.0.2
- Python / Node version: Python 3.12 (image Docker và CI); Node 22.12.0 (CI), Node 24.21.0 (máy local)

## Kết quả local
- `pytest backend/tests -q`: pass cả ở local (`python -m pytest backend/tests -q` trong `.venv`: 2 passed) và trên CI (job `backend`).
- `npm test`: pass (10 test `node:test`) cả ở local và trên CI.
- `npm run build`: pass cả ở local và trên CI.
- `docker compose up --build`: chạy được; Backend `healthy`, Frontend mở được ở `http://127.0.0.1:8080`.

## Một luồng tích hợp đã kiểm tra
- Request: đăng ký `WEB-01` cho sinh viên `22000004` qua `POST http://127.0.0.1:8080/api/enrollments`, sau đó hủy bằng `DELETE http://127.0.0.1:8080/api/enrollments/22000004/WEB-01`. `GET /health` ở cổng `8000` trả `{"status":"ok","database":"connected"}`.
- HTTP status: `POST` `201 Created`; `DELETE` `204 No Content`.
- SQL xác nhận: `enrollment_events` có `CREATED` (id `100016`) rồi `CANCELLED` (id `100017`) cho `WEB-01`; `SELECT * FROM enrollments WHERE student_id = '22000004'` chỉ còn `PY-01` (đăng ký có sẵn từ trước).

## Debug / AI
- Lỗi gặp phải: job `frontend` và `backend` trên CI đều đỏ ở lần chạy đầu.
- Bằng chứng đã xem (log GitHub Actions):
  - Frontend: `Could not find 'tests/api.test.mjs'`.
  - Backend: `ModuleNotFoundError: No module named 'backend'`, sau khi sửa tiếp là `RuntimeError: Thieu bien moi trường: DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD`.
- AI có ảnh hưởng đáng kể ở 3 trường hợp dưới đây (gợi ý, phần đã dùng và cách xác minh):

### Trường hợp 1: repository chưa có file `tests/api.test.mjs`
- Vấn đề: `npm test` trên CI đỏ vì `package.json` gọi `tests/api.test.mjs`, nhưng file này chưa có trong repository tại thời điểm chạy CI.
- Gợi ý AI: tạo file test cho hàm `api()` và mở rộng lên 10 tình huống (`200`, `201`, `204`, `404`, `409`, `422`, phản hồi không phải JSON, lỗi mạng, `AbortError`, lỗi không có `detail`), dựa trên các nhánh xử lý trong `api.js` và thông báo lỗi của `main.py`.
- Đã dùng: dùng cả 10 tình huống; thông báo lỗi mạng chỉ kiểm tra bằng mẫu `Backend/CORS` vì câu chữ trong `api.js` khác bản trong tài liệu.
- Xác minh: chạy `npm test` ở local (10/10 pass), rồi xem job `frontend` xanh trên CI.

### Trường hợp 2: lỗi import và biến môi trường ở job backend
- Vấn đề: `pytest` trên CI không import được `backend.app.main`, rồi `database.py` ném `RuntimeError` vì thiếu `DB_*`.
- Gợi ý AI: (a) sửa `database.py` để chỉ kiểm tra biến khi tạo kết nối, (b) dùng GitHub Variables cho `DB_*`, (c) ghi giá trị giả trong `ci.yml`.
- Đã dùng: chọn (c) cùng `PYTHONPATH`, không sửa `database.py`, giữ `pytest backend/tests -q` như mẫu của tài liệu. Không dùng (a) vì đổi hành vi fail-fast của ứng dụng. Không dùng (b) vì cần cấu hình ngoài repo và không truyền được cho pull request từ fork.
- Xác minh: đọc log từng lần chạy (lỗi chuyển từ `ModuleNotFoundError` sang `RuntimeError` rồi hết lỗi), job `backend` xanh trên CI.

### Trường hợp 3: kiểm tra tài liệu và cấu hình Docker
- Vấn đề: cần đối chiếu repo với yêu cầu của tài liệu Buổi 6.
- Gợi ý AI: thêm `.env.docker` vào `.gitignore`, đồng bộ Python 3.12 giữa `Dockerfile` và CI, và đổi `getCourses`/`getStudentHistory` trong `api.js` từ URL cố định `http://localhost:8000` sang `BASE_URL`.
- Đã dùng: dùng cả ba. Thay đổi `api.js` để bản Docker gọi `/api` qua cổng `8080` thay vì gọi thẳng cổng `8000`, dù hiện chưa component nào gọi hai hàm này.
- Xác minh: `git check-ignore -v backend/.env.docker` xác nhận file bị ignore; job `docker` trên CI build được image; chạy `docker compose up --build` ở local.

## Pull Request / CI
- PR: https://github.com/dangvinh06/coursehub-demo/pull/3
- CI run: pass (3 job `backend`, `frontend`, `docker` đều xanh). Các lần đỏ trước đó đã nêu ở mục Debug / AI.