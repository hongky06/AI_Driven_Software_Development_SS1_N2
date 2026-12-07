# Kết quả kiểm thử

## Trước khi sửa

Chạy `npm test` trong `starter/todo-app`:

```text
# tests 4
# pass 4
# fail 0
```

Trong workspace hiện tại, `package.json` đã dùng `node --test test/*.test.js` và `src/render.js` đã truyền `now` vào `overdue`. Vì thế kết quả ban đầu thực tế không phải `# tests 0`; mã đã đạt yêu cầu trước khi tôi chỉnh sửa. Tôi không sửa mã nguồn hay các tệp test.

## Sau khi cập nhật câu trả lời

Chạy lại `npm test` trong `starter/todo-app`:

```text
# tests 4
# pass 4
# fail 0
```

Tự kiểm bằng `node kiem_tra.js` trong thư mục `N2`: đạt 7/7 mục. Tiêu đề lúc 09:00 ngày 07/12 là `Việc của nhóm · 1 quá hạn`.

Câu “không có test nào lỗi” có thể đúng khi `# fail 0`, nhưng không đủ để nhận nếu chưa xem `# tests`: trường hợp `# tests 0` nghĩa là không có test nào chạy, nên không có bằng chứng tính năng đã hoạt động. Cần xác nhận cả số test chạy và số test qua.
