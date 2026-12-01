## Cách hệ thống vận hành trên một Deal

Trong hệ thống, Deal chính là **Cơ hội (Opportunity)** trên màn hình.

> **Lưu ý quan trọng**  
> Tài liệu này **không** mô tả pipeline bán hàng của đơn vị (các giai đoạn chăm sóc khách: mới tiếp cận → tư vấn → đàm phán → thắng/thua…).  
> Tài liệu mô tả **cách hệ thống chạy bên trong** khi một Deal đã có: các chứng từ nào được tạo, thứ tự phụ thuộc, và khi nào hệ thống tự khóa / duyệt / thu tiền.

Nói ngắn gọn:

| | Pipeline bán hàng (của đơn vị) | Cách hệ thống vận hành (tài liệu này) |
|---|---|---|
| Trả lời câu hỏi | Khách đang ở giai đoạn nào? Ai chăm? | Cần tạo chứng từ gì? Chứng từ nào phụ thuộc chứng từ nào? |
| Ví dụ | Mới → Đang báo giá → Đã chốt → Đã tổ chức | Báo giá → Hợp đồng → Đơn hàng → Hóa đơn → Thu tiền |
| Ai quyết | Quy trình kinh doanh của đơn vị | Luật vận hành cố định của phần mềm |

**Deal** là “hồ sơ trung tâm” gom mọi chứng từ liên quan một thương vụ. Mở chi tiết Deal để xem các tab: Nhật ký / Báo giá / Sảnh / Hợp đồng / Đơn hàng / Công nợ.

**Nhật ký:** mỗi lần có thay đổi quan trọng (báo giá, đặt sảnh, hợp đồng, đơn, công nợ, thu tiền, duyệt…) hệ thống ghi lại trên Deal để truy vết sau này.

---

### 1. Tổng quan — chuỗi chứng từ hệ thống tạo ra

![1. Main — Opportunity](diagrams/01-main.svg)

Trên một Deal, hệ thống nối các chứng từ theo thứ tự:

**Báo giá → Hợp đồng → Đơn hàng → Hóa đơn công nợ (A/R)**

Đây là chuỗi vận hành chứng từ, không phải các cột trên pipeline bán hàng.

### 2. Báo giá — hệ thống quản lý bản nháp và bản hiện hành thế nào

Nhân viên tạo / chỉnh báo giá gắn với Deal (ngày sự kiện, số khách, hạng mục, chiết khấu…).

![2. Quotation](diagrams/02-quotation.svg)

Cách hệ thống xử lý:

- Phân biệt rõ **Báo giá nháp**, **Bản hiện hành**; khi cần đổi giá thì **Tạo bản báo giá mới** (không ghi đè mất lịch sử).
- Chiết khấu vượt mức cho phép → hệ thống bắt **duyệt đặc biệt** trước khi đi tiếp.
- Chỉ khi báo giá được **khách chốt**, hệ thống mới cho phép tạo **hợp đồng** từ bản đó.

### 3. Đặt sảnh — hệ thống chặn trùng lịch thế nào

Có thể giữ chỗ / đặt sảnh theo khung giờ gắn với Deal.

![3. HallBooking](diagrams/03-hall.svg)

Cách hệ thống vận hành:

- Kiểm tra trùng lịch theo cấu hình đơn vị:
  - **Cho phép chồng lịch khi đang giữ chỗ:** chỉ lịch **Đã xác nhận** mới chặn đặt mới.
  - **Không cho chồng lịch:** Giữ chỗ / Đã gửi duyệt / Đã xác nhận đều chặn khung giờ đó.
- Khi một đặt sảnh được **duyệt xác nhận**, các đặt chỗ trùng giờ cùng sảnh **tự bị hủy**, kèm lý do (ví dụ: hủy vì Deal khác đã được duyệt vào khung giờ này).
- Đặt sảnh bị **từ chối** hoặc **hủy duyệt** → Deal liên quan hiện **cảnh báo** để nhân viên đổi lịch / xử lý.

### 4. Hợp đồng — chứng từ “neo” cho đơn hàng và thanh toán

Khi khách chốt báo giá, hệ thống tạo **hợp đồng** gắn Deal và báo giá đã chọn.

![4. Contract](diagrams/04-contract.svg)

Từ đây, đơn hàng và các đợt thanh toán đều neo theo hợp đồng — không còn chỉ là bước trên pipeline.

### 5. Đơn hàng & hóa đơn — hệ thống chốt tiệc rồi mới xuất công nợ

Trong tổ chức tiệc có thể phát sinh thêm hạng mục. Hệ thống bắt buộc đi theo thứ tự sau (dù có phát sinh hay không):

1. **Chốt tiệc**
2. **Đóng đơn hàng**
3. Mới xuất **hóa đơn công nợ (A/R)** — gộp đơn gốc và đơn phát sinh (nếu có)

![5. SaleOrder + AR](diagrams/05-saleorder.svg)

Khi **Chốt tiệc**, hệ thống tự:

- Ghi nhật ký trên Deal
- Kích hoạt điều khoản thanh toán **sau tiệc** (nếu hợp đồng đã cấu hình) → tạo hạn thanh toán / nhắc thu

Không xuất hóa đơn công nợ trước khi chốt tiệc và đóng đơn.

### 6. Thanh toán — một cơ chế thu tiền chung cho mọi đợt

Mọi đợt thu (cọc, theo mốc hợp đồng, sau tiệc…) đi **cùng một cơ chế** trong hệ thống:

![6. Payment](diagrams/06-payment.svg)

**Điều khoản trên hợp đồng → Đến hạn / đủ điều kiện → Yêu cầu thanh toán → Thu tiền → Phân bổ vào công nợ**

Không có “luồng đặt cọc riêng” hay “luồng sau ký HĐ riêng”. Khác nhau chỉ ở **điều kiện kích hoạt** và **thời điểm đến hạn** gắn trên từng điều khoản.
