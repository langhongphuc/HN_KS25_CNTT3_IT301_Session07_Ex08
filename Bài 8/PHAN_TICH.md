# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?
Sau play_first(), current ở node ZM001. Sau next_song(), current ở node ZM002.
prev_song() của mã cũ thực hiện self.current = self.current.next, tức đi theo liên kết next tới ZM003 (bài sau) thay vì về ZM001.

## 2. Dòng lệnh cần sửa trong prev_song
Sửa self.current = self.current.next thành self.current = self.current.prev.

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?
- current đang ở ZM003 là node cuối, nên ZM003.next là None. Sau lệnh gán, current là None.
- Dòng return đọc self.current.value, tức None.value. None không có thuộc tính value nên Python báo AttributeError.

## 4. Vì sao phải kiểm tra biên trước khi dời current?
- Không. Tham chiếu tới ZM003 trong current đã bị ghi đè bằng None. Các node vẫn còn trong danh sách, nhưng trình phát không biết mình đang ở node nào.
- Phải kiểm tra trước khi dời vì nếu gán xong mới kiểm tra thì vị trí cũ đã mất. Kiểm tra trước giúp giữ nguyên current khi không thể di chuyển.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current
- Bài cuối: self.current.next is None
- Bài đầu: self.current.prev is None

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?
- current là None. Mã cũ báo AttributeError: 'NoneType' object has no attribute 'next' tại dòng self.current = self.current.next trong next_song().

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?
- head là None nên current được gán None, sau đó self.current.value gây AttributeError: 'NoneType' object has no attribute 'value'.
- Cách sửa: kiểm tra if self.head is None ngay đầu phương thức và trả về Danh sách phát đang trống.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?
- Với danh sách liên kết đơn, node không có prev, nên "Bài trước" phải duyệt từ head tới node đứng ngay trước current. Nếu đang ở bài thứ k (k > 1) thì cần k − 2 lần đi theo next. Trường hợp xấu nhất (bài cuối trong 3.000 bài) là 2.998 lần, tức O(n). "Bài tiếp theo" vẫn là O(1).

## Bảng trạng thái (nên điền)

| Thao tác            | current trước | current sau | Thông báo trả về                      |
|---------------------|---------------|-------------|---------------------------------------|
| play_first()        | None          | ZM001       | Đang phát: ZM001                      |
| next_song()         | ZM001         | ZM002       | Đang phát: ZM002                      |
| prev_song()         | ZM002         | ZM001       | Đang phát: ZM001                      |
| prev_song()         | ZM001         | ZM001       | Đã ở bài đầu, không thể lùi.          |
| next_song() ở ZM003 | ZM003         | ZM003       | Đã ở bài cuối, không thể chuyển tiếp. |