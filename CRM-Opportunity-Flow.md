# Opportunity Flow — CRM Adora

Tài liệu mô tả luồng nghiệp vụ quanh **Opportunity (Cơ hội)** làm hub: Báo giá → Giữ sảnh → Hợp đồng → Đơn bán → Công nợ / Thanh toán.

> **Activities (Nhật ký):** mọi thay đổi trên Quote, Hall, Contract, Clause, PM, SO, AR, Incoming, duyệt… đều ghi Activity gắn Opp. Không vẽ mũi nhật ký vào từng diagram để tránh rối; các bước đặc biệt (ví dụ Chốt tiệc) vẫn ghi rõ khi cần trigger nghiệp vụ.

**FE hub:** Opportunity detail — tab Nhật ký / Báo giá / Sảnh / Hợp đồng / Đơn / Công nợ.

Chuỗi chứng từ: `SaleQuotation → Contract → SaleOrder → A/R Invoice`.

---

## 1. Main — Opportunity hub

```mermaid
flowchart TB
  Contact[Contact]
  Opp["Opportunity — hub"]
  SQ[SaleQuotations]
  Hall[HallBookings]
  Ctr[Contract]
  SO[SaleOrder]
  AR[AR_Invoices]

  Contact --> Opp
  Opp --> SQ
  Opp --> Hall
  Opp --> Ctr
  Opp --> SO
  Opp --> AR
  SQ -->|"chốt giá"| Ctr
  Ctr -->|"có HĐ mới sinh"| SO
  SO -->|"ref IDQuotation, IDContract"| Ctr
  SO -->|"sau đó xuất"| AR
```

| Node | Vai trò |
|------|---------|
| Contact | Khách / liên hệ nguồn Opp |
| Opportunity | Hub: tab và nhật ký |
| SaleQuotations | Báo giá (canonical `SALE_Quotation`) |
| HallBookings | Giữ / duyệt sảnh |
| Contract | Hợp đồng + cây điều khoản |
| SaleOrder | Đơn tiệc (sau khi có HĐ ký) |
| AR_Invoices | Hóa đơn phải thu (sau khi đóng SO) |

---

## 2. Quotation — Báo giá

Canonical: **`tbl_SALE_Quotation` + Detail**. Không dùng `CRM_Quotation` vỏ. Mỗi Opp có một bản **hiện hành**; đổi nội dung → bản mới, bản cũ thành bản thay thế. Chỉ **khách chốt** mới tạo Contract. Báo giá **không** tạo SaleOrder trực tiếp.

```mermaid
flowchart TD
  Opp["Cơ hội - Opportunity"]

  subgraph soanThao["1. Soạn thảo nội bộ"]
    Draft["Báo giá nháp"]
    Current["Bản hiện hành - mỗi cơ hội chỉ có một bản"]
    Draft --> Current
  end

  subgraph duyetNoiBo["2. Duyệt nội bộ - APPROVAL"]
    Submit["Gửi duyệt"]
    Review{"Người duyệt xem xét"}
    Approved["Đã duyệt"]
    Submit --> Review
    Review -->|"duyệt"| Approved
  end

  subgraph guiKhach["3. Gửi và trao đổi với khách"]
    Sent["Đã gửi khách"]
    Talk["Khách phản hồi - ghi vào nhật ký hoạt động"]
    NewVer["Tạo bản báo giá mới - bản cũ chuyển thành bản thay thế"]
    Expired["Hết hạn hiệu lực"]
    Sent --> Talk
    Talk -->|"khách xin đổi nội dung"| NewVer
    Sent -->|"quá ngày hiệu lực"| Expired
    Expired -->|"gia hạn nếu giá không đổi"| Sent
    Expired -->|"giá thay đổi"| NewVer
  end

  subgraph ketQua["4. Kết quả"]
    Accepted["Khách chốt - khóa báo giá"]
    Contract["Hợp đồng - Contract"]
    SaleOrder["Đơn bán - SaleOrder"]
    Lost["Thua hoặc đã hủy"]
    NoteSO["Ghi chú: báo giá không tạo đơn bán trực tiếp, đơn bán chỉ tạo từ hợp đồng"]
    Accepted -->|"tạo hợp đồng"| Contract
    Contract --> SaleOrder
    Accepted -.-> NoteSO
    NoteSO -.-> SaleOrder
  end

  Opp -->|"lập báo giá"| Draft
  Current -->|"gửi duyệt"| Submit
  Review -->|"từ chối kèm lý do"| Draft
  Approved -->|"gửi khách"| Sent
  NewVer -->|"soạn lại"| Draft
  Talk -->|"khách đồng ý"| Accepted
  Talk -->|"khách bỏ hoặc thua đối thủ"| Lost
  Draft -->|"hủy"| Lost
```

- Chiết khấu vượt ngưỡng → duyệt đặc biệt trong APPROVAL.
- Không sync Bizfly `data_price_quote`.

---

## 3. HallBooking — Giữ sảnh

- Branch **`AllowOverlapOnHold`**: **Tắt** (mặc định) = Hold / Đã gửi duyệt / Đã xác nhận đều chặn trùng; **Bật** = chỉ Đã xác nhận chặn lúc đặt mới.
- **Duyệt:** Confirmed + tự **hủy** mọi booking trùng giờ cùng sảnh; `CancelReason` kiểu *“Hủy vì booking của cơ hội {mã Opp} đã được duyệt vào khung giờ này”*.
- **Từ chối:** = **Hủy** booking (không Unapproved → sửa gửi lại). Opp bị ảnh hưởng hiện **cảnh báo** để Sale chọn sảnh/giờ khác với khách.

```mermaid
flowchart TD
  subgraph phaseBook["1. Đặt chỗ"]
    opp["Cơ hội bán hàng"]
    form["Sale nhập sảnh, giờ bắt đầu, giờ kết thúc, số bàn, số khách"]
  end

  subgraph phaseOverlap["2. Kiểm tra trùng giờ"]
    cfg{"Branch cho đặt trùng giờ khi đang Hold?"}
    chkOff{"Có đặt chỗ Hold hoặc đã gửi duyệt hoặc đã xác nhận trùng giờ?"}
    chkOn{"Có đặt chỗ đã xác nhận trùng giờ?"}
    conflict["Sảnh không khả dụng - báo xung đột"]
  end

  subgraph phaseApprove["3. Duyệt giữ chỗ"]
    hold["Giữ chỗ - có hạn giữ"]
    sub["Đã gửi duyệt"]
    decide{"Quản lý duyệt hay từ chối?"}
    recheck{"Kiểm tra lại: có đã xác nhận khác trùng giờ?"}
    approve["Duyệt - chuyển đã xác nhận"]
    cascade["Tự hủy mọi đặt chỗ khác trùng sảnh và giờ - ghi rõ do cơ hội khác đã được duyệt"]
    reject["Từ chối - hủy đặt chỗ này kèm lý do"]
  end

  subgraph phaseResult["4. Kết quả"]
    conf["Đã xác nhận - khóa sảnh"]
    contract["Gắn hợp đồng sau khi ký"]
    canc["Đã hủy - trả sảnh, có lý do hủy"]
    warn["Cơ hội hiện cảnh báo: Sale chọn sảnh hoặc giờ khác với khách"]
  end

  opp -->|"Đặt sảnh"| form
  form --> cfg
  cfg -->|"Không cho - mặc định"| chkOff
  cfg -->|"Cho - chỉ đã xác nhận mới chặn"| chkOn
  chkOff -->|"Có trùng"| conflict
  chkOff -->|"Không trùng"| hold
  chkOn -->|"Có trùng đã xác nhận"| conflict
  chkOn -->|"Chỉ trùng Hold - vẫn cho đặt"| hold
  conflict -->|"Đổi giờ hoặc đổi sảnh"| form
  hold -->|"Gia hạn"| hold
  hold -->|"Quá hạn giữ"| canc
  hold -->|"Gửi duyệt"| sub
  sub --> decide
  decide -->|"Duyệt"| recheck
  decide -->|"Từ chối"| reject
  recheck -->|"Có đã xác nhận trùng"| conflict
  recheck -->|"Không trùng"| approve
  approve --> conf
  approve --> cascade
  cascade --> canc
  reject --> canc
  hold -->|"Sale hủy"| canc
  sub -->|"Sale hủy"| canc
  conf -->|"Hủy"| canc
  canc -->|"Do từ chối hoặc bị hủy vì trùng"| warn
  warn -->|"Chọn sảnh hoặc giờ khác"| form
  conf -->|"Ký hợp đồng"| contract
```

---

## 4. Contract — Hợp đồng & điều khoản

Tạo từ **báo giá đã chốt**. Cây điều khoản gắn cờ:

| Cờ | Ý nghĩa |
|----|---------|
| `IsTask` | Sinh việc PM |
| `IsPaymentTerm` | Điều khoản thanh toán — kích hoạt khi đến hạn / đủ điều kiện (xem §6) |

Sau khi **ký**: khóa nội dung, sinh PM từ `IsTask`, sẵn sàng tạo SaleOrder. Thanh toán không tách luồng riêng trong Contract — mọi đợt TT đi pipeline Payment chung.

```mermaid
flowchart TD
  opp["Cơ hội bán hàng"]

  subgraph createFromQuote["1. Tạo từ báo giá đã chốt"]
    quoteCheck{"Báo giá đã chốt bởi khách?"}
    quoteBlock["Chặn - cần chốt báo giá trước"]
    contractCreate["Tạo hợp đồng từ báo giá"]
    contractDraft["Soạn thảo"]
  end

  subgraph draftClauses["2. Soạn điều khoản"]
    templatePick["Chọn mẫu hợp đồng"]
    clauseTree["Sinh cây điều khoản: Điều, khoản, tiểu mục"]
    clauseFlags["Gắn cờ giao việc PM và điều khoản thanh toán"]
    percentCheck{"Tổng phần trăm thanh toán đủ 100%?"}
  end

  subgraph internalApproval["3. Duyệt nội bộ"]
    submitApproval["Trình duyệt"]
    pendingApproval["Chờ duyệt"]
    approvalDecision{"Người duyệt"}
    approvedState["Đã duyệt"]
  end

  subgraph signAndAfter["4. Ký và sau ký"]
    printSend["In hợp đồng, gửi khách"]
    signDecision{"Hai bên ký?"}
    signedState["Đã ký - khóa nội dung"]
    payReady["Điều khoản thanh toán sẵn sàng kích hoạt theo điều kiện"]
    pmTaskCreate["Sinh việc PM từ điều khoản giao việc"]
    readyForSO["Sẵn sàng tạo đơn bán"]
    amendment["Phụ lục"]
    cancelState["Đã hủy"]
    liquidatedState["Đã thanh lý"]
  end

  opp --> quoteCheck
  quoteCheck -->|"Chưa"| quoteBlock
  quoteCheck -->|"Rồi"| contractCreate
  contractCreate --> contractDraft
  contractDraft --> templatePick
  templatePick --> clauseTree
  clauseTree --> clauseFlags
  clauseFlags --> percentCheck
  percentCheck -->|"Sai"| clauseFlags
  percentCheck -->|"Đúng"| submitApproval
  submitApproval --> pendingApproval
  pendingApproval --> approvalDecision
  approvalDecision -->|"Từ chối"| contractDraft
  approvalDecision -->|"Duyệt"| approvedState
  approvedState --> printSend
  printSend --> signDecision
  signDecision -->|"Không ký"| cancelState
  signDecision -->|"Ký"| signedState
  signedState --> payReady
  signedState --> pmTaskCreate
  signedState --> readyForSO
  signedState --> amendment
  amendment --> submitApproval
  signedState -->|"Hủy hoặc thanh lý"| liquidatedState
```

---

## 5. SaleOrder + AR — Đơn bán & hóa đơn

Điều kiện: báo giá đã chốt **và** hợp đồng đã ký. Trong tổ chức tiệc vẫn có thể phát sinh; **luôn** qua **Chốt tiệc** (có/không phát sinh đều chốt) rồi **Đóng SO**; chỉ sau đó xuất AR (gộp SO gốc + SO con).

Khi **Chốt tiệc**:

1. Ghi **Activity** lên Opp.
2. Kích hoạt điều khoản thanh toán đủ điều kiện sau tiệc (nếu có) — cùng pipeline §6.

```mermaid
flowchart TD
  subgraph P1["1. Điều kiện tạo đơn bán"]
    Q["Báo giá đã chốt"]
    C["Hợp đồng đã ký"]
    CHK{"Đủ điều kiện tạo đơn tiệc?"}
    BLK["Chặn tạo đơn - thiếu hợp đồng hoặc báo giá"]
    Q --> C
    C --> CHK
    CHK -->|"Chưa đủ"| BLK
  end

  subgraph P2["2. Soạn và duyệt đơn bán"]
    SO["Tạo đơn nháp - gắn hợp đồng, báo giá, cơ hội"]
    MENU["Nạp thực đơn từ báo giá"]
    ADJ["Điều phối rà soát - phụ thu, giảm trừ"]
    SUB["Gửi duyệt"]
    REJ["Không duyệt - sửa lại"]
    APR["Đã duyệt"]
    SO --> MENU
    MENU --> ADJ
    ADJ --> SUB
    SUB -->|"Từ chối"| REJ
    REJ --> MENU
    SUB -->|"Duyệt"| APR
  end

  subgraph P3["3. Xác nhận menu, tổ chức tiệc và đóng đơn"]
    CF["Khách xác nhận thực đơn - khóa menu gốc"]
    DEP["Chốt số bàn và thu cọc"]
    CHG{"Có thay đổi trước tiệc?"}
    AMD["Đơn phát sinh trước tiệc - gắn đơn gốc"]
    EVT["Tổ chức tiệc - vẫn có thể phát sinh trong tiệc"]
    INCSO["Chốt tiệc - ghi nhận phát sinh nếu có"]
    ACT["Activity trên Opp - nhật ký chốt tiệc"]
    PAYTR["Kích hoạt điều khoản thanh toán sau tiệc nếu có"]
    FIN["Nghiệm thu số bàn, món, dịch vụ thực tế"]
    CLS["Đóng đơn bán - khóa chỉnh sửa đơn gốc và đơn con"]
    CX["Hủy đơn - xử lý cọc theo hợp đồng"]
    CF --> DEP
    DEP --> CHG
    CHG -->|"Có"| AMD
    CHG -->|"Không"| EVT
    AMD -->|"Duyệt lại"| SUB
    EVT --> INCSO
    INCSO --> ACT
    INCSO --> PAYTR
    INCSO --> FIN
    FIN --> CLS
  end

  subgraph P4["4. Xuất hóa đơn và thu tiền"]
    RDY{"Đơn đã đóng và chưa có hóa đơn?"}
    AR["Xuất hóa đơn phải thu - gộp đơn gốc và đơn con"]
    PAY["Thu tiền còn lại - đối chiếu cọc"]
    DONE["Hoàn tất"]
    WAIT["Chờ đóng đơn trước khi xuất hóa đơn"]
    RDY -->|"Đủ"| AR
    RDY -->|"Chưa"| WAIT
    AR --> PAY
    PAY --> DONE
  end

  CHK -->|"Đủ"| SO
  APR --> CF
  CLS --> RDY
  APR -->|"Hủy trước tiệc"| CX
  CF -->|"Hủy"| CX
```

---

## 6. Payment — Thanh toán theo điều khoản

Một luồng chung — **không** tách riêng “ký HĐ / đặt cọc”:

**Điều khoản thanh toán (`IsPaymentTerm`) → đến hạn hoặc đủ điều kiện → kích hoạt (Due) → thông báo + Activity Opp → phiếu thu → phân bổ vào đúng điều khoản.**

Điều kiện kích hoạt gắn trên clause (`TriggerType` / DueDate), ví dụ: OnSign, OnPMDone, OnBanquetClose, DueDate… — cùng một pipeline.

```mermaid
flowchart TD
  subgraph P1["1. Điều khoản trên hợp đồng"]
    CT["Hợp đồng"]
    CL["Điều khoản thanh toán - IsPaymentTerm"]
    CT --> CL
  end

  subgraph P2["2. Đến hạn hoặc đủ điều kiện"]
    COND{"Đến hạn hoặc đủ điều kiện thanh toán?"}
    ACT["Kích hoạt điều khoản - Due"]
    WAIT["Chờ điều kiện"]
    COND -->|"Chưa"| WAIT
    WAIT --> COND
    COND -->|"Đủ"| ACT
  end

  subgraph P3["3. Thông báo và thu tiền"]
    NOTI["Thông báo yêu cầu thanh toán + Activity trên Opp"]
    INC["Phiếu thu"]
    ALLOC["Phân bổ vào đúng điều khoản"]
    NOTI --> INC
    INC --> ALLOC
  end

  subgraph P4["4. Đủ tiền hoặc quá hạn"]
    CHK{"Đủ tiền điều khoản?"}
    PAID["Đã thanh toán"]
    PART["Thanh toán một phần"]
    OVD["Quá hạn - tùy chọn"]
    DONE["Hợp đồng đã thu đủ"]
    CHK -->|"Đủ"| PAID
    CHK -->|"Thiếu"| PART
    PAID --> DONE
  end

  CL --> COND
  ACT --> NOTI
  ALLOC --> CHK
  PART --> NOTI
  OVD --> NOTI
```

Incoming phân bổ gắn **`IDContractClause`**. Không bảng PaymentTerm riêng; không backfill Bizfly `data_payment`.

---

## Tóm tắt quan hệ

```text
Contact
  └── Opportunity (hub + Activities)
        ├── SaleQuotations  ──chốt──► Contract
        ├── HallBookings    ──confirm──► gắn Contract khi ký
        ├── Contract
        │     ├── Clause IsTask      → PM Task
        │     └── Clause IsPaymentTerm → (đến hạn / đủ ĐK) → Due → Notify → Incoming
        ├── SaleOrder (sau HĐ ký)
        │     └── Chốt tiệc → Activity + Due clause nếu có → Nghiệm thu → Closed
        └── AR Invoice (sau Closed SO)
```
