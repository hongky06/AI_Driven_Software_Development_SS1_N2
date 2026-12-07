# Kết quả kiểm thử

## Trước khi sửa

Chạy `npm test` trong `starter/todo-app`:

```text
# tests 0
# pass 0
# fail 0
```

`fail 0` không có nghĩa là ứng dụng đã được kiểm chứng: không có test nào được chạy. Script lúc đó tìm `*.spec.js`, trong khi các test có đuôi `*.test.js`.

## Trong quá trình sửa

Khi chạy trực tiếp `node --test test/*.test.js` trước khi sửa `render.js`:

```text
# tests 4
# pass 3
# fail 1
```

Test tiêu đề lỗi vì `renderTitle` không truyền `now` vào `overdue`; `todayLocal` nhận `undefined` và không thể gọi `getFullYear()`.

## Sau khi sửa

Chạy `npm test`:

```text
# tests 4
# pass 4
# fail 0
```

Đã cập nhật script để tìm `*.test.js` và sửa `renderTitle` để truyền `now` cho `overdue`. Câu “không có test nào lỗi” đúng theo số `fail`, nhưng kết quả ban đầu có `tests 0`, nên chưa có test nào thực sự xác nhận ứng dụng hoạt động đúng.
