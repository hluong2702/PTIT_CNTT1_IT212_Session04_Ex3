## 1. Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt:

> "Mã này bị lỗi gì?"

là một prompt quá chung chung và thiếu ngữ cảnh kiểm thử nên AI rất dễ bỏ sót lỗi logic.

### Thứ nhất: Code không có lỗi cú pháp

Đoạn mã biên dịch (compile) thành công:

```java
for (int j = i; j < arr.length; j++)
```

không tạo ra bất kỳ lỗi cú pháp nào.

Do đó AI có thể chỉ kiểm tra:

- Lỗi compile.
- NullPointerException.
- ArrayIndexOutOfBoundsException.

mà không phát hiện lỗi nghiệp vụ.

### Thứ hai: Không có ca kiểm thử cụ thể

Nếu chỉ nhìn mã nguồn, AI có thể nghĩ rằng:

```java
if (arr[i] == arr[j])
```

đang thực hiện việc tìm phần tử trùng lặp.

Tuy nhiên khi chạy với dữ liệu:

```java
{1, 2, 3, 4}
```

ta có:

```java
i = 0
j = 0
```

nên:

```java
arr[0] == arr[0]
```

luôn đúng.

Hàm lập tức trả về:

```java
1
```

mặc dù mảng không hề có phần tử trùng.

### Thứ ba: Không yêu cầu phân tích luồng thực thi

Prompt không yêu cầu AI:

- Trace từng vòng lặp.
- Mô phỏng quá trình chạy.
- Kiểm tra trường hợp biên.

Vì vậy AI có thể đánh giá sai rằng thuật toán hoạt động bình thường.

### Thứ tư: Không yêu cầu tối ưu hiệu năng

Prompt chỉ hỏi lỗi là gì.

AI có thể sửa:

```java
for (int j = i + 1; j < arr.length; j++)
```

để đúng logic nhưng vẫn giữ độ phức tạp:

```text
O(N²)
```

và bỏ lỡ cơ hội tối ưu bằng HashSet.

---

## 2. Nội dung Prompt tối ưu mới thiết kế

Bạn là một Code Auditor chuyên phân tích lỗi logic, tối ưu thuật toán và rà soát chất lượng mã nguồn Java.

Hãy phân tích đoạn mã sau:

```java
public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }

}
```

Ca kiểm thử cần phân tích:

```java
int[] arr = {1, 2, 3, 4};
```

Kết quả mong đợi:

```text
null
```

Kết quả thực tế:

```text
1
```

Yêu cầu:

1. Phân tích chi tiết từng bước thực thi của thuật toán với dữ liệu kiểm thử trên.
2. Xác định chính xác lỗi logic và nguyên nhân gốc rễ.
3. Giải thích vì sao vòng lặp bên trong gây ra kết quả sai.
4. Đánh giá độ phức tạp thời gian của thuật toán hiện tại.
5. Viết lại thuật toán sử dụng HashSet để giảm độ phức tạp từ O(N²) xuống O(N).
6. Giữ nguyên chức năng: tìm và trả về phần tử trùng lặp đầu tiên, trả về null nếu không tồn tại.
7. Trình bày mã nguồn Java hoàn chỉnh sau khi sửa.

Định dạng đầu ra:

- Phân tích lỗi.
- Nguyên nhân gốc rễ.
- So sánh độ phức tạp trước và sau khi tối ưu.
- Mã nguồn Java hoàn chỉnh.

## 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> seen = new HashSet<>();

        for (int number : arr) {

            if (seen.contains(number)) {
                return number;
            }

            seen.add(number);
        }

        return null;
    }

    public static void main(String[] args) {

        int[] arr1 = {1, 2, 3, 4};
        int[] arr2 = {1, 2, 3, 2, 5};

        System.out.println(findDuplicate(arr1)); // null
        System.out.println(findDuplicate(arr2)); // 2
    }
}
```

### Độ phức tạp

| Phiên bản          | Time Complexity | Space Complexity |
| ------------------ | --------------- | ---------------- |
| Vòng lặp lồng nhau | O(N²)           | O(1)             |
| Sử dụng HashSet    | O(N)            | O(N)             |

Giải pháp dùng `HashSet` giúp kiểm tra phần tử đã xuất hiện hay chưa trong thời gian trung bình O(1), từ đó giảm tổng độ phức tạp của thuật toán xuống còn O(N).
