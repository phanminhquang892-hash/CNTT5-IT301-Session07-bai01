# Phân tích lỗi: gộp danh sách phát được chia sẻ

## 1. Hình vẽ hai danh sách sau lệnh target.tail.next = source.head

```
mine.head -> ZM001 -> ZM002 -> ZM003 (mine.tail)
                                  |
                                  v
shared.head ------------------> ZM003 -> ZM004 -> ZM005 -> None
                                                 shared.tail
```
Ba node cuối thuộc source nhưng cả hai danh sách đều truy cập được

## 2. Vì sao ZM006 xuất hiện trong danh sách của tôi?

Hai danh sách dùng chung node ZM005 nên khi shared nối ZM006 vào sau node này thì mine cũng nhìn thấy ZM006

## 3. mine.tail trỏ tới đâu sau lệnh nối? Gọi mine.add_last("ZM007") thì hai danh sách ra sao?

mine.tail vẫn trỏ vào ZM003 đầu tiên

Khi thêm ZM007, liên kết từ node này sang source bị thay bằng liên kết tới ZM007

Mine còn ZM001 -> ZM002 -> ZM003 -> ZM007, size thành 7 dù chỉ có 4 node

Shared vẫn giữ nguyên ZM003 -> ZM004 -> ZM005 (và ZM006 nếu đã thêm)

## 4. Cách đưa từng bài của source vào target để hai danh sách độc lập

Duyệt từng node của source và dùng target.add_last(current.value) để tạo node mới, hàm này tự cập nhật head, tail và size

## 5. Cách kiểm tra bài đã có; khi nào tăng biến đếm

Dùng target.find để tìm bài, nếu trả về None thì bài chưa có

Chỉ tăng count sau khi thêm thành công

## 6. Vì sao target rỗng báo AttributeError? Cách mới có cần xử lý riêng không?

Khi target rỗng thì tail là None nên không thể truy cập tail.next

Không cần xử lý riêng vì add_last đã xử lý danh sách rỗng

## 7. Chi phí của cách làm đúng theo n và m; phần tốn nhất

Mỗi lần find có thể duyệt tối đa n + m node

Thời gian xấu nhất O(m(n + m)), phần tốn nhất là tìm bài trùng

Bộ nhớ phụ O(1), số node mới tối đa m

## 8. Khi nào nối thẳng hai danh sách là chấp nhận được?

Có thể nối thẳng khi chuyển toàn bộ node từ source sang target, không cần loại bài trùng và không cần giữ source độc lập

Cần cập nhật head, tail, size của target và đặt head, tail của source về None, size về 0
