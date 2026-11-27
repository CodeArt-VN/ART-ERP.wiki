# Opportunity — Trung tâm quản lý cơ hội

Mỗi khách hàng / sự kiện được theo dõi trên **một Cơ hội (Opportunity)**. Mọi báo giá, giữ sảnh, hợp đồng, đơn hàng và thanh toán gắn về cùng một chỗ — Ban lãnh đạo và đội Sale cùng nhìn một bức tranh, khách không bị hỏi lại thông tin đã cung cấp.

**Luồng chính:** Báo giá → Hợp đồng → Đơn bán → Hóa đơn phải thu.  
**Song song:** Giữ sảnh; gắn vào hợp đồng khi hai bên đã ký.  
**Nhật ký:** các mốc quan trọng được ghi trên Cơ hội (ví dụ khi chốt buổi tổ chức sự kiện).

---

## 1. Cơ hội — Một nơi theo dõi toàn bộ hành trình

**Với khách:** đội ngũ nói cùng một ngôn ngữ về sự kiện của họ.  
**Với nội bộ:** mọi chứng từ gắn về một Cơ hội — không chạy song song ngoài luồng.  
**Với hệ thống:** từ liên hệ khách mở Cơ hội; chuỗi Báo giá → Hợp đồng → Đơn → Công nợ là trục chính; giữ sảnh chạy song song và gắn hợp đồng khi ký.

Nếu mỗi bộ phận giữ một bản ghi riêng → thông tin lệch, rủi ro với khách tăng ngay từ tuần đầu.

```mermaid
flowchart TB
  subgraph phase0["Nguồn"]
    Contact[Liên hệ khách]
    Opp[Cơ hội]
  end

  subgraph phaseDocs["Chứng từ thương mại"]
    SQ[Báo giá]
    Ctr[Hợp đồng]
    SO[Đơn bán]
    AR[Hóa đơn phải thu]
  end

  subgraph phaseOps["Vận hành song song"]
    Hall[Giữ sảnh]
  end

  Contact --> Opp
  Opp --> SQ
  Opp --> Hall
  Opp --> Ctr
  Opp --> SO
  Opp --> AR
  SQ -->|"chốt giá"| Ctr
  Ctr -->|"đã ký mới tạo"| SO
  SO -->|"sau đó xuất"| AR
  Hall -->|"gắn khi ký"| Ctr
```

**Những điểm đã chốt**

- Mọi việc gắn về một Cơ hội; nhật ký cũng ghi tại đây.
- Báo giá chốt mới mở Hợp đồng; Hợp đồng ký mới tạo Đơn bán; Đơn đóng mới xuất Hóa đơn.
- Giữ sảnh chạy song song; gắn hợp đồng khi hai bên đã ký.

| Thành phần | Vai trò |
|------------|---------|
| Liên hệ khách | Người / tổ chức mở Cơ hội |
| Cơ hội | Theo dõi toàn bộ hành trình + nhật ký |
| Báo giá | Cam kết giá hiện hành |
| Giữ sảnh | Lịch và khóa chỗ |
| Hợp đồng | Điều khoản pháp lý, thanh toán, giao việc |
| Đơn bán | Thực đơn và phát sinh khi tổ chức |
| Hóa đơn | Công nợ sau khi đóng đơn |

---

## 2. Báo giá — Chốt giá trước khi mở hợp đồng

**Với khách:** một bản giá rõ ràng, có hạn; có thể đổi phiên bản khi thương lượng.  
**Với nội bộ:** soạn → duyệt → gửi khách → chỉ khi khách đồng ý mới mở Hợp đồng.  
**Với hệ thống:** mỗi Cơ hội chỉ một bản báo giá hiện hành; bản cũ lưu thành bản thay thế; báo giá **không** tạo Đơn bán trực tiếp.

Bỏ bước khách chốt báo giá → hợp đồng và đơn dễ lệch giá. Rủi ro tranh chấp doanh thu ngay từ đầu.

```mermaid
flowchart TD
  Opp[Cơ hội]

  subgraph soanThao["1. Soạn thảo"]
    Draft[Báo giá nháp]
    Current["Bản hiện hành — mỗi Cơ hội một bản"]
    Draft --> Current
  end

  subgraph duyetNoiBo["2. Duyệt nội bộ"]
    Submit[Gửi duyệt]
    Review{Người duyệt}
    Approved[Đã duyệt]
    Submit --> Review
    Review -->|duyệt| Approved
  end

  subgraph guiKhach["3. Gửi khách"]
    Sent[Đã gửi]
    Talk[Phản hồi — ghi nhật ký]
    NewVer[Bản mới — cũ thành thay thế]
    Expired[Hết hạn]
    Sent --> Talk
    Talk -->|xin đổi| NewVer
    Sent -->|quá hạn| Expired
    Expired -->|gia hạn cùng giá| Sent
    Expired -->|đổi giá| NewVer
  end

  subgraph ketQua["4. Kết quả"]
    Accepted[Khách chốt — khóa báo giá]
    Contract[Hợp đồng]
    SaleOrder[Đơn bán]
    Lost[Thua / hủy]
    Accepted -->|tạo hợp đồng| Contract
    Contract --> SaleOrder
  end

  Opp -->|lập báo giá| Draft
  Current -->|gửi duyệt| Submit
  Review -->|từ chối| Draft
  Approved -->|gửi khách| Sent
  NewVer --> Draft
  Talk -->|đồng ý| Accepted
  Talk -->|bỏ / thua| Lost
  Draft -->|hủy| Lost
```

**Lưu ý**

- Chiết khấu vượt ngưỡng → duyệt đặc biệt trước khi gửi khách.
- Chỉ khách chốt mới tạo Hợp đồng; không nhảy thẳng sang Đơn bán từ báo giá.
- Đổi nội dung = bản mới; giữ lịch sử thay thế để truy vết.
- Hết hạn: gia hạn nếu giá không đổi; đổi giá thì tạo bản mới.

---

## 3. Giữ sảnh — Khóa chỗ; duyệt xong thì giải phóng chỗ trùng

**Với khách:** sảnh và khung giờ được giữ / xác nhận — hoặc được báo cần đổi nếu từ chối / bị hủy vì trùng.  
**Với nội bộ:** cấu hình có cho giữ chỗ trùng khi chưa xác nhận hay không; duyệt = xác nhận và hủy các giữ chỗ trùng; từ chối = hủy và cảnh báo trên Cơ hội.  
**Với hệ thống (mặc định):** Hold, đã gửi duyệt và đã xác nhận đều chặn trùng giờ cùng sảnh. Nếu bật cho trùng khi Hold: chỉ chỗ đã xác nhận mới chặn lúc đặt mới.

Không tự hủy chỗ trùng khi duyệt → hai Cơ hội cùng sảnh cùng giờ. Rủi ro vận hành và uy tín với khách là tức thì.

```mermaid
flowchart TD
  subgraph phaseBook["1. Đặt chỗ"]
    opp[Cơ hội]
    form["Nhập sảnh, giờ, số bàn, số khách"]
  end

  subgraph phaseOverlap["2. Kiểm tra trùng"]
    cfg{"Cho trùng khi đang giữ chỗ?"}
    chkOff{"Trùng giữ chỗ / gửi duyệt / xác nhận?"}
    chkOn{"Trùng đã xác nhận?"}
    conflict[Xung đột — đổi sảnh hoặc giờ]
  end

  subgraph phaseApprove["3. Duyệt"]
    hold[Giữ chỗ — có hạn]
    sub[Đã gửi duyệt]
    decide{Duyệt hay từ chối?}
    recheck{"Còn chỗ đã xác nhận khác trùng?"}
    approve[Duyệt — đã xác nhận]
    cascade["Hủy chỗ trùng — ghi rõ vì Cơ hội khác đã được duyệt"]
    reject[Từ chối = hủy kèm lý do]
  end

  subgraph phaseResult["4. Kết quả"]
    conf[Đã xác nhận — khóa sảnh]
    contract[Gắn hợp đồng khi ký]
    canc[Đã hủy — trả sảnh]
    warn["Cảnh báo trên Cơ hội — đổi sảnh hoặc giờ với khách"]
  end

  opp -->|đặt| form
  form --> cfg
  cfg -->|không — mặc định| chkOff
  cfg -->|có — chỉ xác nhận chặn| chkOn
  chkOff -->|trùng| conflict
  chkOff -->|không| hold
  chkOn -->|trùng xác nhận| conflict
  chkOn -->|chỉ trùng giữ chỗ| hold
  conflict --> form
  hold -->|gia hạn| hold
  hold -->|quá hạn| canc
  hold -->|gửi duyệt| sub
  sub --> decide
  decide -->|duyệt| recheck
  decide -->|từ chối| reject
  recheck -->|còn trùng| conflict
  recheck -->|không| approve
  approve --> conf
  approve --> cascade
  cascade --> canc
  reject --> canc
  hold -->|Sale hủy| canc
  sub -->|Sale hủy| canc
  conf -->|hủy| canc
  canc -->|từ chối / bị hủy vì trùng| warn
  warn --> form
  conf -->|ký hợp đồng| contract
```

**Những điểm đã chốt**

- Mặc định: giữ chỗ / gửi duyệt / xác nhận đều chặn trùng.
- Cho phép trùng khi giữ chỗ: chỉ chỗ đã xác nhận chặn lúc đặt mới.
- Duyệt → đã xác nhận + tự hủy chỗ trùng cùng sảnh và giờ (lý do nêu Cơ hội nào được duyệt).
- Từ chối = hủy chỗ (không giữ trạng thái “chưa duyệt” để sửa gửi lại); Cơ hội hiện cảnh báo để đội Sale đổi lịch với khách.

---

## 4. Hợp đồng — Điều khoản pháp lý, giao việc, thanh toán

**Với khách:** hợp đồng dựa trên báo giá đã chốt, điều khoản rõ, hai bên ký rồi khóa.  
**Với nội bộ:** chọn mẫu, dựng cây điều khoản; gắn mục giao việc và mục thanh toán; tổng phần trăm thanh toán = 100% trước khi trình duyệt.  
**Với hệ thống:** chưa chốt báo giá thì chưa tạo hợp đồng; sau ký khóa nội dung, sinh việc điều phối, sẵn sàng tạo Đơn; thanh toán đi **một** luồng chung (mục 6) — không tách quy trình đặt cọc riêng.

Thiếu gắn cờ giao việc / thanh toán trên điều khoản → điều phối và thu tiền mất tín hiệu. Rủi ro trễ việc và trễ thu.

```mermaid
flowchart TD
  opp[Cơ hội]

  subgraph createFromQuote["1. Từ báo giá đã chốt"]
    quoteCheck{Báo giá đã chốt?}
    quoteBlock[Chặn — cần chốt báo giá]
    contractCreate[Tạo hợp đồng từ báo giá]
    contractDraft[Soạn thảo]
  end

  subgraph draftClauses["2. Điều khoản"]
    templatePick[Chọn mẫu]
    clauseTree[Cây điều khoản]
    clauseFlags["Gắn giao việc và thanh toán"]
    percentCheck{"Tổng phần trăm thanh toán = 100%?"}
  end

  subgraph internalApproval["3. Duyệt nội bộ"]
    submitApproval[Trình duyệt]
    pendingApproval[Chờ duyệt]
    approvalDecision{Người duyệt}
    approvedState[Đã duyệt]
  end

  subgraph signAndAfter["4. Ký và sau ký"]
    printSend[In / gửi khách]
    signDecision{Hai bên ký?}
    signedState[Đã ký — khóa nội dung]
    payReady[Điều khoản thanh toán sẵn sàng kích hoạt]
    pmTaskCreate[Sinh việc điều phối từ mục giao việc]
    readyForSO[Sẵn sàng tạo Đơn]
    amendment[Phụ lục]
    cancelState[Đã hủy]
    liquidatedState[Thanh lý]
  end

  opp --> quoteCheck
  quoteCheck -->|chưa| quoteBlock
  quoteCheck -->|rồi| contractCreate
  contractCreate --> contractDraft
  contractDraft --> templatePick
  templatePick --> clauseTree
  clauseTree --> clauseFlags
  clauseFlags --> percentCheck
  percentCheck -->|sai| clauseFlags
  percentCheck -->|đúng| submitApproval
  submitApproval --> pendingApproval
  pendingApproval --> approvalDecision
  approvalDecision -->|từ chối| contractDraft
  approvalDecision -->|duyệt| approvedState
  approvedState --> printSend
  printSend --> signDecision
  signDecision -->|không ký| cancelState
  signDecision -->|ký| signedState
  signedState --> payReady
  signedState --> pmTaskCreate
  signedState --> readyForSO
  signedState --> amendment
  amendment --> submitApproval
  signedState -->|hủy / thanh lý| liquidatedState
```

**Lưu ý**

| Loại điều khoản | Ý nghĩa |
|-----------------|---------|
| Giao việc | Sinh việc điều phối sau khi ký |
| Thanh toán | Đến hạn hoặc đủ điều kiện thì yêu cầu thu (mục 6) |

- Tổng phần trăm thanh toán phải đủ 100% trước khi trình duyệt.
- Phụ lục sau ký quay lại luồng duyệt nội bộ.
- “Đặt cọc” là một đợt thanh toán trong cùng luồng — không phải quy trình riêng trên hợp đồng.

---

## 5. Đơn bán và hóa đơn — Chốt buổi tổ chức rồi mới khóa công nợ

**Với khách:** thực đơn xác nhận, số bàn và cọc theo hợp đồng, phát sinh được ghi nhận, nghiệm thu rõ ràng.  
**Với nội bộ:** đủ báo giá chốt và hợp đồng ký mới tạo Đơn; tổ chức sự kiện → **luôn chốt buổi tổ chức** → nghiệm thu → đóng Đơn → mới xuất hóa đơn.  
**Với hệ thống:** chốt buổi tổ chức ghi nhật ký trên Cơ hội và kích hoạt thanh toán sau sự kiện nếu có; chỉ Đơn đã đóng mới xuất hóa đơn (gộp đơn gốc và đơn phát sinh).

Bỏ bước chốt buổi tổ chức → mất nhật ký, trễ yêu cầu thanh toán sau sự kiện, hóa đơn dễ lệch phát sinh.

```mermaid
flowchart TD
  subgraph P1["1. Điều kiện tạo đơn"]
    Q[Báo giá đã chốt]
    C[Hợp đồng đã ký]
    CHK{Đủ điều kiện?}
    BLK[Chặn — thiếu báo giá hoặc hợp đồng]
    Q --> C
    C --> CHK
    CHK -->|chưa| BLK
  end

  subgraph P2["2. Soạn và duyệt"]
    SO[Tạo nháp — gắn hợp đồng, báo giá, Cơ hội]
    MENU[Nạp thực đơn từ báo giá]
    ADJ[Rà soát phụ thu / giảm trừ]
    SUB[Gửi duyệt]
    REJ[Từ chối — sửa lại]
    APR[Đã duyệt]
    SO --> MENU
    MENU --> ADJ
    ADJ --> SUB
    SUB -->|từ chối| REJ
    REJ --> MENU
    SUB -->|duyệt| APR
  end

  subgraph P3["3. Tổ chức và đóng đơn"]
    CF[Khách xác nhận thực đơn]
    DEP[Chốt số bàn / thu cọc]
    CHG{Đổi trước khi tổ chức?}
    AMD[Đơn phát sinh — gắn đơn gốc]
    EVT[Tổ chức sự kiện]
    INCSO[Chốt buổi tổ chức — luôn chạy]
    ACT[Nhật ký trên Cơ hội]
    PAYTR[Kích hoạt thanh toán sau sự kiện nếu có]
    FIN[Nghiệm thu thực tế]
    CLS[Đóng đơn — khóa gốc và phát sinh]
    CX[Hủy — xử lý cọc theo hợp đồng]
    CF --> DEP
    DEP --> CHG
    CHG -->|có| AMD
    CHG -->|không| EVT
    AMD -->|duyệt lại| SUB
    EVT --> INCSO
    INCSO --> ACT
    INCSO --> PAYTR
    INCSO --> FIN
    FIN --> CLS
  end

  subgraph P4["4. Hóa đơn"]
    RDY{Đã đóng và chưa có hóa đơn?}
    AR[Xuất hóa đơn — gộp gốc và phát sinh]
    PAY[Thu còn lại — đối chiếu cọc]
    DONE[Hoàn tất]
    WAIT[Chờ đóng đơn]
    RDY -->|đủ| AR
    RDY -->|chưa| WAIT
    AR --> PAY
    PAY --> DONE
  end

  CHK -->|đủ| SO
  APR --> CF
  CLS --> RDY
  APR -->|hủy trước khi tổ chức| CX
  CF -->|hủy| CX
```

**Những điểm đã chốt**

- Tạo Đơn khi báo giá đã chốt **và** hợp đồng đã ký.
- Có hay không phát sinh trong buổi tổ chức — **bước chốt buổi tổ chức vẫn luôn chạy**.
- Chốt buổi → nhật ký Cơ hội + kích hoạt thanh toán sau sự kiện (nếu có) → nghiệm thu → đóng Đơn → hóa đơn.
- Hóa đơn gộp đơn gốc và đơn phát sinh; chưa đóng đơn thì chưa xuất hóa đơn.

---

## 6. Thanh toán — Một luồng, kích hoạt theo điều kiện

**Với khách:** yêu cầu thanh toán đúng lúc (khi ký, khi xong việc điều phối, sau sự kiện, đến hạn…) — không bị hỏi “cọc riêng” ngoài cam kết hợp đồng.  
**Với nội bộ:** mọi đợt thanh toán đi cùng một quy trình; đến hạn hoặc đủ điều kiện → kích hoạt → thông báo và nhật ký → phiếu thu → phân bổ đúng điều khoản.  
**Với hệ thống:** chỉ các điều khoản thanh toán trên hợp đồng; phiếu thu gắn đúng điều khoản; **không** tách quy trình đặt cọc riêng.

Tách “cọc” khỏi luồng chung → đối chiếu và nhắc nợ chồng chéo.

```mermaid
flowchart TD
  subgraph P1["1. Điều khoản trên hợp đồng"]
    CT[Hợp đồng]
    CL[Điều khoản thanh toán]
    CT --> CL
  end

  subgraph P2["2. Kích hoạt"]
    COND{Đến hạn hoặc đủ điều kiện?}
    ACT[Kích hoạt yêu cầu thu]
    WAIT[Chờ điều kiện]
    COND -->|chưa| WAIT
    WAIT --> COND
    COND -->|đủ| ACT
  end

  subgraph P3["3. Thu tiền"]
    NOTI[Thông báo + nhật ký trên Cơ hội]
    INC[Phiếu thu]
    ALLOC[Phân bổ đúng điều khoản]
    NOTI --> INC
    INC --> ALLOC
  end

  subgraph P4["4. Đủ tiền / quá hạn"]
    CHK{Đủ tiền điều khoản?}
    PAID[Đã thanh toán]
    PART[Một phần]
    OVD[Quá hạn]
    DONE[Hợp đồng thu đủ]
    CHK -->|đủ| PAID
    CHK -->|thiếu| PART
    PAID --> DONE
  end

  CL --> COND
  ACT --> NOTI
  ALLOC --> CHK
  PART --> NOTI
  OVD --> NOTI
```

**Lưu ý**

- Điều kiện kích hoạt gắn trên từng điều khoản (ví dụ: khi ký, khi xong việc điều phối, khi chốt buổi tổ chức, đến hạn lịch…) — **cùng một quy trình**.
- Không bảng thanh toán riêng ngoài cây điều khoản hợp đồng.
- Phiếu thu phân bổ vào đúng điều khoản; nhắc nợ quay lại thông báo và nhật ký Cơ hội.
- “Cọc” là một đợt trong cùng luồng.

---

## Tóm tắt một trang

```text
LIÊN HỆ → CƠ HỘI (theo dõi + nhật ký)
              │
              ├── BÁO GIÁ ──chốt──► HỢP ĐỒNG ──ký──► ĐƠN BÁN ──đóng──► HÓA ĐƠN
              │                         │
              │                         ├── Giao việc → Việc điều phối
              │                         └── Thanh toán → đến hạn / đủ điều kiện
              │                                    → Yêu cầu thu + nhật ký
              │                                    → Phiếu thu → Phân bổ
              │
              └── GIỮ SẢNH ──xác nhận──► gắn hợp đồng khi ký
                    Mặc định chặn trùng từ lúc giữ chỗ
                    Duyệt = hủy chỗ trùng | Từ chối = hủy + cảnh báo trên Cơ hội

CHỐT BUỔI TỔ CHỨC (luôn chạy)
  → Nhật ký trên Cơ hội
  → Kích hoạt thanh toán sau sự kiện (nếu có)
  → Nghiệm thu → Đóng đơn → Xuất hóa đơn (gộp gốc + phát sinh)

NHỮNG ĐIỂM ĐÃ CHỐT
  1. Một Cơ hội = một bức tranh cho cả đội
  2. Báo giá chốt → Hợp đồng; Hợp đồng ký → Đơn; Đơn đóng → Hóa đơn
  3. Thanh toán = một luồng (không tách cọc)
  4. Chốt buổi tổ chức trước nghiệm thu và đóng đơn
```

```mermaid
flowchart TB
  Opp[Cơ hội]
  SQ[Báo giá]
  Hall[Giữ sảnh]
  Ctr[Hợp đồng]
  SO[Đơn bán]
  AR[Hóa đơn]
  Pay[Thanh toán một luồng]

  Opp --> SQ
  Opp --> Hall
  SQ -->|chốt| Ctr
  Hall -->|gắn khi ký| Ctr
  Ctr -->|ký| SO
  Ctr --> Pay
  SO -->|"chốt buổi → nghiệm thu → đóng"| AR
  SO -->|sau sự kiện nếu có| Pay
```
