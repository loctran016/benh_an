# Hướng dẫn cho AI Agent (DSH) — Bệnh án

Repo này độc lập (submodule `benh_an`), không phụ thuộc code bên ngoài.
Cấu trúc `skills/` là **phẳng**: mọi file skill nằm trực tiếp trong `skills/`, không thư mục con, không `references/`.

## 0. Quy tắc chung (áp dụng cho MỌI skill)

- KHÔNG dùng kiến thức ngoài repo; chỉ dùng `medi_his/`, `diseases/`, `knowledge/`, `cls/`.
- KHÔNG bịa dữ kiện. Thiếu thông tin → ghi vào mục "CẦN HỎI THÊM" của ca, tuyệt đối không mặc định "không có".
- Trạng thái ca chỉ nằm trong `cases/<mã-ca>.md`: đọc trước khi làm, ghi lại sau khi xong (không chỉ trả lời trong chat).
- Không chốt chẩn đoán xác định khi chưa có CLS; tối đa "sơ bộ" / "phân biệt".
- Mã nguyên nhân chỉ dùng mã có trong `medi_his/CAUSES.md`; ngoài bảng phải ghi `[NGOÀI DANH SÁCH]`.
- `cases/*.md` → xuất toàn bộ file sau khi sửa. `medi_his/`, `diseases/`, `knowledge/` → xuất `git diff`, chờ duyệt rồi mới ghi.

## 1. Bảng định tuyến (Routing)

| Người dùng nói | Skill phải gọi |
|---|---|
| Tạo ca, hỏi bệnh, biện luận, tiếp tục ca, "cần hỏi thêm gì", "nghĩ đến bệnh gì" | `skills/case-workup.md` |
| Đọc CLS, xét nghiệm, ECG, X-quang, CT, siêu âm, "kết quả này nghĩa là gì" | `skills/cls-interpreter.md` |
| Thêm/sửa kiến thức, thẻ bệnh, triệu chứng, nguồn trong `knowledge/` | `skills/kb-curator.md` |

Quy tắc định tuyến khi mơ hồ:
- Có kết quả CLS mới trong tay → `cls-interpreter` trước, rồi quay lại `case-workup` để cập nhật ca.
- Đang hỏi bệnh mà tiện đề cập kết quả CLS → vẫn `case-workup`, nhưng phải xuất `cls_handoff_packet` rồi để lượt sau chuyển `cls-interpreter`.
- Không rõ thuộc nhánh nào → mặc định `case-workup`.

## 2. Bàn giao giữa các skill

- `case-workup` → `cls-interpreter`: qua block YAML `cls_handoff_packet` (xem `skills/case-workup.md`).
- `cls-interpreter` → `case-workup`: qua block YAML `cls_report` + cập nhật mục 4 của file ca.
- `kb-curator`: không nhận handoff; chạy độc lập và luôn trả `git diff`.

## 3. Bước kiểm chứng (Verification) — BẮT BUỘC trước khi trả kết quả

- [ ] ID trích dẫn (vd `KN-DN-B01@TIM-MV`, `DN-05`) có tồn tại trong `medi_his/` không?
- [ ] Mã nguyên nhân có trong `medi_his/CAUSES.md` không?
- [ ] Nội dung giải thích có khớp nguồn trong `knowledge/` không (ghi rõ tên file)?
- [ ] File ca đã được cập nhật chưa?
- [ ] Có câu nào chốt chẩn đoán xác định khi chưa có CLS không? Nếu có → hạ xuống "sơ bộ".
- [ ] Nếu có đề nghị CLS mà thiếu `cls_handoff_packet` → bổ sung trước khi trả lời.
- Phát hiện sai → báo rõ và sửa trước khi trả kết quả.
