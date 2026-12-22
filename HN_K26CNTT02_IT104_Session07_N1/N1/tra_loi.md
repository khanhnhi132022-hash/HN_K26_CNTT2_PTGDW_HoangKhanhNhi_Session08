# N1. Trang tiêm phòng thú cưng bị cuộn ngang

| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch so với mép màn hình 390 px | 1012 px, vượt ra ngoài 622 px | 370,5 px, nằm trong màn hình, cách mép 19,5 px |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px / 37,5 px |

**Vì sao khung đặt lịch rộng 100% mà vẫn tràn?**
Mặc định `box-sizing` là `content-box`, nên 100% chỉ là bề rộng phần nội dung (960 px). Đệm hai bên (24 + 24 px) và viền hai bên (2 + 2 px) được cộng thêm ra ngoài, thành 1012 px, rộng hơn cả `main`. Ngoài ra `main` cố định 960 px đã rộng hơn màn hình 390 px.

**Vì sao đệm, viền giữ `px` vẫn ổn khi chữ lớn theo cài đặt?**
Đệm và viền chỉ là khoảng trống và đường kẻ, không phải nội dung cần đọc. Khung không đặt chiều cao cố định nên khi chữ lớn lên, chữ tự xuống dòng và khung tự cao thêm, không bị cắt hay tràn.
