# Phân tích và thiết kế: chế độ "Phát ngược"

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về | Danh sách gốc sau khi gọi | Trong các bẫy |
|---|---|---|---|---|
| `reversed_copy(playlist)` | Một đối tượng `Playlist` gồm `head`, `tail`, `size`; các node chứa `value` và `next`. | Một đối tượng `Playlist` mới, có thứ tự node ngược với danh sách đầu vào. | Không thay đổi `head`, `tail`, `size`, node hay liên kết của danh sách gốc. | Tạo node mới hoàn toàn nên hai danh sách độc lập (Bẫy 1); xử lý được rỗng/một node (Bẫy 4); không làm thay đổi liên kết gốc nên không mất phần tử (Bẫy 5). |
| `reverse_in_place(playlist)` | Một đối tượng `Playlist` cần đảo trực tiếp. | `None`. | Các node cũ được giữ nguyên; chỉ thay đổi `next`, `head`, `tail`. `size` không đổi. | Không tạo node mới (Bẫy 2); cập nhật `tail` thành head cũ (Bẫy 3); rỗng/một node vẫn hợp lệ (Bẫy 4); lưu `next` trước khi đảo liên kết và đảo hai lần sẽ về ban đầu (Bẫy 5). |

## 2. Giải pháp 1: Tạo bản sao bằng cách chèn đầu

**Ý tưởng:** Duyệt danh sách gốc từ đầu đến cuối. Với mỗi node, tạo một node mới chứa cùng mã bài rồi chèn node mới vào đầu danh sách kết quả; do đó thứ tự kết quả tự động bị đảo. Cách này không sửa bất kỳ node hay liên kết nào của danh sách gốc.

**Hình minh họa:**

```text
Duyệt gốc:       ZM001 -> ZM002 -> ZM003 -> ZM004 -> None

Sau ZM001:       ZM001 -> None
Sau ZM002:       ZM002 -> ZM001 -> None
Sau ZM003:       ZM003 -> ZM002 -> ZM001 -> None
Sau ZM004:       ZM004 -> ZM003 -> ZM002 -> ZM001 -> None

Gốc vẫn giữ:     ZM001 -> ZM002 -> ZM003 -> ZM004 -> None
```

**Mã giả:**

```text
Tạo result là Playlist rỗng
current = playlist.head

Trong khi current khác None:
    new_node = Node(current.value, result.head)
    result.head = new_node

    Nếu result.tail là None:
        result.tail = new_node

    result.size = result.size + 1
    current = current.next

Trả về result
```

## 3. Giải pháp 2: Đảo liên kết tại chỗ bằng ba con trỏ

**Ý tưởng:** Duyệt từng node bằng `current`, dùng `previous` để ghi nhớ node đứng trước và `next_node` để giữ phần danh sách chưa xử lý. Mỗi vòng lặp đổi `current.next` trỏ về `previous`; cuối cùng cập nhật `head` thành node cuối cũ và `tail` thành node đầu cũ.

**Hình minh họa:**

```text
Ban đầu:
head                                      tail
 |                                          |
ZM001 -> ZM002 -> ZM003 -> ZM004 -> None

Sau khi đảo:
head                                      tail
 |                                          |
ZM004 -> ZM003 -> ZM002 -> ZM001 -> None
```

**Mã giả:**

```text
previous = None
current = playlist.head
old_head = playlist.head

Trong khi current khác None:
    next_node = current.next
    current.next = previous
    previous = current
    current = next_node

playlist.head = previous
playlist.tail = old_head
Nếu playlist.tail khác None:
    playlist.tail.next = None
```

## 4. So sánh

| Tiêu chí | Giải pháp 1: Tạo bản sao, chèn đầu | Giải pháp 2: Đảo liên kết tại chỗ |
|---|---|---|
| Thời gian (Big-O) | O(n) | O(n) |
| Bộ nhớ dùng thêm (Big-O) | O(n), vì tạo n node mới | O(1), chỉ dùng số biến con trỏ cố định |
| Giữ nguyên danh sách gốc? | Có, cả node và liên kết đều giữ nguyên | Không; thứ tự liên kết của danh sách gốc bị đảo |
| Dễ đọc, dễ bảo trì | Dễ hiểu; thao tác chèn đầu rõ ràng | Cần cẩn thận thứ tự lưu `next_node` trước khi đổi liên kết |
| Phù hợp với bối cảnh | Phù hợp nút “Xem trước” vì cần bản đảo độc lập và không ảnh hưởng danh sách đang phát | Phù hợp nút “Áp dụng” vì đảo trực tiếp, tiết kiệm bộ nhớ trên điện thoại |

**Giải pháp cho nút “Xem trước” và lý do:**

Chọn **Giải pháp 1 – tạo bản sao bằng cách chèn đầu**. Nút xem trước phải giữ nguyên danh sách đang dùng, đồng thời bản xem trước phải độc lập để việc thêm/xóa bài ở một danh sách không ảnh hưởng danh sách còn lại. Đổi lại, giải pháp cần thêm O(n) node, nhưng đây là chi phí phù hợp với chức năng xem trước.

**Giải pháp cho nút “Áp dụng” và lý do:**

Chọn **Giải pháp 2 – đảo liên kết tại chỗ**. Nút áp dụng cần thay đổi chính danh sách hiện tại, không cần bản sao. Giải pháp này đáp ứng yêu cầu giữ nguyên các node cũ, chạy O(n) và chỉ dùng O(1) bộ nhớ thêm, phù hợp với danh sách có thể lên tới 10.000 bài trên điện thoại.

**Với 10.000 bài, số node tạo thêm của từng giải pháp:**

- Giải pháp 1: tạo thêm đúng **10.000 node** cho bản sao.
- Giải pháp 2: tạo thêm **0 node**.

## 5. Chạy tay: đảo tại chỗ ZM001 -> ZM002 -> ZM003

Quy ước: `previous` là node đứng trước đã đảo; `current` là node đang xử lý; `next_node` là node tiếp theo chưa xử lý. `old_head` giữ node đầu ban đầu để cập nhật `tail`.

| Sau vòng lặp | Các biến con trỏ | Các liên kết lúc này |
|---|---|---|
| Trước vòng lặp | `previous = None`; `current = ZM001`; `next_node` chưa gán; `old_head = ZM001` | Phần đã đảo: rỗng. Phần chưa xử lý: `ZM001 -> ZM002 -> ZM003 -> None` |
| 1 | `next_node = ZM002`; sau cập nhật: `previous = ZM001`; `current = ZM002` | `ZM001 -> None`; phần chưa xử lý: `ZM002 -> ZM003 -> None` |
| 2 | `next_node = ZM003`; sau cập nhật: `previous = ZM002`; `current = ZM003` | `ZM002 -> ZM001 -> None`; phần chưa xử lý: `ZM003 -> None` |
| 3 | `next_node = None`; sau cập nhật: `previous = ZM003`; `current = None` | `ZM003 -> ZM002 -> ZM001 -> None` |

Sau vòng lặp: `head = previous = ZM003`; `tail = old_head = ZM001`; `size` giữ nguyên là `3`.

