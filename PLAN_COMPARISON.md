# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 18/19 | 16/19 |
| Số dòng của plan | 85 | 160 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Mức độ tách nhỏ (Số task: 3 vs 4) | Tự viết: `Task 1: Viết tiện ích chuẩn hóa chữ và lọc việc` · Agent: `Task 1: Chuẩn hóa chữ để tìm`, `Task 2: Đọc và kiểm tham số tìm, lọc`, `Task 3: Lọc danh sách việc` | Plan của agent tách riêng chuẩn hóa chữ (`src/utils/text.js`), kiểm tra tham số (`parseTaskFilter`) và lọc danh sách (`filterTasks`) thành 3 task độc lập nên dễ đọc diff và kiểm thử từng lớp hơn. Plan tự viết gộp cả 3 việc vào 1 file và 1 task nên gọn hơn nhưng mỗi lần duyệt diff phải xem nhiều logic hơn. |
| Độ phủ tiêu chí spec (18/19 vs 16/19) | Tự viết: `Task 2: Nối bộ lọc vào route GET /tasks` · Agent: `Task 4: Nối vào GET /tasks và cập nhật docs/api.md` | Plan tự viết liệt kê nhiều lệnh `scripts/try-request.js` riêng lẻ hơn ở `Task 2` nên đạt 18/19 tiêu chí có lệnh kiểm trực tiếp, trong khi `Task 4` của agent chỉ chọn 6 lệnh tiêu biểu ở mức HTTP và dồn phần còn lại sang kiểm hàm ở `Task 2` và `Task 3`. |
| Mức độ chi tiết của bối cảnh và ràng buộc (Số dòng: 85 vs 160) | Agent: phần `Global Constraints`, `Review Focus` và bước dừng đọc diff trong cả 4 task · Tự viết: `Task 1` đến `Task 3` | Plan của agent nêu rõ `Goal`, `Architecture`, `Global Constraints`, `Review Focus` (như chữ `đ`/`Đ`, ô tìm chỉ có khoảng trắng, việc chưa có hạn #4) và thêm bước "Dừng để Nam đọc diff (không commit)" sau mỗi task nên an toàn hơn khi giao cho agent làm từng bước. |

## 3. Kết luận

- Plan của agent chia nhỏ hơn với 4 task (160 dòng) so với 3 task (85 dòng) của plan tự viết, nhờ tách rõ chuẩn hóa chữ, đọc tham số và lọc danh sách nên mỗi bước dễ kiểm tra diff độc lập hơn.
- Cả hai plan đều có 0 task kiểm mơ hồ và 0 tham chiếu sai thứ tự, nhưng plan tự viết đạt độ phủ kiểm trực tiếp theo tiêu chí spec cao hơn (18/19 so với 16/19 của plan agent).
- Plan của agent trình bày rõ ràng hơn về câu báo lỗi cụ thể, các rủi ro ở mục `Review Focus` và điểm dừng sau mỗi task để người giao việc đọc diff.
- Lần sau mình tự viết plan sẽ tách riêng phần kiểm tra tham số với phần lọc danh sách thành 2 task độc lập giống plan của agent, đồng thời bổ sung mục `Review Focus` để đánh dấu trước các trường hợp biên dễ sai như chữ `đ`/`Đ` và việc chưa đặt hạn.
