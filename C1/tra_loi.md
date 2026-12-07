# Các dòng sai trong diff

- `const today = now.toISOString().slice(0, 10);` lấy ngày theo UTC thay vì ngày theo giờ máy. Gần nửa đêm, ngày UTC có thể khác ngày địa phương, khiến mục hiển thị nhầm việc hoặc bỏ sót việc đến hạn hôm nay.
- `return tasks.filter(t => t.due === today);` chỉ so ngày hạn mà không kiểm tra việc đã xong. Vì vậy, việc đã hoàn thành nhưng có hạn hôm nay vẫn bị đưa vào kết quả.
