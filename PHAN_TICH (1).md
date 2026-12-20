# Kiểm thử — Mobifone Call Queue CLI

## Mục tiêu
Xác nhận module `tong_dai.py` và chương trình `main.py` đạt cả 4 mục của đề: cấu trúc `LinkedQueue`, nghiệp vụ hàng chờ mẫu, các bẫy dữ liệu (Edge Cases), và luồng chạy CLI tự động có dữ liệu sai.

## Mục 1 — Cấu trúc `LinkedQueue` & Bẫy 1, 2
- **Khởi tạo rỗng:** `is_empty() == True`, `size() == 0`, `head is None`, `tail is None`.
- **Lấy/xem khi rỗng:** `dequeue()` và `peek()` đều ném `IndexError("hàng đợi rỗng")`.
- **Bẫy 2 (xem không lấy ra):** gọi `peek()` hai lần liên tiếp vẫn trả về cùng cuộc gọi đầu tiên, `size()` giữ nguyên.
- **Bẫy 1 (nhận hết rồi thêm mới):** `dequeue()` đến phần tử cuối cùng đưa cả `head` và `tail` về `None`, `_size = 0`; sau đó `enqueue()` cuộc gọi mới hoạt động bình thường.

## Mục 2 — Hàng chờ mẫu, Bẫy 3 & Bẫy 4
- **Hàng mẫu `make_queue()`:** gồm `CG001 | 0901234567`, `CG002 | 0912000111`, `CG003 | 0388765432`.
- **Bẫy 3 (số đang chờ gọi lại):** báo `Số điện thoại này đang trong hàng chờ.`, không tăng mã. Sau khi nhận xong cuộc gọi đó thì gọi lại được và cấp mã mới (không dùng lại mã cũ).
- **Bẫy 4 (số điện thoại sai):** thiếu/thừa chữ số, không bắt đầu bằng `0`, chứa chữ hoặc rỗng → báo `Số điện thoại không hợp lệ (cần 10 chữ số, bắt đầu bằng 0).`.

## Mục 3 — Xem cuộc gọi tiếp theo không đổi trạng thái
- Gọi `next_call()` hai lần liên tiếp trả về cùng cặp `(ma, sdt)` và không làm giảm số lượng cuộc gọi đang chờ.

## Mục 4 — Kịch bản chạy tự động `main.py` (có dữ liệu sai)
Thứ tự phím nhập mô phỏng:
1. `1` → xem 3 cuộc gọi mẫu (`Đang chờ: 3 cuộc gọi`)
2. `9` → menu sai (`Lựa chọn không hợp lệ. Vui lòng chọn từ 1 đến 5.`)
3. `3` → nhận `CG001` (`Đang nghe CG001 (0901234567).`)
4. `4` → xem tiếp theo (`Tiếp theo: CG002 (0912000111)`)
5. `2`, `09123` → số sai định dạng
6. `2`, `0912000111` → số đang chờ gọi lại
7. `2`, `0977555888` → xếp `CG004` (`Đã xếp CG004 (0977555888), vị trí 3.`)
8. `3`, `3`, `3` → nhận hết `CG002`, `CG003`, `CG004`
9. `3`, `4` → nhận/xem khi rỗng (`Không có cuộc gọi nào đang chờ.`)
10. `5` → thoát (`Tạm biệt!`)

## Bảng kết quả đối chiếu
| Mục | Trường hợp kiểm thử | Kỳ vọng | Trạng thái |
|---|---|---|---|
| 1 | `dequeue`/`peek` rỗng & Bẫy 1, 2 | `IndexError("hàng đợi rỗng")`, `head = tail = None` | [ ] Đạt |
| 2 | Hàng mẫu, Bẫy 3, Bẫy 4 | Báo lỗi đúng chữ, mã mới không trùng | [ ] Đạt |
| 3 | `next_call` 2 lần | Không đổi `size`, không xóa phần tử | [ ] Đạt |
| 4 | Luồng CLI + dữ liệu sai | Đủ thông báo của đề, thoát mã `0` | [ ] Đạt |