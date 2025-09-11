# Queue – Cấu trúc dữ liệu hàng đợi

---

## 1. Khái niệm cơ bản

- **Queue (hàng đợi)** hoạt động theo nguyên tắc **FIFO (First In, First Out)**:
  - Ai vào trước thì ra trước.
  - Giống như bạn xếp hàng mua trà sữa: người xếp đầu tiên sẽ được phục vụ trước.

---

## 2. Sơ đồ minh hoạ (ASCII art)

### Ban đầu: Queue rỗng

[ ] [ ] [ ] [ ] [ ]
^ ^
Front Rear

yaml
Sao chép mã

- `Front`: đầu hàng (chỗ lấy phần tử ra).
- `Rear`: cuối hàng (chỗ thêm phần tử vào).

---

### Enqueue (thêm phần tử)

Thêm `A`, `B`, `C` vào queue:
[A] [B] [C] [ ] [ ]
^ ^
Front Rear

yaml
Sao chép mã

---

### Dequeue (lấy phần tử ra)

Lấy `A` ra (vì A vào trước → ra trước):  
[ ] [B] [C] [ ] [ ]
^ ^
Front Rear

yaml
Sao chép mã

---

### Tiếp tục Dequeue

Lấy `B` ra:  
[ ] [ ] [C] [ ] [ ]
^ ^
Front Rear

yaml
Sao chép mã

👉 Lúc này `C` sẽ là người kế tiếp được lấy ra.

---

## 3. Tổng quan thao tác

- **Enqueue (push)**: thêm phần tử vào **Rear**.
- **Dequeue (pop)**: lấy phần tử ở **Front**.
- **Peek/Front**: xem phần tử đầu mà không xoá.
- **IsEmpty**: kiểm tra rỗng.

---

## 4. Ví dụ đời thực

- Hàng người chờ tính tiền ở siêu thị.
- Hàng request đợi xử lý trong hệ điều hành.
- In tài liệu: tài liệu gửi trước được in trước.

---

👉 Queue chính là **“xếp hàng công bằng”**: ai tới trước thì được phục vụ trước.
