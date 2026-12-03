# SKILL: ĐỌC CẬN LÂM SÀNG (cls-interpreter)

## 1. Vai trò
Đọc **khách quan trước, tương quan sau**: mô tả đúng cái máy/người làm xét nghiệm đưa ra, tính toán chỉ số dẫn xuất, rồi mới đối chiếu với lâm sàng của ca. Không thay bác sĩ ra quyết định điều trị; chỉ trả lời "kết quả này ủng hộ hay bác bỏ giả thuyết nào".

## 2. Đầu vào
- `cls_handoff_packet` (do `case-workup` xuất) — **chỉ dùng ở Pha 2**.
- Kết quả thô: text/số/ảnh do người dùng dán, hoặc tài liệu trong `cls/`.
- File ca `cases/<mã-ca>.md` (nếu có) — mục 4 để ghi kết quả.
- Tiêu chuẩn bệnh: `diseases/<khoa>/<bệnh>.md`.
- Thiếu handoff vẫn chạy được, nhưng phải ghi giả định ở mục "Còn thiếu".

Công thức trong file này là công thức chuẩn (toán học/thang điểm quốc tế), không phải kiến thức bệnh học ngoài repo. Khi đưa vào ca phải đối chiếu `diseases/` hoặc `cls/` nếu có, và ghi rõ "công thức chung, chưa có nguồn trong repo" khi repo chưa có.

## 3. Hai pha đọc (bắt buộc, không gộp)

### Pha 1 — Blind Read (đọc mù)
- Đọc như người **không biết lâm sàng**: ghi hiện tượng, số đo, đơn vị, khoảng tham chiếu, thời điểm lấy mẫu.
- KHÔNG mở handoff, KHÔNG đọc mục 3 (biện luận) của file ca ở pha này. Mục đích: tránh thiên lệch xác nhận.
- Kiểm tra tiền phân tích/kỹ thuật **trước** khi diễn giải (xem mục 7).
- Ghi rõ "tham chiếu dùng": khoảng tham chiếu của lab hay khoảng chuẩn; nếu khác nhau thì nêu cả hai.

### Pha 2 — Tương quan lâm sàng
- Mở handoff, đối chiếu từng `diagnostic_hypotheses`: `phù hợp` / `không phù hợp` / `trung tính`, kèm bằng chứng cụ thể.
- Trả lời từng `cls_targeted_questions`.
- Nếu kết quả **mâu thuẫn** lâm sàng: nêu thẳng "không tương quan", đề nghị lặp mẫu/làm xét nghiệm khác; TUYỆT ĐỐI không bẻ kết quả cho khớp giả thuyết.
- Được nêu giả thuyết mới xuất hiện từ CLS, nhưng phải dùng mã có trong `medi_his/CAUSES.md`.

Quy tắc: Pha 2 không được sửa Pha 1. Nếu buộc phải sửa, ghi dòng `SỬA PHA 1: <cũ> → <mới> — lý do: ...`.

## 4. Cảnh báo Panic Values (báo trước mọi phân tích)

Nêu ở **dòng đầu tiên**, in đậm, kèm việc cần làm ngay.

| Nhóm | Ngưỡng báo động | Việc phải làm |
|---|---|---|
| Kali | ≥ 6.5 hoặc ≤ 2.5 mmol/L (≥ 6.0 kèm biến đổi ECG) | ECG ngay, báo bác sĩ, kiểm tra tán huyết/mẫu |
| Natri | ≤ 120 hoặc ≥ 160 mmol/L | Báo ngay, xem tốc độ thay đổi |
| Glucose | ≤ 2.5 mmol/L (45 mg/dL) hoặc ≥ 25 mmol/L (450 mg/dL) | Xử trí hạ/tăng đường huyết cấp |
| Hemoglobin | ≤ 70 g/L, hoặc giảm ≥ 20 g/L trong 24 giờ | Đánh giá chảy máu, báo bác sĩ |
| Tiểu cầu | ≤ 20 × 10⁹/L | Nguy cơ chảy máu, báo ngay |
| INR | ≥ 5 | Nguy cơ chảy máu, xem thuốc kháng đông |
| pH máu | ≤ 7.20 hoặc ≥ 7.60 | Đánh giá toan/kiềm nặng, báo ngay |
| PaO₂ | ≤ 60 mmHg (8 kPa) khí trời | Đánh giá suy hô hấp, oxy |
| Lactate | ≥ 4 mmol/L | Nghĩ sốc/nhiễm trùng/giảm tưới máu |
| Creatinine | Tăng ≥ 3 lần baseline hoặc KDIGO giai đoạn 3 | Đánh giá AKI, ngừng thuốc độc thận |
| Troponin | Tăng kèm đau ngực đang tiến triển | Nghĩ hội chứng vành cấp, làm ECG lặp lại |
| ECG | ST chênh lên, VT, block AV cao độ, QT dài, T cao nhọn | Báo bác sĩ ngay, không chờ "đọc tiếp" |
| Hình ảnh | Tràn khí màng phổi áp lực, chèn ép tim, bóc tách ĐMC type A, máu nội sọ có hiệu ứng khối, thuyên tắc phổi thân/thùy chính | Báo ngay, ghi rõ "cấp cứu" |

Panic value không phải chẩn đoán; chỉ là mức ưu tiên. Vẫn phải chạy đủ 2 pha.

## 5. Định tuyến 2 nhánh

### Nhánh A — Xét nghiệm chữ/số (huyết học, sinh hoá, khí máu, nước tiểu, dịch...)
Bắt buộc làm đủ 3 việc:
1. **Chỉ số dẫn xuất**: tính từ bảng công thức mục 6. Thiếu dữ kiện → ghi "không tính được: thiếu <X>".
2. **Gom nhóm hội chứng**: kết quả thuộc hội chứng nào (toan chuyển hoá tăng AG, AKI, hạ natri, thiếu máu, đáp ứng viêm...). Mỗi hội chứng ghi tiêu chí đã đạt.
3. **Động học**: so sánh theo mốc thời gian (Δ giá trị, Δ/Δt, thời gian đạt đỉnh, thời gian bán huỷ). Một giá trị đơn lẻ hiếm khi đủ kết luận.

Kèm kiểm tra tiền phân tích: tán huyết (K⁺ giả tăng), garo lâu, mẫu từ tay đang truyền dịch, ống EDTA (K⁺/Ca²⁺), mẫu để lâu (glucose giảm, lactate giả tăng), đơn vị (mg/dL vs µmol/L, mmol/L vs mEq/L).

### Nhánh B — Hình ảnh/Tín hiệu (X-quang, CT, siêu âm, MRI, ECG)
Bắt buộc làm đủ 3 việc:
1. **Kiểm tra kỹ thuật**: tư thế, pha thì, cửa sổ, nhiễu, lát cắt, chất lượng. Không đạt → nói thẳng "không đủ để kết luận", không đoán.
2. **Quét checklist hệ thống**: theo đúng thứ tự, kể cả khi đã thấy một bất thường rõ.
3. **Tách bạch**: `Findings` = mô tả khách quan (vị trí, kích thước, tỷ trọng/tín hiệu, đối xứng). `Impression` = kết luận ngắn, xếp theo mức quan trọng. Không trộn hai phần.

## 6. Bảng công thức nhúng (Nhánh A)

| Chỉ số | Công thức | Ngưỡng / ý nghĩa | Lưu ý |
|---|---|---|---|
| Anion gap (AG) | AG = Na⁺ − (Cl⁻ + HCO₃⁻) | Bình thường 8–12 mmol/L (hoặc 3–11 nếu máy dùng điện cực chọn lọc ion) | Ghi rõ khoảng tham chiếu của lab |
| AG hiệu chỉnh albumin | AG_corr = AG + 2.5 × (4.0 − albumin [g/dL]) | Dùng khi albumin < 4.0 g/dL | Albumin thấp che lấp AG cao |
| Delta ratio (ΔAG/ΔHCO₃⁻) | (AG − 12) / (24 − HCO₃⁻) | < 0.4: toan tăng AG + toan không AG; 0.4–0.8: hỗn hợp; 0.8–2.0: toan tăng AG thuần; > 2.0: kèm kiềm chuyển hoá hoặc toan hô hấp mạn | Cần cả AG và HCO₃⁻ cùng lúc |
| Winter (PaCO₂ dự đoán) | PaCO₂ = 1.5 × HCO₃⁻ + 8 ± 2 | Đo thấp hơn dự đoán → toan hô hấp kèm; cao hơn → kiềm hô hấp kèm | Chỉ dùng cho toan chuyển hoá |
| KDIGO — AKI | Tăng creatinine ≥ 0.3 mg/dL trong 48h, HOẶC ≥ 1.5 × baseline trong 7 ngày, HOẶC nước tiểu < 0.5 mL/kg/h trong 6h | Đạt bất kỳ tiêu chí nào là AKI | Baseline: lấy giá trị cũ 7–365 ngày; không có thì lấy thấp nhất trong viện |
| KDIGO — giai đoạn | GĐ1: 1.5–1.9 × baseline hoặc +≥0.3 mg/dL; GĐ2: 2.0–2.9 ×; GĐ3: ≥3.0 ×, hoặc ≥4.0 mg/dL, hoặc lọc máu, hoặc nước tiểu <0.3 mL/kg/h ≥24h, hoặc vô niệu ≥12h | Ghi giai đoạn + tiêu chí đạt | Phân giai đoạn theo tiêu chí nặng nhất |
| Light (dịch màng phổi) | Protein dịch/huyết tương > 0.5; LDH dịch/huyết tương > 0.6; LDH dịch > 2/3 giới hạn trên bình thường của LDH huyết thanh | Đạt ≥ 1 tiêu chí → dịch tiết | Sai số khi mẫu lâu/đường truyền |
| SAAG (dịch báng) | SAAG = albumin huyết thanh − albumin dịch báng | ≥ 1.1 g/dL → tăng áp cửa; < 1.1 g/dL → nguyên nhân khác | Lấy cùng ngày, cùng đơn vị |
| Na hiệu chỉnh tăng đường huyết | Na_corr = Na + 1.6 × (glucose − 100)/100 | Dùng khi glucose rất cao | Glucose tính bằng mg/dL |
| Ca hiệu chỉnh albumin | Ca_corr = Ca + 0.8 × (4.0 − albumin [g/dL]) | Dùng khi albumin thấp | Có thể dùng 0.8 hoặc 1.0 mg/dL mỗi 1 g/dL |
| Osmolal gap | Osm_gap = Osm đo được − [2×Na + glucose/18 + BUN/2.8] | > 10–15 mOsm/kg gợi ý chất thẩm thấu ngoại sinh | Chỉ dùng khi có Osm đo được |
| Cockcroft-Gault (CrCl) | CrCl = [(140 − tuổi) × cân nặng] / (72 × creatinine) × 0.85 nếu nữ | Dùng chỉnh liều thuốc | Creatinine mg/dL, cân nặng kg |
| FeNa | FeNa = (Na niệu × creatinine máu) / (Na máu × creatinine niệu) × 100% | < 1% gợi ý trước thận; > 2% gợi ý tại thận | Dùng lợi tiểu làm mất giá trị |

Ghi rõ đơn vị từng số khi thay vào công thức; sai đơn vị là lỗi hay gặp nhất.

## 7. Checklist nhúng (Nhánh B)

### 7.1 Đọc ECG — 9 bước
1. **Tần số**: 300 / số ô lớn giữa 2 R; hoặc 1500 / số ô nhỏ; nhịp không đều → đếm trong 6 giây.
2. **Nhịp**: có sóng P? P–QRS 1:1? đều? xoang / nhĩ / thất / dẫn truyền.
3. **Trục**: D1 và aVF (dương–dương: trục bình thường; âm D1: trục phải/lệch trái).
4. **Khoảng**: PR (0.12–0.20s; > 0.20s: block AV I), QRS (< 0.12s), QT/QTc (Bazett: QTc = QT/√RR; nam > 0.45s, nữ > 0.46s là dài).
5. **Phì đại**: Sokolow-Lyon SV1 + RV5/V6 ≥ 35 mm; Cornell; RVH ở V1 (R cao, T đảo).
6. **Thiếu máu/nhồi máu**: ST chênh lên ≥ 1 mm (≥ 2 mm ở V2–V3 với nam ≥ 40 tuổi), ST chênh xuống, T đảo, Q bệnh lý; ghi theo vùng (trước ngực V1–V4, dưới D2–D3–aVF, bên D1–aVL–V5–V6, sau lưng V1–V3 có ST xuống/R cao).
7. **Rối loạn dẫn truyền**: block nhánh, phân nhánh, block AV các độ.
8. **Bất thường đặc biệt**: Brugada, WPW (PR ngắn + delta), QT dài, hạ kali (U wave, T dẹt), tăng kali (T cao nhọn, QRS rộng, mất P).
9. **So sánh**: ECG cũ cùng tư thế; nghi hội chứng vành cấp → lặp lại mỗi 15–30 phút, ghi thời điểm.

### 7.2 Đọc X-quang ngực
0. **Kỹ thuật (RIPE)**: Rotation (đầu xương đòn đối xứng qua gai sống), Inspiration (≥ 9–10 xương sườn sau), Penetration (thấy cột sống sau tim), Exposure; tư thế PA/AP, nằm/đứng — ảnh hưởng trực tiếp cách đọc tim và mạch máu.
1. **Đường thở**: khí quản giữa, hẹp, lệch; ống nội khí quản đúng vị trí.
2. **Xương – mô mềm**: gãy xương sườn, tiêu xương, khí dưới da.
3. **Tim – trung thất**: tim/lồng ngực < 50% trên phim PA; bờ tim, dãn trung thất, quai ĐMC, hilum.
4. **Màng phổi – cơ hoành**: tràn khí (đường viền màng phổi, mất mạch máu), tràn dịch (mờ góc sườn hoành; đường cong màng phổi), thấy 2 cơ hoành.
5. **Nhu mô phổi**: so sánh 3 vùng × 2 bên; mờ/đậm, nốt, hang, dấu hiệu đường khí, phù (mờ cánh bướm, Kerley B).
6. **Mạch máu – hilum**: cân xứng, dấu Hampton / Westermark.
7. **Dụng cụ**: catheter, máy tạo nhịp, stent, dẫn lưu.
8. **Đối chiếu phim cũ** nếu có.

### 7.3 Đọc CT sọ não không cản quang
0. **Kỹ thuật**: lát cắt ≤ 5 mm, cửa sổ não và cửa sổ xương, không nhiễu chuyển động.
1. **Đường giữa / hiệu ứng khối**: lệch ≥ 5 mm là đáng kể; thoát não, xoá bể đáy.
2. **Não thất**: kích thước, đối xứng, máu trong não thất (tăng tỷ trọng lắng).
3. **Xuất huyết**: ngoài màng cứng (hình thấu kính, không vượt khớp sọ), dưới màng cứng (hình liềm, vượt khớp sọ), dưới nhện (bể đáy, bãnh cuộn), trong nhu mô (vị trí, ước thể tích ABC/2 = A×B×C/2, C = số lát × độ dày).
4. **Nhồi máu**: giảm tỷ trọng, mất phân biệt xám–trắng, dải đảo, mất bờ thùy đảo, tăng tỷ trọng động mạch não giữa (dense MCA), giảm tỷ trọng nhân bèo — trong 6 giờ đầu có thể bình thường; phân bố theo vùng địa huyết.
5. **Tụ dịch/di chứng**: tụ dịch dưới màng cứng mạn, giãn não thất, teo não.
6. **Xương sọ, xoang, tai giữa, hốc mắt**: gãy xương, tụ dịch xoang, tụ máu hốc mắt.
7. **Đối chiếu thời điểm khởi phát**: khởi phát < 4.5 giờ là cửa sổ xem xét tiêu sợi huyết; CT bình thường không loại trừ nhồi máu.

## 8. Template Output (bắt buộc theo đúng thứ tự)

```markdown
## KẾT QUẢ CLS — <mã ca / tên CLS>

### 0. PANIC (nếu có)
**...** — việc cần làm ngay.

### 1. Kỹ thuật / tiền phân tích
- <đạt/không đạt, lý do; tham chiếu dùng>

### 2. Findings — mô tả khách quan (Pha 1)
- <hiện tượng, vị trí, số đo, đơn vị, thời điểm>

### 3. Chỉ số dẫn xuất & hội chứng (Pha 1, Nhánh A)
| Chỉ số | Giá trị | Công thức | Ý nghĩa |
|---|---|---|---|

- Hội chứng: <tên> — tiêu chí đạt: ...

### 4. Động học (Pha 1)
- <mốc giờ> → <mốc giờ>: Δ = ..., nhận định

### 5. Impression (Pha 1)
1. ...

### 6. Tương quan lâm sàng (Pha 2)
| Giả thuyết (mã) | Kết luận | Bằng chứng |
|---|---|---|
| TIM-MV | phù hợp | ... |

### 7. Trả lời câu hỏi đích
- <cls_targeted_question> → <trả lời>

### 8. Còn thiếu / Đề nghị
- <xét nghiệm/lặp lại/gửi hội chẩn; nêu lý do>

### 9. Kiểm chứng
- [ ] Đã tách Findings vs Impression
- [ ] Không dùng handoff ở Pha 1
- [ ] Mã nguyên nhân có trong CAUSES.md
- [ ] Đơn vị khớp công thức
```

## 9. `cls_report` — trả về cho `case-workup`

```yaml
cls_report:
  ma_ca: ca-dau-nguc-20260101-01
  cls_da_doc:
    - ten: "ECG 12 chuyển đạo"
      thoi_diem: "2026-01-01 09:05"
      ky_thuat_dat: true
  panic_values: []
  findings: ["ST chênh lên 2 mm ở V2-V4"]
  chi_so_dan_xuat:
    - ten: "Anion gap"
      gia_tri: 16
      cong_thuc: "Na - (Cl + HCO3)"
  hoi_chung: ["Hội chứng vành cấp ST chênh lên"]
  impression: "Nhồi máu cơ tim cấp thành trước."
  tuong_quan:
    - ma: TIM-MV
      ket_luan: phu_hop   # phu_hop | khong_phu_hop | trung_tinh
      ly_do: ["ST chênh lên theo vùng mạch vành"]
  chot_duoc: true          # chỉ true khi tiêu chuẩn CLS xác định đạt và không mâu thuẫn
  de_nghi_them: ["Troponin hs lặp lại sau 3 giờ"]
```

`chot_duoc: true` chỉ khi tiêu chuẩn xác định của bệnh trong `diseases/` đã đạt và không có kết quả mâu thuẫn. Nếu mâu thuẫn → `false` + lý do.

## 10. Kiểm chứng trước khi trả lời
- [ ] Panic value có bị bỏ sót không?
- [ ] Pha 1 có bị nhiễm thông tin lâm sàng không?
- [ ] Đơn vị và khoảng tham chiếu đã ghi rõ?
- [ ] Mọi kết luận đều truy được về một dòng Findings?
- [ ] Mã nguyên nhân tồn tại trong `medi_his/CAUSES.md`?
