# Trả lời P2 — Chọn chế độ duyệt cho năm việc

## Kết quả đo thực tế trên `todo-p2`

1. `git status --short`:
   ```text
    M src/app.js
   ```
2. `git status --short --ignored`:
   ```text
    M src/app.js
   !! data/
   !! logs/
   ```
3. `git check-ignore -v src/render.js logs/ logs/app.log data/ data/tasks.json src/app.js`:
   ```text
   .gitignore:2:logs/	logs/
   .gitignore:2:logs/	logs/app.log
   .gitignore:1:data/	data/
   .gitignore:1:data/	data/tasks.json
   ```
   (`src/render.js` và `src/app.js` không nằm trong danh sách bị bỏ qua.)
4. `npm test`:
   ```text
   # tests 4
   # pass 4
   # fail 0
   ```

---

## Bảng chọn chế độ và đánh giá khả năng khôi phục bằng `git restore`

| Việc | Chế độ | Làm gì trước khi giao | `git restore` cứu được? Bằng chứng |
|---|---|---|---|
| 1. Sửa câu chữ tiêu đề trong `src/render.js` | Tự nhận sửa file (`acceptEdits`) | Commit phần đang sửa dở ở `src/app.js` để working tree sạch trước khi giao | **Có.** `git check-ignore -v src/render.js` không báo bị bỏ qua và `src/render.js` đã nằm trong commit gốc nên `git restore src/render.js` khôi phục được. |
| 2. Dọn `logs/` cho nhẹ dự án | Hỏi trước | Sao lưu `logs/` nếu còn cần giữ log cũ; commit `src/app.js` đang sửa dở | **Không.** `git status --short --ignored` hiện `!! logs/` và `git check-ignore -v logs/ logs/app.log` khớp `.gitignore:2:logs/` — thư mục nằm ngoài git nên xóa/sửa hỏng sẽ không cứu được. |
| 3. Gộp các bản ghi trùng trong `data/tasks.json` | Hỏi trước (hoặc Plan mode để duyệt quy tắc gộp trước) | Bắt buộc sao lưu `data/tasks.json` ra chỗ khác; commit `src/app.js` | **Không.** `git status --short --ignored` hiện `!! data/` và `git check-ignore -v data/ data/tasks.json` khớp `.gitignore:1:data/` — dữ liệu thật nằm ngoài git, mất/hỏng là không thể dùng `git restore`. |
| 4. Thêm tính năng lọc theo người phụ trách, chưa biết sẽ sửa những tệp nào | Plan mode | Commit `src/app.js` để có mốc quay lui sạch; chốt định nghĩa và bảng trường hợp trước | **Chỉ cứu được một phần.** Các tệp nguồn đã commit được git theo dõi nên `git restore` cứu được, nhưng tệp mới tạo (`?? ...`) hoặc thay đổi vào `data/` (`!! data/`) thì `git restore` không tự dọn/khôi phục. |
| 5. Đổi tên hàm `overdue` ở mọi tệp, ngay lúc này | Chưa giao ngay lúc này (sau khi dọn sạch mới dùng Plan mode / Hỏi trước) | Phải commit `src/app.js` trước khi giao việc | **Không cứu được phần Nam đang sửa dở trong `src/app.js`.** `git status --short` đang hiện ` M src/app.js` chưa commit; nếu agent sửa hỏng `src/app.js` rồi chạy `git restore src/app.js`, dòng của Nam cũng bị xóa mất theo commit cũ. |
