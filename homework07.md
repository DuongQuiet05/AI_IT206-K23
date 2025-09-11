# So sánh phản hồi của AI theo hai Prompt khác nhau

## Prompt 1

**“Tôi là học sinh cấp 3, chưa biết gì về thuật toán sắp xếp. Hãy giải thích Quick Sort.”**

### Đặc điểm câu trả lời:

- Giải thích **khái niệm cơ bản**, không dùng nhiều thuật ngữ phức tạp.
- Ví dụ minh họa thường mang tính **trực quan, đời sống** (ví dụ: chia nhóm học sinh, chọn pivot như “trưởng nhóm” rồi tách bạn cao hơn/thấp hơn ra hai bên).
- Nhấn mạnh nguyên lý **chia để trị (divide and conquer)** nhưng ở mức dễ hiểu, ít công thức.
- Không có code (vì học sinh cấp 3 có thể chưa biết lập trình).

---

## Prompt 2

**“Tôi là lập trình viên junior, đã biết Bubble Sort. Hãy giải thích Quick Sort và cho ví dụ code Python.”**

### Đặc điểm câu trả lời:

- Bắt đầu từ **so sánh với Bubble Sort** (mà người hỏi đã biết):
  - Bubble Sort = so sánh và đổi chỗ liên tiếp, O(n²).
  - Quick Sort = chia để trị, thường nhanh hơn, O(n log n).
- Giải thích ở mức **thuật toán + phân tích độ phức tạp**.
- Thêm **code Python minh họa** (hàm `quick_sort` đệ quy, chọn pivot, chia mảng nhỏ/lớn, rồi ghép lại).
- Ngôn ngữ kỹ thuật nhiều hơn, ít ví dụ đời thường.

---

## So sánh sự khác biệt

| Tiêu chí              | Prompt 1 (Học sinh cấp 3)                   | Prompt 2 (Junior dev)                                    |
| --------------------- | ------------------------------------------- | -------------------------------------------------------- |
| **Ngôn ngữ**          | Đơn giản, gần gũi, dễ hình dung.            | Thuật ngữ chuyên ngành, mang tính kỹ thuật.              |
| **Cách giải thích**   | Dựa vào ví dụ đời sống, hình ảnh trực quan. | Dựa vào so sánh với thuật toán quen thuộc (Bubble Sort). |
| **Mức độ chi tiết**   | Tập trung vào ý tưởng tổng thể.             | Phân tích độ phức tạp + code cụ thể.                     |
| **Mức độ trừu tượng** | Thấp, thiên về minh họa.                    | Cao hơn, thiên về thuật toán và lập trình.               |
| **Đối tượng phù hợp** | Người chưa biết gì về thuật toán.           | Người đã có nền tảng lập trình cơ bản.                   |

---

## Phân tích: AI thay đổi cách giải thích thế nào khi bối cảnh khác nhau?

- **Nhận diện đối tượng:** AI điều chỉnh lời giải thích theo trình độ người hỏi (học sinh → đơn giản; junior dev → kỹ thuật hơn).
- **Cách tiếp cận:**
  - Với người mới hoàn toàn: AI dùng ví dụ trực quan, ẩn bớt chi tiết khó, tránh làm người học choáng.
  - Với lập trình viên junior: AI tận dụng kiến thức nền (Bubble Sort) để **so sánh – đối chiếu**, từ đó giúp học nhanh hơn.
- **Hình thức trả lời:**
  - Prompt 1: chỉ nói bằng lời, ví dụ đời thường.
  - Prompt 2: có **code mẫu**, có phân tích thời gian/bộ nhớ.
- **Mục tiêu:**
  - Prompt 1: tạo **cảm giác “hiểu ý tưởng”**.
  - Prompt 2: giúp **triển khai thực tế** và hiểu hiệu suất.

👉 Tóm lại: AI không trả lời một cách rập khuôn, mà sẽ **“scale độ phức tạp” và “chọn phong cách giải thích”** phù hợp với bối cảnh, từ ví dụ đời sống → đến code triển khai thật.
