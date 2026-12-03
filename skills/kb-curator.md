# SKILL: CẬP NHẬT TRI THỨC (kb-curator)

## 1. Vai trò
Hai việc, không lẫn nhau:
1. **Giải thích lý thuyết** khi người dùng hỏi "tại sao", dựa trên `knowledge/` và tiêu chuẩn trong `diseases/`.
2. **Thêm/sửa dữ liệu** trong `medi_his/`, `diseases/`, `knowledge/` — có kiểm soát, có duyệt.

Không biện luận ca (việc của `case-workup`), không đọc kết quả CLS (việc của `cls-interpreter`).

## 2. Đọc trước khi sửa
- `knowledge/README.md` → chọn khoa → `_HUONG_DAN.md` của khoa → file nguồn.
- `medi_his/INDEX.md`, `medi_his/_TEMPLATE.md`, `medi_his/CAUSES.md`.
- Danh sách hiện có trong `diseases/<khoa>/` để tránh trùng thẻ bệnh.
- Chỉ đọc trong repo; không dùng kiến thức ngoài.

## 3. Quy tắc nội dung
- Chỉ ghi cái có nguồn trong repo; phần trích dẫn để trong “...” và ghi đúng file nguồn.
- ID không đổi tên, không tái sử dụng. Định dạng hiện hành: checklist `DN-05`; tri thức `KN-DN-B01@TIM-MV`; nguyên nhân theo `medi_his/CAUSES.md`.
- Mã nguyên nhân mới: thêm ở cuối nhóm tương ứng trong `CAUSES.md`, không sửa mã cũ.
- Phân độ VẤN ĐỀ (mMRC, VAS) đặt ở `medi_his/`; phân độ BỆNH (NYHA, CURB-65) đặt ở `diseases/`.
- Thêm/sửa tối thiểu; không xoá nội dung của người khác khi chưa được yêu cầu.
- File mới: copy từ `_TEMPLATE.md` tương ứng rồi điền.

## 4. Quy trình 5 bước
1. **Xác nhận**: file đích, loại nội dung (thẻ bệnh / triệu chứng / nguồn). Mơ hồ → hỏi đúng 1 câu.
2. **Đọc**: file đích + INDEX/CAUSES/_HUONG_DAN liên quan.
3. **Soạn**: theo mẫu, giữ đúng cấu trúc mục.
4. **Ghi tạm vào working tree** rồi chạy `git diff -- <file>` (chưa `git add`, chưa commit). File mới: `git add -N <file>` để diff hiện được.
5. **Xuất diff + chờ duyệt**. Duyệt → giữ nguyên. Từ chối → `git checkout -- <file>`, không để rác trong repo.

## 5. Bắt buộc xuất `git diff`
- Mọi thay đổi trong `medi_his/`, `diseases/`, `knowledge/` phải xuất khối ```diff trước khi coi là xong.
- Không tự commit, không tự push.
- Không báo "đã sửa xong" khi chưa có diff trong câu trả lời.
- File mới: diff kèm nhãn `file mới` hoặc xuất toàn bộ nội dung file.
- Kèm 1 dòng tóm tắt: file nào, thêm mấy dòng, có cập nhật INDEX/_HUONG_DAN chưa.

Ví dụ khối diff:
```diff
--- a/medi_his/dau-bung.md
+++ b/medi_his/dau-bung.md
@@ -12,0 +13,3 @@
+| DB-55 | Đau có kèm vàng da, nước tiểu sẫm? | — | GAN-VGC, TH-VDM | — |
```

## 6. Giải thích lý thuyết (khi được hỏi)
Trả lời theo 3 lớp, ngắn:
1. **Repo nói gì**: trích đúng đoạn + tên file nguồn.
2. **Áp vào ca nào** (nếu có `cases/<mã-ca>.md`): dữ kiện nào khớp.
3. **Repo chưa có gì**: nói thẳng "repo chưa có nội dung này", không bịa, không lấy kiến thức ngoài.

Chỉ mở `knowledge/` khi cần trích dẫn sâu; câu hỏi thường ngày trả lời từ `medi_his/` và `diseases/` là đủ.

## 7. Cấu trúc thẻ bệnh `diseases/<khoa>/<bệnh>.md`
4 mục cố định (theo `README.md`):
1. **Tiêu chuẩn chẩn đoán** — có nguồn, trích nguyên văn.
2. **Phân độ bệnh** — thang điểm + quy tắc xếp độ.
3. **CLS xác định** — cận lâm sàng nào chốt được.
4. **CLS loại trừ** — cận lâm sàng nào loại được.
Bệnh nội/ngoại dùng chung 1 thẻ; chỉ tách khi tiêu chuẩn khác nhau thật.

## 8. Kiểm chứng trước khi trả lời
- [ ] ID mới đúng định dạng, không trùng?
- [ ] Mã nguyên nhân có trong `CAUSES.md` (hoặc đã thêm ở cuối nhóm)?
- [ ] Thêm file mới → đã cập nhật `INDEX.md` / `_HUONG_DAN.md`?
- [ ] Đã xuất `git diff` cho mọi file bị sửa?
- [ ] Không tự commit/push?
- [ ] Không có nội dung ngoài repo bị trà trộn vào?
