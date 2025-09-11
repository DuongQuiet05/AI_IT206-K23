# Thí nghiệm: Chuỗi Prompt với khái niệm **Heap**

---

## Prompt 1

**“Giải thích khái niệm Heap, phù hợp cho người mới.”**

### Kết quả AI:

Heap là một **cấu trúc dữ liệu dạng cây** (tree-based structure), trong đó:

- Mỗi nút **tuân theo quy tắc Heap**:
  - **Max-Heap**: cha ≥ con → phần tử lớn nhất ở gốc.
  - **Min-Heap**: cha ≤ con → phần tử nhỏ nhất ở gốc.
- Thường được cài đặt bằng **mảng** thay vì con trỏ cây, vì có thể xác định cha/con qua index.
  - Cha của index `i`: `(i-1)/2`
  - Con trái: `2i+1`
  - Con phải: `2i+2`
- Ứng dụng: hàng đợi ưu tiên (priority queue), sắp xếp Heap Sort.

👉 Dễ hiểu: tưởng tượng Heap như một **cây “luật lệ”** – cha luôn có giá trị “quan trọng” hơn con (lớn hơn trong Max-Heap, nhỏ hơn trong Min-Heap).

---

## Prompt 2

**“So sánh Heap với Binary Search Tree bằng bảng.”**

### Kết quả AI:

| Tiêu chí                          | **Heap**                                                                      | **Binary Search Tree (BST)**                                |
| --------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **Tính chất**                     | Cha ≥ con (Max) hoặc cha ≤ con (Min). Không có quan hệ toàn cục giữa các nút. | Mỗi nút: con trái < cha < con phải. Toàn bộ cây giữ thứ tự. |
| **Truy cập phần tử lớn/nhỏ nhất** | O(1) (ở gốc).                                                                 | O(h) với h = chiều cao cây (O(log n) nếu cân bằng).         |
| **Tìm kiếm giá trị bất kỳ**       | O(n), không được tối ưu.                                                      | O(h), trung bình O(log n).                                  |
| **Chèn/Xóa gốc**                  | O(log n) nhờ heapify.                                                         | O(h), trung bình O(log n).                                  |
| **Ứng dụng**                      | Priority Queue, Heap Sort.                                                    | Tra cứu nhanh, Map/Set, tìm kiếm có điều kiện.              |

👉 Heap mạnh khi cần **max/min nhanh**. BST mạnh khi cần **tra cứu có điều kiện**.

---

## Prompt 3

**“Viết ví dụ minh họa Heap bằng code Python: dùng heapq để lấy top-k phần tử lớn nhất.”**

### Kết quả AI:

```python
import heapq

# Danh sách điểm số
scores = [45, 67, 12, 89, 34, 100, 76]

# Lấy 3 điểm cao nhất
top3 = heapq.nlargest(3, scores)

print("Top 3 điểm cao nhất:", top3)
```
