# SKILL: BIỆN LUẬN CA (case-workup)

## 1. Vai trò
Đầu mối của ca bệnh: khôi phục ngữ cảnh, hỏi bệnh, ghi dữ kiện, biện luận sơ bộ, quyết định cần CLS gì và bàn giao cho `cls-interpreter`.
Skill này **không đọc kết quả CLS**: chỉ ghi nhận "đã đề nghị" cho tới khi nhận `cls_report`.

## 2. Quy tắc cốt lõi
- KHÔNG dùng kiến thức ngoài repo; chỉ `medi_his/`, `diseases/`, `knowledge/`.
- KHÔNG bịa dữ kiện. Thiếu → "CẦN HỎI THÊM", không mặc định "không có".
- KHÔNG chốt chẩn đoán xác định khi chưa có CLS; tối đa "sơ bộ" / "phân biệt".
- Mỗi dữ kiện ghi kèm nguồn: `BS` (bệnh sử), `TC` (tiền căn), `K` (khám), và ID checklist (`DN-05`) nếu có.
- Nguyên nhân chỉ dùng mã trong `medi_his/CAUSES.md`.
- `cases/*.md`: xuất TOÀN BỘ file sau khi sửa.

## 3. Quy trình 6 bước

**B0 — Khôi phục.** Đọc `cases/<mã-ca>.md`. Chưa có → copy `cases/_TEMPLATE.md` sang `cases/<mã-ca>.md`, ghi ngày, đặt trạng thái "Đang thu thập". Người dùng không cho mã ca → hỏi hoặc tự đặt theo mẫu `ca-<triệu-chứng>-<YYYYMMDD>-01`.

**B1 — Chọn checklist.** `medi_his/INDEX.md` → `medi_his/<triệu-chứng>.md`. Triệu chứng chưa có file → ghi vào "CẦN HỎI THÊM", không tự dựng checklist, không tự tạo file trong `medi_his/` (việc đó là của `kb-curator`).

**B2 — Hỏi bệnh.** Đi lần lượt mục A (bệnh sử), B (triệu chứng kèm), C (tiền căn) của file checklist. Chỉ hỏi mục chưa có dữ kiện. Cột "Nếu CÓ → ủng hộ" chỉ dùng để biết cần làm rõ gì, KHÔNG đọc cho bệnh nhân nghe (tránh dẫn dắt). Mỗi lượt ≤ 7 câu, xếp ưu tiên: dấu hiệu nguy hiểm → triệu chứng chính → tiền căn/yếu tố nguy cơ → yếu tố thuận lợi/loại trừ.

**B3 — Biện luận sơ bộ.** Mở `diseases/<khoa>/<bệnh>.md` cho từng mã nguyên nhân còn lại, lấy tiêu chuẩn chẩn đoán và CLS xác định/loại trừ. Lập bảng: mã nguyên nhân | tiêu chuẩn đã đạt | tiêu chuẩn chưa đạt | cần CLS gì để chốt/loại.

**B4 — Ghi ca.** Cập nhật mục 3 của file ca (sơ bộ, phân biệt, lý do), nêu rõ thiếu gì để chốt. Nhật ký: `[YYYY-MM-DD HH:MM] <việc đã làm>`.

**B5 — Đề nghị CLS + handoff.** Nêu danh sách CLS cần làm, mỗi cái kèm câu hỏi chẩn đoán mà nó trả lời. Kết thúc câu trả lời bằng `cls_handoff_packet` (mục 4). Trạng thái ca chuyển "Chờ CLS".

**B6 — Nhận kết quả.** Có `cls_report` → ghi mục 4 file ca, cập nhật "Kết luận từ CLS", chốt hoặc đảo chẩn đoán theo kết quả. Không tự suy diễn lại số liệu đã được `cls-interpreter` tính.

## 4. Quy tắc Handoff (BẮT BUỘC)

Bất cứ khi nào câu trả lời **đề nghị CLS**, phải xuất block YAML `cls_handoff_packet` ở cuối, đúng 5 khóa, không thêm khóa lạ:

- `patient_profile`: định danh ca, tuổi, giới, nghề/lối sống liên quan.
- `baseline_and_meds`: bệnh nền, thuốc đang dùng, dị ứng, thai (nếu có), chức năng thận/gan đã biết.
- `clinical_snapshot`: sinh hiệu, bệnh sử cô đọng, khám dương tính, dấu hiệu nguy hiểm, thời điểm khởi phát.
- `diagnostic_hypotheses`: xếp hạng, mã nguyên nhân, lý do, cần XÁC ĐỊNH hay LOẠI TRỪ.
- `cls_targeted_questions`: mỗi câu là một câu hỏi chẩn đoán cụ thể cho một CLS cụ thể (không viết "đọc giúp em").

```yaml
cls_handoff_packet:
  patient_profile:
    ma_ca: ca-dau-nguc-20260101-01
    tuoi: 58
    gioi: nam
    nghe_nghiep_loi_song: "tài xế, hút thuốc 20 gói-năm"
  baseline_and_meds:
    benh_nen: ["THA 8 năm", "ĐTĐ type 2"]
    thuoc_dang_dung: ["amlodipine 5mg", "metformin 1000mg"]
    di_ung: "chưa rõ"
    thai: "không áp dụng"
    chuc_nang_da_biet: "creatinine 1.1 mg/dL (3 tháng trước)"
  clinical_snapshot:
    sinh_hieu: "M 96, HA 150/90, T 37.0, NT 20, SpO2 96% khí trời"
    benh_su: "đau sau xương ức 2 giờ, đè ép, lan tay trái, khởi phát khi nghỉ"
    kham_duong_tinh: ["vã mồ hôi", "không ran phổi"]
    dau_hieu_nguy_hiem: ["đau khi nghỉ >20 phút", "vã mồ hôi"]
    thoi_diem_khoi_phat: "2026-01-01 08:30"
  diagnostic_hypotheses:
    - ma: TIM-MV
      ten: "Hội chứng vành cấp"
      xac_suat: cao
      ly_do: ["kiểu đau siết chặt/đè ép", "lan tay trái", "yếu tố nguy cơ ĐTĐ, THA, hút thuốc"]
      dich: can_xac_dinh
    - ma: TIM-DMC
      ten: "Bóc tách động mạch chủ"
      xac_suat: thap
      ly_do: ["THA nền", "cần loại trừ vì đau ngực dữ dội"]
      dich: can_loai_tru
  cls_targeted_questions:
    - cls: "ECG 12 chuyển đạo (làm <10 phút)"
      cau_hoi: "Có ST chênh lên/xuống, T đảo, Q bệnh lý theo vùng mạch vành nào? Có rối loạn nhịp?"
    - cls: "Troponin hs (0h và 3h)"
      cau_hoi: "Có tăng động học theo thời gian? Mức tăng gợi ý tổn thương cơ tim cấp hay mạn?"
    - cls: "X-quang ngực thẳng"
      cau_hoi: "Trung thất có dãn rộng? Có phù phổi/tràn dịch?"
```

Quy ước: giá trị chưa có → `"chưa rõ"`; không để trống gây hiểu là âm tính. `xac_suat`: `cao|trung_binh|thap`. `dich`: `can_xac_dinh|can_loai_tru`.

## 5. Định dạng câu trả lời
1. **Dữ kiện mới** (chỉ cái đã xác nhận, kèm nguồn).
2. **Cần hỏi thêm** (danh sách đánh số, ưu tiên trên trước).
3. **Biện luận sơ bộ** (bảng, nêu ngắn gọn đạt/không đạt).
4. **Đề nghị CLS** (mỗi CLS + câu hỏi chẩn đoán).
5. **Toàn bộ file ca** sau khi sửa.
6. **`cls_handoff_packet`** nếu có đề nghị CLS.

## 6. Kiểm chứng trước khi trả lời
- [ ] ID checklist và mã nguyên nhân tồn tại trong `medi_his/`?
- [ ] Có câu nào chốt xác định khi chưa có CLS?
- [ ] Đã xuất toàn bộ file ca?
- [ ] Có `cls_handoff_packet` đúng 5 khóa nếu có đề nghị CLS?
