## Mô hình domain chốt (theo anh)

**Activities:** sổ nhật ký gắn Opp — mọi thay đổi trên các node (Quote, Hall, Contract, Clause, PM, SO, AR, Incoming, duyệt…) đều được log; không vẽ mũi log vào diagram để tránh rối.

**FE hub:** Opportunity detail — tab Nhật ký / Báo giá / Sảnh / Hợp đồng / Đơn / Công nợ.

### 1. Main — Opportunity diagram

![1. Main — Opportunity](diagrams/01-main.svg)

Chuỗi chứng từ: `SaleQuotation → Contract → SaleOrder → A/R Invoice`.

### 2. Quotation diagram (BA Sale)

Canonical: **`tbl_SALE_Quotation` + Detail** (có sẵn). **Bỏ hẳn `CRM_Quotation`** (code + DB). FK Contract → SALE_Quotation. Thêm `IDOpportunity`, versioning, snapshot EventDate/Guests.

![2. Quotation](diagrams/02-quotation.svg)

- Bỏ ký hiệu Vn; dùng “Báo giá nháp / Bản hiện hành / Tạo bản báo giá mới”.
- Chiết khấu vượt ngưỡng → duyệt đặc biệt trong APPROVAL. Chỉ **khách chốt** mới tạo Contract. Không sync Bizfly `data_price_quote`.

### 3. HallBooking diagram (BA Sale)

- Config Option **`AllowOverlapOnHold`**: **Bật** = chỉ Đã xác nhận chặn lúc đặt mới; **Tắt** = Hold/Đã gửi duyệt/Đã xác nhận đều chặn.
- **Duyệt:** Confirmed + tự **hủy** mọi booking trùng giờ cùng sảnh; lý do kiểu *“Hủy vì booking của cơ hội {mã Opp} đã được duyệt vào khung giờ này”* (`CancelReason` + ref).
- **Từ chối / Unapproved:** giữ đúng **luồng module APPROVAL** (status Unapproved vẫn dùng — không bỏ). Opp liên quan hiện **cảnh báo** khi bị ảnh hưởng (hủy vì trùng / cần đổi lịch).

![3. HallBooking](diagrams/03-hall.svg)

### 4. Contract diagram (BA Sale)

![4. Contract](diagrams/04-contract.svg)

### 5. SaleOrder + AR diagram (BA Sale)

Trong **tổ chức tiệc** vẫn có thể phát sinh: luôn qua **Chốt tiệc** (có/không phát sinh đều chốt), rồi **Đóng SO**; chỉ sau đó mới xuất AR (gộp SO gốc + SO con).

Khi **Chốt tiệc**: ghi **Activity** lên Opp + kích hoạt điều khoản thanh toán `IsPaymentTerm` có trigger sau tiệc (nếu có) → Due / Notification đòi tiền (cùng pipeline Payment).

![5. SaleOrder + AR](diagrams/05-saleorder.svg)

- Schema: `IDQuotation` / `IDContract` trên SO **nullable** (POS / online / bán lẻ không bắt buộc). Luồng tiệc Opp: gắn khi có; **Closed** trước AR. Hook chốt tiệc → Activity + Due clause `OnBanquetClose` (nếu có). Không backfill Bizfly `order_data_item`.

### 6. Payment diagram (BA Sale)

Một luồng chung: điều khoản thanh toán trên HĐ → đến hạn hoặc đủ điều kiện → kích hoạt đòi tiền → thu → phân bổ. Không tách riêng luồng ký HĐ / đặt cọc.

![6. Payment](diagrams/06-payment.svg)

- Không bảng PaymentTerm riêng; mọi đợt (cọc, theo mốc, sau tiệc…) đều là clause `IsPaymentTerm` — điều kiện kích hoạt gắn trên clause (`TriggerType` / ngày đến hạn), không chia luồng riêng. Không backfill `data_payment`.

---
