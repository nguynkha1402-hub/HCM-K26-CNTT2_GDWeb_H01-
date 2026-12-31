# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên: Tran Nguyen Kha
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tranggiay/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 2 / 3 / 5 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

Lỗi|Dòng mã gây lỗi|Hậu quả (ở bề rộng nào, thấy gì)|Cách sửa|
|---|---|---|---|
1|img { width: 600px; }|Dưới 768px (vd. 390px): ảnh tràn khung, sinh thanh cuộn ngang|Đổi thành max-width: 100%; height: auto;|
2|.card-grid { grid-template-columns: repeat(5, 240px); }|390px và 768px: vẫn ép 5 cột cố định, vỡ bố cục và tràn ngang|Dùng mobile-first repeat(2, minmax(0, 1fr)) rồi tăng ở 768px / 1200px
3|.site-header { flex-direction: row; white-space: nowrap; }|390px: menu/logo không xuống dòng, bị cắt chữ hoặc tràn ngang|Đổi thành flex-direction: column dưới 768px, row từ 768pxpx
## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
