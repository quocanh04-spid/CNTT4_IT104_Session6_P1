## P1. Đoán màu chữ trên bảng tin nhà sinh hoạt cộng đồng

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: xếp chồng (Lesson 01); mã màu sai bị bỏ qua, kế thừa (Lesson 02); độ ưu tiên (Lesson 03)

**Bối cảnh.** Bảng tin của nhà sinh hoạt cộng đồng khu Ngõ Gạch do ba người lần lượt thêm CSS. Giờ không ai biết vì sao dòng cắt điện màu tím trong khi các dòng lưu ý khác màu nâu đỏ, và vì sao sửa màu tiêu đề trong tệp mà tiêu đề không đổi.

**Yêu cầu.** Đọc `bang-tin.html` và `css/style.css`, chưa mở trình duyệt:

1. Với 9 phần chữ ở bảng dưới, dự đoán màu chữ (mã HEX) và quy tắc thắng; ghi điểm độ ưu tiên bốn cột của quy tắc thắng.
2. Mở trang, đo bằng ngăn Computed và ngăn Styles; ghi màu đo được, đánh dấu dự đoán sai và giải thích chỗ sai.
3. Một khai báo trong tệp bị trình duyệt bỏ qua: chỉ ra dòng, lý do, và ngăn Styles hiện nó ra sao.
4. Ban quản lý muốn mọi dòng có lớp `note` cùng màu `#a1341b`, không dùng `!important`. Nêu cách sửa ít dòng nhất và giải thích vì sao đổi thứ tự các quy tắc không đủ.

Tệp phát: `P1.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `bang-tin.html`, `css/style.css`.

**Đầu ra.** `tra_loi.md` gồm bảng (dòng 1 đã điền làm mẫu) và câu trả lời ý 3, 4.

| Phần chữ | Dự đoán màu | Quy tắc thắng, điểm (nội tuyến, id, lớp, thẻ) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| 1. Liên kết "Lịch tuần này" | `#1d4e89` | `nav a`, (0, 0, 0, 2) | `rgb(29, 78, 137)` | Đúng |
| 2. Tên nhà sinh hoạt; 3. "Bảng tin tuần 50"; 4. "Thứ Ba..."; 5. "Thứ Năm..."; 6. "Chủ nhật cắt điện..."; 7. chữ "sơ đồ lối vào"; 8. "Liên hệ trực ban..."; 9. phần chữ còn lại của đoạn có "sơ đồ lối vào" | ... | ... | ... | ... |
# P1. ĐOÁN MÀU CHỮ TRÊN BẢNG TIN NHÀ SINH HOẠT CỘNG ĐỒNG

## 1. Bảng dự đoán và kết quả màu chữ

| Phần chữ | Dự đoán màu | Quy tắc thắng, điểm (nội tuyến, id, lớp, thẻ) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| 1. Liên kết "Lịch tuần này" | `#1d4e89` | `nav a`, (0, 0, 0, 2) | `rgb(29, 78, 137)` | Đúng |
| 2. Tên nhà sinh hoạt | `#1d4e89` | `p`, (0, 0, 0, 1) | `rgb(29, 78, 137)` | Đúng |
| 3. "Bảng tin tuần 50" | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
| 4. "Thứ Ba: lớp dưỡng sinh lúc 6 giờ." | `#2f5d34` | `section p`, (0, 0, 0, 2) | `rgb(47, 93, 52)` | Đúng |
| 5. "Thứ Năm: họp tổ dân phố lúc 19 giờ 30." | `#a1341b` | `.note`, (0, 0, 1, 0) | `rgb(161, 52, 27)` | Đúng |
| 6. "Chủ nhật cắt điện từ 8 giờ đến 11 giờ." | `#6a1b9a` | `#cat-dien`, (0, 1, 0, 0) | `rgb(106, 27, 154)` | Đúng |
| 7. Chữ "sơ đồ lối vào" | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
| 8. "Liên hệ trực ban: phòng 1, tầng trệt." | `#4a4a4a` | CSS nội tuyến `style`, (1, 0, 0, 0) | `rgb(74, 74, 74)` | Đúng |
| 9. Phần chữ còn lại của đoạn có "sơ đồ lối vào" | `#2f5d34` | `section p`, (0, 0, 0, 2) | `rgb(47, 93, 52)` | Đúng |

## 2. Câu 3 – Khai báo CSS bị trình duyệt bỏ qua

Khai báo bị trình duyệt bỏ qua là:

```css
h1 {
  color: #1f4e7;
}
```

**Lý do:**

Mã màu `#1f4e7` không hợp lệ vì có 5 ký tự sau dấu `#`. Mã màu HEX CSS hợp lệ phải có 3, 4, 6 hoặc 8 ký tự.

Do đó, trình duyệt bỏ qua thuộc tính `color` này.

**Biểu hiện trong ngăn Styles:**

- Khai báo `color: #1f4e7` được hiển thị là không hợp lệ, thường có cảnh báo.
- Khai báo này không được áp dụng.
- Tiêu đề H1 vẫn có màu `#7a3b00` theo quy tắc `h1, h2, a` đã được khai báo trước đó.

## 3. Câu 4 – Cách sửa để mọi phần tử có lớp note cùng màu

**Yêu cầu:** Tất cả phần tử có lớp `.note` đều có màu `#a1341b`, không sử dụng `!important`.

### Cách sửa

**Bước 1: Sửa quy tắc ID `#cat-dien`**

Thay:

```css
#cat-dien {
  color: #6a1b9a;
}
```

Bằng:

```css
#cat-dien {
  color: #a1341b;
}
```

**Bước 2: Xóa thuộc tính màu nội tuyến trong HTML**

Thay:

```html
<p class="note" style="color: #4a4a4a;">
```

Bằng:

```html
<p class="note">
```

Sau khi sửa, tất cả các phần tử có lớp `.note` đều có màu `#a1341b`.

### Giải thích vì sao đổi thứ tự quy tắc không đủ

CSS xác định độ ưu tiên của bộ chọn theo thứ tự:

1. CSS nội tuyến (Inline).
2. Bộ chọn ID.
3. Bộ chọn Class.
4. Bộ chọn thẻ.

Độ ưu tiên của các quy tắc trong bài:

- `.note`: `(0, 0, 1, 0)`.
- `#cat-dien`: `(0, 1, 0, 0)`.
- CSS nội tuyến: `(1, 0, 0, 0)`.

Bộ chọn ID có độ ưu tiên cao hơn bộ chọn Class nên `#cat-dien` vẫn thắng `.note`, dù quy tắc `.note` được viết phía sau.

Tương tự, CSS nội tuyến có độ ưu tiên cao hơn CSS trong tệp nên màu của dòng liên hệ vẫn không thay đổi nếu chỉ đổi thứ tự quy tắc.

**Kết luận:** Muốn tất cả phần tử `.note` có cùng màu `#a1341b`, cần sửa khai báo màu của `#cat-dien` và xóa thuộc tính màu nội tuyến trong HTML. Không cần sử dụng `!important`.