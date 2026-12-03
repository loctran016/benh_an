# _modules — Câu hỏi hỏi bệnh dùng chung

## Module là gì
Một **module** là một nhóm câu hỏi hỏi bệnh chỉ phụ thuộc vào *triệu chứng / hệ cơ quan*, KHÔNG phụ thuộc vào một bệnh cụ thể. Nhờ vậy cùng một bộ câu hỏi được gọi lại cho nhiều checklist (đau bụng, đau ngực, xơ gan…) thay vì copy-paste vào từng file.

## Cách gọi
Trong file checklist, ghi một dòng trỏ tới module, KHÔNG chép lại câu hỏi:

```
→ _modules/trieu-chung-kem-theo/<tên>.md
→ _modules/tien-can/<tên>.md
```

Ví dụ ở `medi_his/dau-bung.md`:
- B0: gọi `trieu-chung-kem-theo/toan-than.md` **trước** mọi vị trí đau.
- B2: bảng vị trí đau → module cần gọi.
- C1: gọi `tien-can/bat-buoc.md` cho mọi bệnh nhân.

## Quy tắc
1. Câu hỏi trong module phải **dùng chung được cho ≥ 2 checklist**. Câu hỏi chỉ đúng cho 1 bệnh → ghi ở mục F của file bệnh đó.
2. Không chép câu hỏi của module vào file checklist; không sửa câu hỏi ở file checklist.
3. `toan-than.md` được gọi **TRƯỚC mọi vị trí** (sàng lọc U + Sốt).
4. Mã ở cột "Nếu CÓ → ủng hộ" phải có trong `../CAUSES.md`; không có → `[NGOÀI DANH SÁCH]`.
5. Nguồn không nói triệu chứng đó phân biệt nguyên nhân nào → ghi `—` (chỉ thu thập, không phân biệt).
6. Nội dung chưa có nguồn → giữ `<!-- BỔ SUNG -->`, không tự bịa.

## Danh mục
- `trieu-chung-kem-theo/_INDEX.md` — 7 module triệu chứng.
- `tien-can/_INDEX.md` — 6 module tiền căn.

Mỗi file theo mẫu `_TEMPLATE.md` của nhóm: **Khi nào gọi / Câu hỏi / Liên kết**.
