# N2. Thẻ món đúng số đo của bản thiết kế

Đo ở chế độ thiết bị 390 px.

| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
|---|---|
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px (320 − 20 − 20 − 6 − 1) |
| Lề trái, lề phải | 27 px, 27 px |
| Chiều cao tính đến viền | 176 px |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

**Nếu bỏ quy tắc `box-sizing`, thẻ rộng bao nhiêu và vì sao?**
Thẻ rộng 367 px. Khi đó `box-sizing` là `content-box`, `width: 20rem` (320 px) chỉ tính vùng nội dung; đệm trái phải (20 + 20 px) và viền trái phải (6 + 1 px) được cộng thêm: 320 + 40 + 7 = 367 px.

**Vì sao ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px?**
`rem` tính theo cỡ chữ của thẻ `html`. Ở Cỡ chữ Lớn, 1rem = 20 px nên `20rem` = 400 px, rộng hơn khung 390 px.
