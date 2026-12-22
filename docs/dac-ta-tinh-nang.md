# Đặc tả tính năng — Phần mềm quản lý shop bán buôn (vtshop)

Bản nháp v0.1 — 22/12/2026. Các mục ghi **[chờ xác nhận]** là phương án mặc định, cần shop xác nhận trước khi làm.

## 0. Tổng quan

Phần mềm quản lý **nội bộ** (không có trang cho khách đặt hàng) cho shop bán buôn nhập hàng từ Trung Quốc, **1 kho**.

### Thuật ngữ

| Thuật ngữ | Nghĩa trong phần mềm |
|---|---|
| Kiện | Đơn vị đếm hàng, dùng để chia cước (thùng, bao… đều tính là kiện) |
| Lô nhập | Một đơn nhập hàng = 1 xe TQ → sang 1 xe VN ở cửa khẩu, không tách/gộp |
| Giá vốn | Giá mua hàng từ nhà cung cấp, quy ra VNĐ theo tỷ giá của lô |
| Giá nhập | Giá vốn + cước phân bổ cho mỗi kiện |
| Giá nhập bình quân | Giá nhập dùng để tính tồn kho và lợi nhuận, tính bình quân giữa các lô |
| Phiếu tạm | Bản nháp, in được, không ảnh hưởng tồn kho và công nợ; bấm "Chuyển thành phiếu thật" |
| Đơn xuất VAT | Đơn bán được đánh dấu xuất hóa đơn VAT, thuế suất cố định 8% |

### Quy ước chung

- Tiền VNĐ lưu số nguyên (đồng), hiển thị có dấu chấm ngăn cách: `1.000.000`.
- Tiền RMB lưu tối đa 2 chữ số thập phân.
- Làm tròn: chỉ làm tròn đến đồng ở kết quả cuối mỗi phép tính (giá nhập mỗi kiện, giá nhập bình quân), không làm tròn ở bước trung gian. **[chờ xác nhận]**

### Vai trò và quyền

| Chức năng | Admin (chủ shop) | Kế toán | Sale **[chờ xác nhận có tài khoản]** | Thủ kho | Nhân viên |
|---|---|---|---|---|---|
| Chấm công của mình | ✓ | ✓ | ✓ | ✓ | ✓ |
| Danh mục (sản phẩm, khách, NCC, xe…) | ✓ | ✓ | Xem khách | — | — |
| Nhập hàng, công nợ phải trả | ✓ | ✓ | — | — | — |
| Tồn kho — số lượng | ✓ | ✓ | ✓ | ✓ | — |
| Tồn kho — giá nhập, giá trị tồn | ✓ | ✓ | — | — | — |
| Lên đơn bán, chốt đơn | ✓ | ✓ | ✓ (đơn của mình) | — | — |
| Cho phép giao vượt tồn | ✓ | — | — | — | — |
| In phiếu giao hàng | ✓ | ✓ | ✓ | ✓ | — |
| Hoàn thành đơn, xếp xe | ✓ | ✓ | — | ✓ **[chờ xác nhận]** | — |
| Công nợ phải thu, thu tiền | ✓ | ✓ | Xem khách của mình | — | — |
| Hóa đơn nháp VAT | ✓ | ✓ | — | — | — |
| Lương, ứng tiền | ✓ | ✓ | — | — | — |
| Dashboard, báo cáo | ✓ | ✓ | Doanh số của mình | — | — |

Ghi chú: shop nói app gồm "1 tài khoản kế toán và tài khoản cho nhân viên kho". Nếu sale không có tài khoản thì kế toán lên đơn và chọn sale phụ trách (để tính thưởng doanh số). **[chờ xác nhận]**

## 1. Danh mục

- **Sản phẩm:** mã, tên, đơn vị tính (kiện), giá nhập bình quân (tự tính, chỉ đọc).
- **Khách hàng:** tên/tên công ty, mã số thuế, địa chỉ, SĐT, sale phụ trách, % hạn mức nợ (mặc định 50%), số ngày nợ cho phép (mặc định 14 ngày).
- **Nhà cung cấp TQ**, **xưởng xuất hàng**, **đơn vị vận chuyển TQ / VN**.
- **Xe giao hàng** (biển số) và **tài xế** của shop. **[chờ xác nhận: xe và tài xế của shop, không thuê ngoài]**
- **Nhân viên:** chức vụ, mức lương cứng, các khoản lương theo chức vụ (mục 8), tài khoản đăng nhập.

## 2. Nhập hàng từ Trung Quốc

### 2.1 Luồng

```
Phiếu tạm nhập ──(chuyển thành phiếu thật)──> Lô nhập: Đã đặt
  → Xe TQ đang chạy (xưởng → cửa khẩu)
  → Xe VN đang chạy (cửa khẩu → kho)
  → Đã nhập kho  (cộng tồn, tính giá nhập)
```

### 2.2 Gợi ý số lượng cần nhập

Với mỗi sản phẩm:

`Cần nhập = SL khách đã chốt chưa giao − Tồn thực tế − SL đang trên đường (lô chưa nhập kho)`

Nếu kết quả ≤ 0 thì không gợi ý. Đây chỉ là gợi ý, người lập phiếu được sửa. Không dùng tồn tối thiểu.

Ví dụ: Khách A chốt 1.000 kiện bát giấy, kho còn 300, không có lô đang về → gợi ý nhập 700.

### 2.3 Thông tin một lô nhập

| Phần | Trường |
|---|---|
| Chung | Mã lô, nhà cung cấp, xưởng, ngày đặt, **tỷ giá (nhập tay)** |
| Hàng | Từng dòng: sản phẩm, số kiện, đơn giá (RMB) |
| Xe TQ | Biển số xe TQ, đơn vị vận chuyển TQ, **cước TQ (RMB, nhập tay)** |
| Xe VN | Biển số xe VN, ngày xe về, đơn vị vận chuyển VN, **cước VN (VNĐ, nhập tay)** |
| Nhập kho | Ngày nhập kho, số kiện thực nhận từng dòng |

Tiền hàng và cước TQ dùng chung tỷ giá của lô.

### 2.4 Tính giá nhập khi nhập kho

```
Cước mỗi kiện   = (Cước TQ × Tỷ giá + Cước VN) / Tổng số kiện thực nhận của lô
Giá nhập 1 kiện = Đơn giá RMB × Tỷ giá + Cước mỗi kiện
```

Ví dụ: Lô có 300 kiện bát giấy (20 RMB) + 100 kiện cốc (50 RMB), tỷ giá 3.500, cước TQ 2.000 RMB, cước VN 4.000.000đ.

| Bước | Tính | Kết quả |
|---|---|---|
| Tổng cước | 2.000 × 3.500 + 4.000.000 | 11.000.000 |
| Cước mỗi kiện | 11.000.000 / 400 | 27.500 |
| Giá nhập bát giấy | 20 × 3.500 + 27.500 | 97.500 |
| Giá nhập cốc | 50 × 3.500 + 27.500 | 202.500 |

### 2.5 Giá nhập bình quân

Mỗi lần nhập kho:

`Giá BQ mới = (Tồn trước × Giá BQ cũ + SL nhập × Giá nhập lô) / (Tồn trước + SL nhập)`

Ví dụ: Kho đang có 100 kiện bát giấy giá BQ 90.000, nhập thêm 300 kiện giá 97.500
→ (100 × 90.000 + 300 × 97.500) / 400 = **95.625**.

Xuất bán không làm thay đổi giá BQ.

### 2.6 Hàng về thiếu / hỏng

Nhập kho theo **số thực nhận**, phần chênh lệch so với đơn được ghi chú. Cước chia theo số thực nhận; tiền hàng phải trả NCC vẫn theo đơn, kế toán tự điều chỉnh nếu NCC bù. **[chờ xác nhận]**

## 3. Tồn kho

Mỗi sản phẩm hiển thị:

| Cột | Ý nghĩa |
|---|---|
| Tồn thực tế | Chỉ tăng khi nhập kho, chỉ giảm khi đơn bán hoàn thành |
| Đang giữ | Tổng SL đã giữ cho các đơn đã chốt chưa giao |
| Khả dụng | Tồn thực tế − Đang giữ |
| Đang về | SL trong các lô chưa nhập kho |
| Khách chờ | SL khách đã chốt nhưng chưa có hàng để giữ |
| Giá nhập BQ, Giá trị tồn | Giá trị tồn = Tồn thực tế × Giá BQ (ẩn với thủ kho) |

Dòng cuối: **Tổng giá trị tồn kho**.

Phiếu tạm nhập / tạm xuất không ảnh hưởng bất kỳ cột nào.

## 4. Công nợ phải trả

Ba loại, tách riêng:

| Loại | Đối tượng | Tiền | Phát sinh khi |
|---|---|---|---|
| Tiền hàng | Nhà cung cấp TQ | RMB (quy VNĐ theo tỷ giá lô) | Lô chuyển thành phiếu thật |
| Cước TQ | Đơn vị vận chuyển TQ | RMB (quy VNĐ theo tỷ giá lô) | Nhập cước TQ |
| Cước VN | Đơn vị vận chuyển VN | VNĐ | Nhập cước VN |

- Trạng thái mỗi khoản: Chưa thanh toán / Thanh toán một phần / Đã thanh toán (tự tính từ số đã trả).
- Mỗi lần trả ghi: ngày, số tiền, ghi chú. Một khoản trả được nhiều lần.
- Báo cáo theo tháng/năm quy ra VNĐ theo tỷ giá của từng lô.

## 5. Bán hàng

### 5.1 Luồng

```
Phiếu tạm xuất (đơn tạm tính) ──(chốt)──> Đơn chính thức: giữ hàng
  → In phiếu giao hàng
  → Hoàn thành: nhập SL thực giao, chọn xe + tài xế + cước xe giao
      → trừ kho, ghi doanh thu, cộng công nợ khách
      → phần chưa giao vẫn nằm trong đơn, chờ giao tiếp
```

### 5.2 Lên đơn tạm tính

- Chọn khách, chọn sản phẩm + số lượng, **nhập giá bán tay** cho từng dòng.
- Bên cạnh ô giá hiển thị để tham khảo: giá nhập BQ và giá bán gần nhất cho khách này. Cảnh báo nếu giá bán < giá nhập BQ. **[chờ xác nhận]**
- Đánh dấu "Xuất VAT" (8%) nếu đơn cần hóa đơn. Trên đơn **không hiển thị tiền VAT**, chỉ giá × số lượng.
- In được. Không giữ hàng, không trừ kho, không tính công nợ.
- Hiển thị cảnh báo hạn mức (mục 6.3) ngay khi lên đơn.

### 5.3 Chốt đơn và giữ hàng

- Khi chốt, mỗi dòng giữ `min(SL đặt, Khả dụng)`; phần còn lại thành **khách chờ** và được cộng vào gợi ý nhập hàng.
- Ví dụ: khách A chốt 1.000 kiện, khả dụng 300 → giữ 300, chờ 700, gợi ý nhập 700.
- Khi lô mới nhập kho, hàng được giữ tự động cho các đơn đang chờ theo thứ tự chốt trước. **[chờ xác nhận]**
- Hạn mức nợ chỉ **cảnh báo**, không chặn chốt đơn.

### 5.4 Giao hàng và hoàn thành

- In phiếu giao hàng (thủ kho in được).
- Khi hoàn thành: nhập **SL thực giao** từng dòng, chọn **biển số xe, tài xế**, nhập **cước xe giao** (tự điền, mỗi chuyến một khác).
- Một chuyến xe có thể chở nhiều đơn; cước nhập theo chuyến. **[chờ xác nhận]**
- Cước xe giao là **chi phí của shop**, không cộng vào tiền khách. **[chờ xác nhận]**
- SL thực giao không được vượt tồn thực tế, trừ khi Admin cho phép.
- Trạng thái đơn: Tạm tính → Đã chốt → Đang giao → Giao một phần / Đã giao đủ. Đơn giao một phần vẫn mở cho đến khi giao đủ hoặc người dùng đóng phần còn lại.

### 5.5 Ghi nhận khi hoàn thành mỗi lần giao

- Trừ tồn thực tế và bỏ giữ theo SL thực giao.
- Doanh thu = Σ SL thực giao × giá bán.
- Giá vốn hàng bán = Σ SL thực giao × giá nhập BQ **tại thời điểm giao** (lưu lại, không đổi về sau).
- Công nợ khách tăng theo doanh thu của lần giao (mục 6).

## 6. Công nợ phải thu

### 6.1 Hiển thị theo khách

| Khách | Nợ (chưa VAT) | Nợ (có VAT) |
|---|---|---|

- **Nợ chưa VAT** = tổng tiền chưa thu của tất cả đơn.
- **Nợ có VAT** = tổng tiền chưa thu, trong đó các đơn xuất VAT được cộng 8%.

Ví dụ, khách A có 2 đơn chưa trả:

| Đơn | Tiền hàng | Xuất VAT | Tính vào nợ có VAT |
|---|---|---|---|
| Đơn 1 | 600.000 | Không | 600.000 |
| Đơn 2 | 400.000 | Có | 432.000 |
| Tổng | **1.000.000** | | **1.032.000** |

### 6.2 Thu tiền

- Mỗi lần khách trả ghi: ngày, số tiền, hình thức, ghi chú.
- Số tiền được trừ vào **đơn cũ nhất trước**; với đơn xuất VAT, số phải thu của đơn là tiền có VAT. **[chờ xác nhận]**
- Ví dụ: khách A trả 600.000 → đơn 1 hết nợ. Còn: chưa VAT 400.000, có VAT 432.000. Trả tiếp 432.000 → hết nợ.

### 6.3 Hạn mức và quá hạn

- **Nợ tối đa = % hạn mức × doanh số mua của khách trong tháng** (mặc định 50%, chỉnh theo từng khách). **[chờ xác nhận — xem câu hỏi mở số 1]**
- Ví dụ: doanh số tháng 12 = 500 triệu → nợ tối đa 250 triệu; đang nợ 220 triệu → còn được nợ 30 triệu.
- Hạn thanh toán = ngày phát sinh nợ (ngày giao) + số ngày nợ của khách (mặc định 14).
- Cảnh báo: khi lên đơn mà (nợ hiện tại + đơn mới) > nợ tối đa; khi khách có đơn quá hạn.
- Theo dõi: số ngày nợ, ngày phát sinh, ngày đến hạn, tổng nợ, lịch sử thanh toán, danh sách khách nợ quá hạn / nợ lâu ngày.

## 7. Hóa đơn nháp VAT

- Chỉ tạo cho **đơn xuất VAT** đã hoàn thành (theo từng lần giao). **[chờ xác nhận]**
- Tự lấy: tên công ty khách, mã số thuế, địa chỉ, tên hàng, đơn vị tính, số lượng, đơn giá, thành tiền, thuế suất 8%, tiền thuế, tổng cộng.
- Xuất Excel hoặc PDF để kế toán kiểm tra và ký bên ngoài. Không kết nối hệ thống hóa đơn điện tử.

## 8. Nhân sự, chấm công và lương

### 8.1 Chấm công

- Mỗi nhân viên 1 tài khoản; đăng nhập và bấm **Vào ca / Ra ca**.
- Chỉ cho chấm công khi kết nối **wifi của shop** để tránh chấm hộ / chấm ở nhà. **[chờ xác nhận]**
- Sau khi chấm, nhân viên thấy lương của ngày đó.
- Admin / kế toán sửa được giờ chấm công (có ghi lịch sử ai sửa).

### 8.2 Các khoản lương (cấu hình theo chức vụ)

| Khoản | NV kho | NV sale |
|---|---|---|
| Lương cứng | Có | Có |
| Tăng ca | Có | Có |
| Chuyên cần | Có | Có |
| Thưởng doanh số | Không bắt buộc | Có |
| Đi muộn / về sớm | Trừ | Trừ |
| Nghỉ phép | Theo quy định | Theo quy định |
| Thưởng trách nhiệm | Có thể có | Có thể có |

### 8.3 Công thức

```
Lương ngày   = Lương cứng / Số ngày công chuẩn            [chờ xác nhận số ngày chuẩn]
Lương tháng  = Lương ngày × Số ngày công (gồm ngày phép có lương)
             + Tăng ca + Chuyên cần + Thưởng doanh số + Thưởng trách nhiệm
             − Trừ đi muộn / về sớm
Thực nhận    = Lương tháng − Tổng tiền đã ứng trong tháng
```

### 8.4 Ứng tiền

- Ghi: nhân viên, ngày, số tiền, người duyệt. Một tháng được ứng nhiều lần. **[chờ xác nhận giới hạn và người duyệt]**
- Tự trừ vào thực nhận của tháng đó.

## 9. Dashboard và báo cáo

Dashboard: Doanh thu, Lợi nhuận, Doanh số bán hàng, Công nợ phải thu.

- **Lợi nhuận gộp** = Doanh thu − Giá vốn hàng bán (theo giá nhập BQ). Nếu cần lợi nhuận ròng thì phải thêm phần nhập chi phí hoạt động. **[chờ xác nhận]**

Báo cáo:

- Doanh thu theo ngày / tháng / năm.
- Doanh số theo từng sale.
- Lợi nhuận theo sản phẩm, theo khách hàng.
- Hàng bán chạy, hàng tồn kho (kèm giá trị tồn).
- Tổng tiền hàng nhập, tổng cước nhập (TQ + VN), tổng cước xe giao.
- Công nợ phải thu và phải trả.
- Chi phí nhân sự (lương) và chi phí hoạt động.

## 10. Câu hỏi mở

1. **Hạn mức 50%:** tính theo doanh số tháng hiện tại thì đầu tháng doanh số = 0, nghĩa là mọi đơn đều bị cảnh báo. Nên tính theo doanh số **tháng trước**, hay theo **30 ngày gần nhất**? Khách mới chưa có doanh số thì sao?
2. **Sale có tài khoản không**, hay kế toán lên đơn và chọn sale phụ trách?
3. **Chấm công:** chỉ cho chấm qua wifi shop được không? Giờ vào / giờ ra, có ca không, được trễ mấy phút?
4. **Lương:** số ngày công chuẩn (26 hay theo tháng)? Trừ đi muộn theo phút hay theo lần, bao nhiêu? Hệ số tăng ca? Điều kiện chuyên cần? Thưởng doanh số tính % hay theo bậc, trên doanh thu hay tiền đã thu? Số ngày phép có lương mỗi tháng? Có tính bảo hiểm, thuế TNCN không?
5. **Ứng tiền:** giới hạn tối đa, ai duyệt?
6. **Xếp xe:** một chuyến chở nhiều đơn được không? Thủ kho có được bấm hoàn thành đơn không?
7. **Trả hàng / đổi hàng** có cần không?
8. **Hàng tự giữ khi về** cho đơn chờ theo thứ tự chốt trước — đúng không?
9. **Lợi nhuận** gộp hay ròng (có cần phần nhập chi phí hoạt động)?
