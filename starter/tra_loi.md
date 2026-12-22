# Trả lời bài tập N2

## Bảng đo thẻ "Cơm cá kho tộ" (khung 390 px)

| Số đo | Giá trị |
| :--- | :--- |
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px *(320 - 40 padding - 7 border)* |
| Lề trái, lề phải | `auto` *(tính ra ~35 px mỗi bên nếu cha không có padding)* |
| Chiều cao tính đến viền | *(đo trực tiếp từ Computed của Chrome theo font/line-height thực tế)* |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px *(20rem × 20 px)* |

## Câu hỏi

1. **Nếu bỏ quy tắc `box-sizing: border-box`, thẻ rộng bao nhiêu và vì sao?**
   - Mặc định `content-box` khiến `width: 20rem` (320 px) chỉ là bề rộng vùng nội dung. Trình duyệt cộng thêm `padding` trái/phải (`1.25rem + 1.25rem = 40 px`) và `border` trái/phải (`6 px + 1 px = 7 px`), nên tổng bề rộng tính đến viền thành **367 px**.

2. **Vì sao ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px?**
   - `rem` ăn theo cỡ chữ gốc (`<html>`). Khi đổi Chrome sang Cỡ chữ Lớn (thường 20 px thay vì 16 px), `20rem` tăng từ 320 px lên **400 px**, vượt khung 390 px do đề yêu cầu giữ `width` cố định (`20rem`), không dùng `max-width`.