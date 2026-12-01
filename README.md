# Bộ hồ sơ bệnh án (benh_an)

Repo độc lập phục vụ quy trình **Biện luận bệnh án tương tác** bằng DSH agent. Khi clone repo này, mở DSH tại thư mục gốc; agent đọc `AGENTS.md` → `skills/benh-an-reasoning.md` và làm việc trên `cases/`.

## Bắt đầu
1. Clone repo (hoặc dùng làm submodule trong `docmint`).
2. Chạy DSH tại thư mục gốc repo.
3. Chat: "Tạo ca bệnh mới cho ..." — agent tạo `cases/<mã-ca>.md` từ `cases/_TEMPLATE.md`.
4. Phiên sau: "Tiếp tục ca <mã-ca>" — agent đọc lại file ca để khôi phục ngữ cảnh.

## Cấu trúc
| Đường dẫn | Vai trò |
|---|---|
| `AGENTS.md` | Rào chắn và luồng làm việc cho DSH. |
| `skills/benh-an-reasoning.md` | Skill biện luận tương tác (bắt buộc đọc). |
| `cases/` | Hồ sơ trạng thái từng ca qua nhiều ngày. |
| `medi_his/` | Tiếp cận lâm sàng + bảng nguyên nhân; dùng hàng ngày. |
| `diseases/<khoa>/` | Thẻ bệnh: tiêu chuẩn chẩn đoán, phân độ bệnh, CLS xác định/loại trừ. |
| `cls/` | Hướng dẫn đọc kết quả cận lâm sàng. |
| `knowledge/` | Tài liệu gốc theo 4 khoa; đọc `knowledge/README.md` để điều hướng. |

## Quy ước
- Không dùng kiến thức ngoài repo; nếu nguồn không có, ghi rõ "Chưa có trong nguồn tài liệu".
- Không mặc định một dữ kiện là "không có"; đưa vào mục "CẦN HỎI THÊM" của ca.
- Chẩn đoán sơ bộ = cần CLS xác định; phân biệt = cần CLS loại trừ; chỉ chốt xác định sau khi có CLS.
- Với `cases/*.md`: xuất toàn bộ file sau khi sửa. Với `medi_his/`, `diseases/`, `knowledge/`: xuất diff để duyệt trước khi ghi.

## Ghi chú về docmint
Phần tích hợp API trong docmint (`src/llm/benh_an_bv.py`, trước là `benh_an_sv.py`) và các skill `benh-an-trich-*`, `benh-an-kham-lam-sang`, `benh-an-ma-tran-nguyen-nhan` là phần cũ, chỉ thêm vào để đảm bảo tính "toàn năng" của app docmint cho sinh viên y; repo này không phụ thuộc vào code hay skill đó.

Các script kiểm tra (`tools/make_knowledge.py`, `tools/kiem_tra_kien_thuc.py`) và test knowledge đã được bỏ. Việc kiểm tra nội dung do người dùng tự làm tay hoặc nhờ AI rà soát và báo cáo.
