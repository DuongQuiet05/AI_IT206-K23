Prompt: “So sánh Array và Linked List theo tốc độ truy cập, bộ nhớ, tình huống áp dụng. Sau đó đưa code minh họa thao tác chèn phần tử trong mỗi cấu trúc.”

# So sánh Array và Linked List + Code minh hoạ chèn phần tử

---

## 1. So sánh tổng quan

| Tiêu chí               | **Array (mảng tĩnh / ArrayList động)**                                                              | **Linked List (danh sách liên kết)**                                                           |
| ---------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Tốc độ truy cập**    | Truy cập theo chỉ số: **O(1)** (rất nhanh, tốt cho random access). Tìm kiếm tuyến tính: **O(n)**.   | Truy cập phần tử theo chỉ số: **O(n)** (phải duyệt từng nút). Tìm kiếm: **O(n)**.              |
| **Chèn/Xóa**           | Ở cuối: **O(1)** (amortized với dynamic array). Ở giữa/đầu: **O(n)** (phải dời phần tử).            | Biết sẵn con trỏ nút: **O(1)**. Chèn/xóa theo vị trí i: **O(n)** (phải duyệt tới i).           |
| **Bộ nhớ**             | Liên tiếp trong RAM, locality tốt; overhead thấp. Dynamic array có thể **dư capacity**.             | Mỗi nút tốn thêm **con trỏ (next/prev)** ⇒ overhead cao hơn, locality kém.                     |
| **Tình huống áp dụng** | Dữ liệu cố định/ít chèn xóa giữa; cần **truy cập ngẫu nhiên nhanh**; thao tác chủ đạo là đọc/duyệt. | Thêm/xóa ở giữa thường xuyên; kích thước thay đổi liên tục; cần iterator ổn định khi chèn/xóa. |

---

## 2. Code minh hoạ thao tác chèn phần tử

Mình đưa 2 kiểu: dùng **cấu trúc tự cài** (để thấy bản chất) và dùng **thư viện Java** (thực tế).

### 2.1 Array – chèn vào vị trí `idx` (tự cài bằng mảng nguyên thuỷ)

```java
// Chèn value vào vị trí idx trong mảng arr (tạo mảng mới, dời phần tử)
// Time: O(n) do phải copy/shift
public static int[] insertAt(int[] arr, int idx, int value) {
    if (idx < 0 || idx > arr.length) throw new IndexOutOfBoundsException();
    int[] res = new int[arr.length + 1];
    // copy phần trước idx
    System.arraycopy(arr, 0, res, 0, idx);
    // đặt phần tử mới
    res[idx] = value;
    // dời phần còn lại sang phải 1 ô
    System.arraycopy(arr, idx, res, idx + 1, arr.length - idx);
    return res;
}

// Demo
int[] a = {1, 3, 4, 5};
a = insertAt(a, 1, 2); // -> {1, 2, 3, 4, 5}
```
