# Plan: Tìm kiếm và lọc danh sách việc (tự viết)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Viết tiện ích chuẩn hóa chữ và lọc việc

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `cleanTitle`, `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`).
- Produces: `normalizeQueryText(text) -> string`, `validateAndFilterTasks(tasks, query) -> { tasks } | { error }`.

- [ ] **Step 1: Viết `normalizeQueryText(text)` trong `src/utils/task-filter.js`**
Dùng `cleanTitle`, chuyển chữ thường, đổi `đ`/`Đ` thành `d`, bỏ dấu bằng `normalize('NFD')`.
- [ ] **Step 2: Viết `validateAndFilterTasks(tasks, query)`**
Kiểm tra tên tham số chỉ nằm trong `q`, `done`, `assignee_id`, `due_from`, `due_to`. Kiểm tra `done`, `assignee_id`, `due_from`, `due_to` và điều kiện `due_from <= due_to`. Nếu hợp lệ thì lọc theo `AND`, bỏ việc `due_date === null` khi lọc theo hạn.
- [ ] **Step 3: Kiểm tra hàm lọc**

Run: `node -e "const tasks = require('./data/tasks.json'); const { validateAndFilterTasks } = require('./src/utils/task-filter'); console.log(validateAndFilterTasks(tasks, new URLSearchParams('q=dang nhap')).tasks.map(t => t.id)); console.log(validateAndFilterTasks(tasks, new URLSearchParams('q=dat phong')).tasks.map(t => t.id)); console.log(validateAndFilterTasks(tasks, new URLSearchParams('assignee_id=3&done=false')).tasks.map(t => t.id)); console.log(validateAndFilterTasks(tasks, new URLSearchParams('due_from=2026-12-10&due_to=2026-12-14')).tasks.map(t => t.id)); console.log(validateAndFilterTasks(tasks, new URLSearchParams('assignee=3')).error);"`
Expected: `[ 1, 5 ]`, `[ 4 ]`, `[ 5 ]`, `[ 2, 3, 5 ]`, và một chuỗi báo lỗi tham số không hỗ trợ.

### Task 2: Nối bộ lọc vào route GET /tasks

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `validateAndFilterTasks` (Task 1), `readTasks` (`src/store.js`), `sendJson`, `sendError` (`src/utils/http.js`).
- Produces: `handleListTasks` trả HTTP 200 với mảng việc đã lọc hoặc HTTP 400 mã `INVALID_QUERY`.

- [ ] **Step 1: Cập nhật `handleListTasks`**
Gọi `validateAndFilterTasks(readTasks(), query)`. Nếu có `error` thì gọi `sendError(res, 400, 'INVALID_QUERY', result.error)`; ngược lại gọi `sendJson(res, 200, result.tasks)`.
- [ ] **Step 2: Kiểm tra API qua `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"`
Expected: `HTTP 200`, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: `HTTP 200`, đủ 6 việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`
Expected: `HTTP 200`, `[]`.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`
Expected: `HTTP 200`, việc #3.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`
Expected: `HTTP 200`, việc #1, #2, #3, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: `HTTP 200`, `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

### Task 3: Cập nhật tài liệu API và kiểm tra hồi quy

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Hành vi mới của `handleListTasks` (Task 2).
- Produces: Dòng `GET /tasks` trong `docs/api.md` ghi đủ 5 tham số, quy tắc lọc và lỗi `INVALID_QUERY`.

- [ ] **Step 1: Sửa bảng API ở dòng `GET /tasks` trong `docs/api.md`**
- [ ] **Step 2: Chạy kiểm tra tên, test và trạng thái dữ liệu**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

Run: `git status --short data/`
Expected: không in gì
