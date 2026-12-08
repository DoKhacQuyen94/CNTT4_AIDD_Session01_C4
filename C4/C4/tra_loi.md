# Bài C4: Quay lui mà giữ dòng của mình

## 1. Kiểm tra ban đầu trong `todo-c4`

- `git status --short`:
  ```text
   M src/app.js
   M src/tasks.js
   M test/filters.test.js
  ```
- Phân loại thay đổi qua `git diff`:
  - `src/app.js`: chứa dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` của Nam (giữ lại).
  - `src/tasks.js` và `test/filters.test.js`: phần agent sửa sai gây hỏng test (cần bỏ).

## 2. Các lệnh đã thực hiện

```powershell
# Bỏ phần thay đổi của agent, giữ lại src/app.js của Nam
git restore src/tasks.js test/filters.test.js

# Commit dòng của Nam
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

## 3. Kết quả kiểm tra

- `git log --oneline`:
  ```text
  507889a In thời điểm cập nhật
  96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
  ```
- `git status --short`: không in gì (working tree clean).
- `npm test`:
  ```text
  # tests 4
  # pass 4
  # fail 0
  ```
- `node kiem_tra.js` (trong `C4`):
  ```text
  Kết quả: 9/9 mục đạt
  ```
