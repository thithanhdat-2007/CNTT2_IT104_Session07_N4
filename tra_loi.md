# Trả lời bài N4

## 1. Khi chưa đặt thứ tự lớp cho `.overlay`, chuột phải vào tên phòng khám ở đầu trang, chọn Kiểm tra, phần tử được chọn là gì và vì sao?

Phần tử được chọn là `<p class="site-name">Nha khoa Răng Xinh</p>` (nằm bên trong `<header>`).

**Vì sao:** Phần đầu trang `<header>` có sẵn `position: sticky; top: 0; z-index: 10;`, nên nó nằm ở mức xếp chồng `10`. Trong khi đó, khi `.overlay` chưa đặt `z-index`, giá trị mặc định của nó là `auto` (tương đương mức `0`). Dù `.overlay` đứng sau `<header>` trong HTML và có `position: fixed`, `z-index: 10` vẫn lớn hơn `auto`, nên `<header>` nằm đè lên trên lớp phủ `.overlay`. Vì vậy khi chuột phải vào tên phòng khám, trình duyệt chọn đúng phần tử `<p class="site-name">` của đầu trang thay vì `.overlay`.

## 2. Điểm tựa của nút "Đóng" là gì nếu bỏ `position` của `.dialog`?

Nếu bỏ `position: relative;` của `.dialog`, điểm tựa (containing block) của nút "Đóng" (`.close-link`) sẽ là **lớp phủ `<div class="overlay">`**.

**Vì sao:** Phần tử có `position: absolute;` luôn định vị theo phần tử tổ tiên gần nhất có `position` khác `static`. Khi bỏ `position` trên `.dialog`, hộp này quay về giá trị mặc định `position: static;` nên không còn làm điểm tựa nữa. Trình duyệt tiếp tục tìm lên phần tử cha là `.overlay` — vốn có `position: fixed;` (khác `static`) — nên nút "Đóng" sẽ bám vào góc trên bên phải của lớp phủ (cách mép trên và mép phải khung nhìn `0.75rem`) thay vì nằm ở góc trên bên phải của hộp thông báo `.dialog`.
