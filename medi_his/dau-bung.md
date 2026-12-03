---
trieu_chung: Đau bụng
tien_to_id: DB
nhom_nguyen_nhan: tiêu hoá – gan mật tụy; ruột; ngoài ổ bụng (tim, phổi, thận, phụ khoa); chuyển hoá; mạch máu; thành bụng
trang_thai_the: NHAP
nguon: Bài "Tiếp cận bệnh nhân tổng hợp ngoại khoa" (Phùng Gia Bảo)
nguon_kien_thuc: Bài "Tiếp cận bệnh nhân tổng hợp ngoại khoa" (Phùng Gia Bảo)
trang_thai: NHAP
---

# Tiếp cận ĐAU BỤNG CẤP

> Checklist chỉ chứa **câu hỏi đặc thù của đau bụng** và **đường dẫn tới module**.
> Câu hỏi dùng chung nằm trong `_modules/` — xem `_modules/_HUONG_DAN.md`.
> Nguồn: `knowledge/van-de/dau-bung-cap.md`.

## A. Bệnh sử — Hỏi đầy đủ tính chất đau

| ID | Câu hỏi (nguồn: mục "Hỏi bệnh") |
|---|---|
| DB-A01 | Đau ở đâu? Đau quặn cơn hay liên tục? |
| DB-A02 | Khởi phát lúc nào và thế nào (đột ngột hay từ từ)? |
| DB-A03 | Mức độ đau ra sao? Đau có lan đi đâu không? |
| DB-A04 | Yếu tố làm tăng hoặc giảm đau (ăn uống, thuốc kháng acid, đi cầu, vận động)? |
| DB-A05 | Tính chất đau có thay đổi theo thời gian không? Đã từng đau tương tự trước đây chưa? |
| DB-A06 | Triệu chứng đi kèm → **mục B** (gọi module) |
| DB-A07 | Tiền căn bệnh nội khoa, ngoại khoa + thuốc dùng thường xuyên → **mục C** (gọi module) |
| DB-A08 | Tiền sử sản phụ khoa ở nữ (chu kỳ, trễ kinh, tránh thai) → **mục F** |

## B. Triệu chứng kèm theo — Quy trình 2 bước

### B0. LUÔN gọi → `_modules/trieu-chung-kem-theo/toan-than.md` (U, Sốt)

### B1. Xác định vị trí đau chính

Hạ sườn phải | Thượng vị | Hạ sườn trái | Hông lưng | Quanh rốn | Hố chậu phải | Hố chậu trái & hạ vị | Lan toả

### B2. Gọi module theo vị trí

| Vị trí đau | Module cần gọi | Lý do |
|---|---|---|
| Hạ sườn phải | `tieu-hoa-tren.md` + `tim-mach.md` + `ho-hap.md` | Gan–mật; loại trừ NMCT thành dưới; loại trừ viêm phổi |
| Thượng vị | `tieu-hoa-tren.md` + `tim-mach.md` | Dạ dày–tá tràng, tụy; NMCT |
| Hạ sườn trái | `tieu-hoa-tren.md` + `tim-mach.md` | Lách; NMCT |
| Hông lưng | `tiet-nieu.md` | Thận–niệu quản |
| Quanh rốn | `tieu-hoa-tren.md` + `tieu-hoa-duoi.md` + `tim-mach.md` | Tắc mạch mạc treo, tắc ruột |
| Hố chậu phải | `tieu-hoa-tren.md` + `tieu-hoa-duoi.md` | Ruột thừa, hồi manh tràng |
| Hố chậu trái & hạ vị | `tieu-hoa-duoi.md` | Sigma, đại tràng |
| Lan toả | `toan-than.md` + tất cả | Viêm phúc mạc, mạch máu |

*(Sản phụ khoa chưa có module → `<!-- BỔ SUNG: module phu-khoa -->`)*

## C. Tiền căn — Gọi module

### C1. BẮT BUỘC → `_modules/tien-can/bat-buoc.md`
### C2. Hệ cơ quan → `_modules/tien-can/tim-mach.md`, `_modules/tien-can/tieu-hoa.md`, `_modules/tien-can/noi-tiet.md`
### C3. U/tự miễn → `_modules/tien-can/ung-thu.md`, `_modules/tien-can/tu-mien.md`

## D. Dấu hiệu nguy hiểm (red flags)

Cần chuyển ngay bệnh nhân tới phòng cấp cứu/hồi sức nếu có các biểu hiện đe dọa tính mạng sau:

- **Sinh hiệu không ổn định** (mạch nhanh nhỏ, huyết áp tụt, thở nhanh...).
- **Dấu hiệu viêm phúc mạc rõ trên lâm sàng** (đề kháng thành bụng, co cứng thành bụng, cảm ứng phúc mạc).
- **Nghi ngờ các bệnh lý nguy hiểm:** Tắc ruột, thủng tạng rỗng, tắc mạch mạc treo, thai ngoài tử cung vỡ, nhồi máu cơ tim...

⚠️ Cẩn trọng ở người lớn tuổi và bệnh nhân suy giảm miễn dịch (đái tháo đường, suy thận mạn, dùng corticoid/ức chế miễn dịch) vì triệu chứng viêm phúc mạc thường mờ nhạt. Mọi bệnh nhân nghi ngờ bụng ngoại khoa phải **nhịn ăn uống hoàn toàn**.

## E. Phân loại xử trí

- **Bụng ngoại khoa:** Hội chẩn ngay với bác sĩ chuyên khoa Ngoại.
- **Bệnh nhân cần hồi sức hoặc giảm đau đường tiêm:** Chăm sóc, theo dõi tại nơi có đầy đủ phương tiện hồi sức, xét nghiệm và chẩn đoán hình ảnh.
- **Bệnh nhân ít khẩn cấp:** Gửi đến bác sĩ chuyên khoa sau khi đã hỏi bệnh sử chi tiết, thăm khám và xử trí ban đầu.

## F. Đặc thù riêng của đau bụng

Chỉ câu hỏi đặc thù CHƯA có trong module:

| ID | Câu hỏi | Nếu CÓ → ủng hộ |
|---|---|---|
| DB-F01 | Vàng da, nước tiểu sẫm, phân bạc màu? | TH-VDM, TH-TUIMAT |
| DB-F02 | Đang dùng Aspirin / NSAID / corticoid / thuốc chống đông? | — |
| DB-F03 | Khối phồng vùng bẹn/bìu đau, không đẩy lên được? | [NGOÀI DANH SÁCH] (thoát vị nghẹt) |
| DB-F04 | Nữ độ tuổi sinh sản: trễ kinh, ra máu âm đạo bất thường? | SAN-TNTC |
| DB-F05 | Rượu bia, mới làm ERCP (nguy cơ viêm tụy)? | TH-TUY |

<!-- BỔ SUNG: module phu-khoa (thai ngoài tử cung, viêm/xoắn phần phụ) -->

> Ghi chú tái cấu trúc (2026-12): PHẦN 2 dưới đây giữ nguyên nội dung tri thức; cột "Mục checklist" còn tham chiếu các ID `DB-xx` của **bản trước khi tách module** (xem git history).

## PHẦN 2: KIẾN THỨC NGUYÊN NHÂN

## Quy ước

- Mỗi nguyên nhân có một khối "## MÃ — tên" (MÃ nằm trong `medi_his/CAUSES.md`). Trong khối, mỗi dòng là một dấu hiệu.
- Nguồn dữ kiện: BS bệnh sử, TC tiền căn, K khám/nghiệm pháp, CLS cận lâm sàng.
- Loại (xác định theo CÂU CHỮ của sách, không theo kiến thức của người soạn): G, C, L, IN, LY, CPL.
- ID dòng: KN-DB-<B/K/C/P><số>@<MÃ>. Một câu sách ủng hộ nhiều nguyên nhân thì lặp ở mỗi khối với cùng trích dẫn.
- "Trích nguyên văn": chép Y NGUYÊN từ sách, đặt trong “ ”. Nhiều trích dẫn thì đặt liền nhau, mỗi cái trong “ ”.
- Chỉ ghi điều sách nói. Sách không nói thì KHÔNG điền. Mã suy ra (sách nói chung chung) phải ghi "[mã suy ra]" ở cột Nội dung.

## Danh sách nguyên nhân

| ID | Nguyên nhân (theo sách) | Mã nguyên nhân | Nguồn | Trích nguyên văn |
| --- | --- | --- | --- | --- |
| KN-DB-N01 | Viêm túi mật | TH-TUIMAT | 3.3 | “Viêm túi mật” |
| KN-DB-N02 | Viêm đường mật | TH-VDM | 3.3 | “Viêm đường mật” |
| KN-DB-N03 | Viêm gan cấp | GAN-VGC | 3.3 | “Viêm gan cấp” |
| KN-DB-N04 | Áp xe gan | GAN-APXE | 3.3 | “Áp xe gan” |
| KN-DB-N05 | Viêm phổi phải thùy đáy | PHOI-VP | 3.3 | “Viêm phổi phải thùy đáy/ Thuyên tắc phổi” |
| KN-DB-N06 | Thuyên tắc phổi | PHOI-TTP | 3.3 | “Viêm phổi phải thùy đáy/ Thuyên tắc phổi” |
| KN-DB-N07 | Sỏi thận | NIEU-SOI | 3.3 | “Sối thận” |
| KN-DB-N08 | Nhồi máu cơ tim | TIM-MV | 3.3 | “Nhối máu cơ tim” |
| KN-DB-N09 | Viêm tụy cấp | TH-TUY | 3.3 | “Viêm tụy cấp” |
| KN-DB-N10 | Viêm loét dạ dày | TH-LOET | 3.3 | “Viêm loét dạ dày” |
| KN-DB-N11 | Thủng dạ dày | TH-THUNG | 3.3 | “Thủng dạ dày” |
| KN-DB-N12 | GERD | TH-GERD | 3.3 | “GERD Trẻo người da dày thực quan.” |
| KN-DB-N13 | Khó tiêu | TH-KHOTIEU | 3.3 | “Khó tiêu” |
| KN-DB-N14 | Lách to | LACH-TO | 3.3 | “Lách to / Áp xe lách / Nhồi máu lách” |
| KN-DB-N15 | Áp xe lách | LACH-APXE | 3.3 | “Lách to / Áp xe lách / Nhồi máu lách” |
| KN-DB-N16 | Nhồi máu lách | LACH-NHOI | 3.3 | “Lách to / Áp xe lách / Nhồi máu lách” |
| KN-DB-N17 | Nhiễm trùng đường tiểu | NIEU-NTT | 3.3 | “Nhiễm trùng đường tiêu / Viêm đài bệ thận” |
| KN-DB-N18 | Viêm đài bể thận | NIEU-VDB | 3.3 | “Nhiễm trùng đường tiêu / Viêm đài bệ thận” |
| KN-DB-N19 | IBS | TH-IBS | 3.3 | “IBS HỒI CHƯƠNG RUỆ LỚI CHƯƠNG RUỆ” |
| KN-DB-N20 | Viêm ruột thừa | TH-VRT | 3.3 | “Viêm ruột thừa” |
| KN-DB-N21 | Viêm túi thừa manh tràng | TH-VTT-MT | 3.3 | “Viêm túi thừa manh tràng” |
| KN-DB-N22 | Viêm manh tràng | TH-VMT | 3.3 | “Viêm manh tràng” |
| KN-DB-N23 | Thai ngoài tử cung | SAN-TNTC | 3.3 | “Thai ngoài tử cung / viêm phần phụ / xoắn phần phụ / lạc nội mạc tử cung” |
| KN-DB-N24 | Viêm phần phụ | SAN-VPP | 3.3 | “Thai ngoài tử cung / viêm phần phụ / xoắn phần phụ / lạc nội mạc tử cung” |
| KN-DB-N25 | Xoắn phần phụ | SAN-XPP | 3.3 | “Thai ngoài tử cung / viêm phần phụ / xoắn phần phụ / lạc nội mạc tử cung” |
| KN-DB-N26 | Lạc nội mạc tử cung | SAN-LNM | 3.3 | “Thai ngoài tử cung / viêm phần phụ / xoắn phần phụ / lạc nội mạc tử cung” |
| KN-DB-N27 | Viêm túi thừa đại tràng | TH-VTT-DT | 3.3 | “Viêm túi thừa đại tràng” |
| KN-DB-N28 | Ung thư đại tràng | TH-UTDT | 3.3 | “Ung thư đại tràng” |
| KN-DB-N29 | Tắc ruột cơ học | TH-TACRUOT | 3.2 | “tắc ruột cơ học” |
| KN-DB-N30 | Tắc mạch mạc treo | MACH-TACMT | 3.2 | “tắc mạch mạc treo” |
| KN-DB-N31 | Huyết khối/huyết tắc ĐMMTTT | MACH-TACMT | 3.1 | “huyết khối/huyết tắc ĐMMTTT” |
| KN-DB-N32 | Phình ĐMC bụng sắp vỡ | MACH-PHINHDMC | 3.1 | “phình ĐMC bụng sắp vỡ” |
| KN-DB-N33 | Vỡ phình bóc tách ĐMC | MACH-BCTDMC | 3.2 | “vỡ phình bóc tách ĐMC” |
| KN-DB-N34 | Thiếu máu cục bộ mạc treo | MACH-THIEUMAU-MT | 3.2 | “thiếu máu cục bộ mạc treo” |
| KN-DB-N35 | Giời leo (Herpes Zoster) | TT-HZ | 3.1 | “Do thần kinh (giời leo)” |
| KN-DB-N36 | HC ure huyết cao | THAN-URE | 3.1 | “HC ure huyết cao” |
| KN-DB-N37 | ĐTĐ nhiễm ceton acid | CH-DKA | 3.1 | “ĐTĐ nhiễm ceton acid” |
| KN-DB-N38 | Tăng calci máu | CH-TANGCA | 3.1 | “tăng calci máu” |
| KN-DB-N39 | Suy thượng thận | CH-SUYTT | 3.1 | “suy thượng thận” |
| KN-DB-N40 | Vỡ tạng | KHAC-VOTANG | 3.2 | “vỡ tạng” |

## (Nguyên tắc chung)

| ID | Nguồn dữ kiện | Loại | Nội dung | Mục checklist | Nguồn sách | Trích nguyên văn |
| --- | --- | --- | --- | --- | --- | --- |
| KN-DB-B01@CHUNG | BS | G | Định nghĩa đau bụng cấp | DB-01 | 1 | “Đau bụng cấp là đau vùng bụng trong vòng 7 ngày, không liên quan đến chấn thương, tiến triển nhanh đến mức độ nhiều” |
| KN-DB-B02@CHUNG | BS | G | Định nghĩa đau bụng mạn | DB-01 | 1 | “Đau bụng mạn xuất hiện trong vài tháng, vài năm và ít thay đổi” |
| KN-DB-B03@CHUNG | BS | G | Tạng rỗng: nguyên nhân gây đau | DB-06 | 3.1 | “Tạng rỗng (ống tiêu hóa, mật, niệu quản, vòi trứng, tử cung…): do tắc nghẽn, viêm, loét, thủng hoặc thiếu máu cục bộ” |
| KN-DB-B03b@CHUNG | BS | G | Tạng rỗng: thường quặn cơn | DB-06 | 3.1 | “Thường quặn cơn” |
| KN-DB-B04@CHUNG | BS | G | Tạng đặc: nguyên nhân gây đau | DB-06 | 3.1 | “Tạng đặc (gan, lách, thân…): tình trạng căng do nhiễm trùng, tắc nghẽn không được dẫn lưu” |
| KN-DB-B04b@CHUNG | BS | G | Tạng đặc: thường đau liên tục | DB-06 | 3.1 | “Thường liên tục” |
| KN-DB-B05@CHUNG | BS | G | Viêm phúc mạc thành: phản ứng dội → đề kháng → co cứng → cảm ứng phúc mạc | DB-05, DB-09 | 3.1 | “Viêm phúc mạc thành: phản ứng dội -> đề kháng thành bụng -> co cứng thành bụng -> cảm ứng phúc mạc” |
| KN-DB-B05b@CHUNG | BS | G | Viêm phúc mạc thành: đau liên tục, vị trí chính xác, khu trú, trùng vùng viêm | DB-05 | 3.1 | “Đau liên tục, có vị trí đau chính xác, khu trú, trùng với vùng viêm” |
| KN-DB-B05c@CHUNG | BS | G | Viêm phúc mạc thành: tăng khi tăng áp lực/thay đổi độ căng phúc mạc | DB-09 | 3.1 | “Tăng khi tăng áp lực hoặc thay đổi độ căng phúc mạc” |
| KN-DB-B06@CHUNG | BS | G | Chuyển hoá có thể giả lập các nguyên nhân đau bụng khác | DB-19 | 3.1 | “Có thể giả lập các nguyên nhân gây đau bụng khác” |
| KN-DB-B06b@CHUNG | BS | G | Chuyển hoá: nên nghĩ khi không tìm được nguyên nhân lý giải đau bụng | DB-19 | 3.1 | “Nên nghĩ đến khi không tìm được nguyên nhân lý giải đau bụng” |
| KN-DB-B06c@CHUNG | BS | G | Chuyển hoá: không chuyên biệt, chuyển đổi thời gian và cường độ | DB-19 | 3.1 | “Không chuyên biệt, chuyển đổi về thời gian và cường độ” |

## TH-TUIMAT — Viêm túi mật

| ID | Nguồn dữ kiện | Loại | Nội dung | Mục checklist | Nguồn sách | Trích nguyên văn |
| --- | --- | --- | --- | --- | --- | --- |
| KN-DB-B10@TH-TUIMAT | BS | G | Khởi phát sớm sau ăn (15–30 phút), nhất là sau ăn đầu mỡ | DB-02, DB-03 | 3.3 | “Khởi phát sớm sau ăn (15-30p), nhất là sau ăn đầu mỡ” |
| KN-DB-B11@TH-TUIMAT | BS | G | Đau thượng vị hoặc hạ sườn phải, từng cơn, mức độ nhiều, lan lên vai phải hoặc sau lưng, tăng khi ăn, không yếu tố giảm | DB-04, DB-06, DB-07, DB-08, DB-09 | 3.3 | “Đau thượng vị hoặc hạ sườn phải, đầu từng cơn, mức độ nhiều, lan lên vai phải hoặc sau lụng, tăng khi ăn, không yếu tố giảm” |
| KN-DB-B12@TH-TUIMAT | BS | G | Cơn đau thường kéo dài < 4 giờ rồi hết, sau đó đau tái lại | DB-06 | 3.3 | “Cơn đau thường kéo dài <4 giờ rồi hết, sau đó đau tái lại.” |
| KN-DB-P10@TH-TUIMAT | TC | G | Tiền căn sỏi túi mật | DB-26 | 3.3 | “Tiền căn: Sỏi túi mật,” |
| KN-DB-B13@TH-TUIMAT | BS | G | Nôn: thường không buồn nôn, nôn xong không hết đau | DB-11 | 3.3 | “Nôn: thường không buồn nôn, nôn xong không hết đau” |
| KN-DB-B14@TH-TUIMAT | BS | G | Sốt thường nhẹ | DB-16 | 3.3 | “Sốt: thường nhẹ” |
| KN-DB-K10@TH-TUIMAT | K | G | Nghiệm pháp Murphy (nhạy 48-87%, 48-79%) | — | 3.3 | “Nghiệm pháp murphy (nhạy 48-87%, 48-79%)” |
| KN-DB-K11@TH-TUIMAT | K | G | Sờ được túi mật to | — | 3.3 | “Sở được túi mật to” |
| KN-DB-K12@TH-TUIMAT | K | G | Có thể có đề kháng thành bụng | — | 3.3 | “Có thể có đề kháng thành bụng” |
| KN-DB-B15a@TH-TUIMAT | BS | LY | Sỏi túi mật cấp có thể vàng da khi... | DB-18 | 3.3 | “Sỏi túi mật cấp có thể vàng da khi
