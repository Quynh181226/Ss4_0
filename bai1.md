# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: Tô Anh Tuấn
Lớp: CNTT2

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent phải đoán lệnh `count` đếm cái gì (tổng số việc, việc chưa xong hay việc đã xong) và in kết quả theo mẫu câu nào. |
| Bối cảnh | Chưa đạt | Agent phải đoán tệp mã nguồn chính là tệp nào, dữ liệu lưu ở đâu và app hiện đã có những lệnh nào. |
| Ràng buộc | Chưa đạt | Agent phải đoán tệp nào được phép sửa, có được cài thêm gói npm hay ghi đè `todos.json` không, và có phải giữ nguyên các lệnh cũ không. |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán cần chạy lệnh nào và đầu ra cụ thể ra sao (khi có việc chưa xong, khi rỗng/đã xong hết, không đổi dữ liệu, lệnh cũ giữ nguyên) thì mới coi là đạt. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào app Todo để in ra số việc chưa xong theo đúng mẫu `Còn <số> việc chưa xong.`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal với lệnh `node todo.js <lệnh>`. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js`.

Ràng buộc: Chỉ sửa `todo.js`, chỉ dùng mô-đun có sẵn của Node và không cài gói npm. Lệnh `count` chỉ đọc dữ liệu, không được ghi đè `todos.json` và không đổi cấu trúc lưu trữ. Ba lệnh cũ (`add`, `list`, `done`) phải chạy y như trước.

Tiêu chí hoàn thành:
- Chưa có việc nào (chưa có `todos.json` hoặc danh sách rỗng): chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.` và thoát mã 0.
- Có 3 việc chưa xong trong danh sách: chạy `node todo.js count` in đúng `Còn 3 việc chưa xong.` và thoát mã 0.
- Sau khi đánh dấu xong 1 việc bằng `node todo.js done 1`, chạy `node todo.js count` in đúng `Còn 2 việc chưa xong.`; đánh dấu xong toàn bộ các việc còn lại rồi chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.`.
- Sau khi chạy `node todo.js count`, nội dung tệp `todos.json` không thay đổi (và không tự tạo `todos.json` nếu tệp chưa tồn tại).
- Ba lệnh cũ `node todo.js add "Đặt phòng họp"`, `node todo.js list`, `node todo.js done 1` vẫn chạy và in đúng định dạng như trước.
```

## Tự kiểm trước khi nộp

- [x] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Có đủ bốn nhãn, đúng thứ tự.
- [x] Mục tiêu chỉ nói một việc.
- [x] Ràng buộc nói rõ cái gì không được đụng tới.
- [x] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
