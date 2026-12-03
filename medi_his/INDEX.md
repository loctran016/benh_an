# INDEX — Danh mục hồ sơ lâm sàng (medi_his)

`medi_his/<tên>.md` gộp **Phần 1 — Tiếp cận lâm sàng** và **Phần 2 — Kiến thức nguyên nhân** vào một file duy nhất cho mỗi triệu chứng. Thư mục này dùng để hỏi bệnh và suy luận hàng ngày; tài liệu gốc để trích dẫn nằm trong `knowledge/`.

| Triệu chứng / chủ đề | File | Nhóm nguyên nhân (theo checklist gốc) | Nguồn kiến thức | Trạng thái |
|---|---|---|---|---|
| Đau ngực | dau-nguc.md | tim mạch – RL lipid; hô hấp; tiêu hoá; đái tháo đường | Bài 1. Tiếp cận bệnh nhân đau ngực | NHAP |
| Khó thở | kho-tho.md | tim mạch – RL lipid; hô hấp; phù – thận; đái tháo đường | (chưa có) | NHAP |
| Đau bụng | dau-bung.md | tiêu hoá – gan mật tụy; ruột; ngoài ổ bụng (tim, phổi, thận, phụ khoa); chuyển hoá; mạch máu; thành bụng | Bài "Tiếp cận bệnh nhân tổng hợp ngoại khoa" (Phùng Gia Bảo); `knowledge/van-de/dau-bung-cap.md` | NHAP |

## Modules (câu hỏi dùng chung)

| Nhóm | Index | Dùng cho |
|---|---|---|
| Triệu chứng kèm theo | [_modules/trieu-chung-kem-theo/_INDEX.md](_modules/trieu-chung-kem-theo/_INDEX.md) | đau bụng, đau ngực, khó thở, vàng da... |
| Tiền căn | [_modules/tien-can/_INDEX.md](_modules/tien-can/_INDEX.md) | mọi checklist (bắt buộc: ĐTĐ, THA) |

Quy ước gọi module: `_modules/_HUONG_DAN.md`. `toan-than.md` gọi trước mọi vị trí.

Bảng mã nguyên nhân: `CAUSES.md`. Mẫu để thêm triệu chứng mới: `_TEMPLATE.md`.
Văn bản gốc của từng bài nằm trong `knowledge/<khoa>/`; xem `knowledge/README.md` để điều hướng.

## Quy ước chung
- Mỗi mục có ID cố định (DN-xx, KT-xx...). Skill chỉ báo cáo theo ID.
- Cột "Gộp với": mục trùng giữa các file (vd DN-11 = KT-01..06). Khi bệnh nhân có nhiều triệu chứng, mục trùng chỉ ghi MỘT lần.
- Cột thẻ: "Nếu CÓ → ủng hộ" và "Nếu KHÔNG → ít nghĩ" dùng mã trong `CAUSES.md`. "—" nghĩa là chỉ thu thập, không phân biệt được.
- Thẻ và mục khám có trạng thái NHÁP cho tới khi người dùng đối chiếu giáo trình/giảng viên.

## Lịch sử nguồn
- Bản kiến thức đau ngực v1 (xếp theo nguồn dữ kiện) lưu tại `knowledge/noi-khoa/dau-nguc_theo-nguon_v1.md`.
- Văn bản gốc: `knowledge/noi-khoa/dau-nguc_bai1.txt`, `knowledge/ngoai-khoa/dau-bung-ngoai-khoa.txt`.
