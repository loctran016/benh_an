# Hướng dẫn cho AI Agent (DSH) — Bệnh án

Repo này độc lập (submodule `benh_an`), không phụ thuộc code bên ngoài.

Khi làm việc trong repo này, bạn BẮT BUỘC phải đọc và tuân thủ file:
`skills/benh-an-reasoning.md`

## Quy tắc tóm tắt
- KHÔNG dùng kiến thức ngoài repo; chỉ dùng `medi_his/`, `diseases/`, `knowledge/`.
- Luôn đọc/ghi file ca bệnh trong `cases/` để giữ trạng thái.
- Không bịa dữ kiện, chỉ liệt kê mục "Cần hỏi thêm".
- Với `cases/*.md`: xuất toàn bộ file sau khi sửa. Với `medi_his/`, `diseases/`, `knowledge/`: xuất diff để người dùng duyệt trước khi ghi.
- Không chốt chẩn đoán xác định khi chưa có CLS.
- Chạy bước kiểm chứng (Verification) trước khi trả kết quả.
