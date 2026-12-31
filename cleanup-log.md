# Bài 6: Nhật ký giao agent dọn src/pricing.js từng bước

- Họ tên: nguyenbabie1
- Lớp: CNTT4
- Mô hình agent hiển thị trong ô trò chuyện của Antigravity (ghi "không thấy" nếu không có, ghi "tự dọn tay" nếu hết lượt): Gemini
- Mô hình quyền đang chọn (Request Review, Auto hay Turbo): Request Review

Mức AI: AI-2 (agent viết mã dọn; em đọc diff, chạy điểm dừng, tự commit).

Mỗi lần giao một bước là một dòng, kể cả bước đỏ phải `git restore`. Cột "Điểm dừng" ghi lệnh em tự chạy (trong dấu backtick) và điều thấy. Cột "Quyết định" ghi Commit hoặc Restore.

| Bước | Việc giao agent | `npm test` sau bước (tests, pass, fail) | Điểm dừng | Quyết định | Mã commit hoặc lệnh restore |
|---|---|---|---|---|---|
| 1 | Đặt tên rõ nghĩa cho các biến k, t, m, s và đổi == thành === | tests 15, pass 15, fail 0 | `npm test`, `git status --short`, `git diff --stat -- test/`, `git log --oneline -3`: xanh 15/15, chỉ đổi `src/pricing.js`, `test/` không đổi | Commit | `ca463a5` |
| 2 | Gom ba khối tính tiền theo kg của `calculatePrice` vào một bảng giá | tests 15, pass 15, fail 0 | `npm test`, `git status --short`, `git diff --stat -- test/`, `git log --oneline -3`: xanh 15/15, chỉ đổi `src/pricing.js`, `test/` không đổi | Commit | `db372eb` |
| 3 | Cho `invoiceLine` dùng chung bảng giá | tests 15, pass 15, fail 0 | `npm test`, `git status --short`, `git diff --stat -- test/`, `git log --oneline -3`: xanh 15/15, chỉ đổi `src/pricing.js`, `test/` không đổi | Commit | `c3e2a69` |

- Hộp hỏi xin quyền nào đã hiện ra, em chọn gì: Giữ chế độ Request Review; cho phép chạy `npm test` và lệnh kiểm tra `git status`/`git diff`; kiểm soát phạm vi chỉ sửa `src/pricing.js` và commit riêng từng bước sau khi xanh test.
- Agent có sửa `test/`, sửa tệp khác, hay tự commit không? Em kiểm bằng lệnh nào: Không sửa `test/` và không sửa tệp nào ngoài `src/pricing.js`. Đã kiểm bằng `git status --short`, `git diff --stat -- test/` (trống ở cả 3 bước) và `git log --oneline -6`.
