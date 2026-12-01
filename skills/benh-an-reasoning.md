# SKILL: BIỆN LUẬN BỆNH ÁN TƯƠNG TÁC

## 1. Quy tắc cốt lõi
- **KHÔNG dùng kiến thức ngoài repo.** Chỉ dùng thông tin trong `medi_his/`, `diseases/`, `knowledge/`.
- **KHÔNG bịa dữ kiện.** Nếu thiếu thông tin, đưa vào mục "CẦN HỎI THÊM" trong file ca bệnh. Tuyệt đối không mặc định là "không có".
- **Sửa file có kiểm soát:** Với `medi_his/`, `diseases/`, `knowledge/`, xuất diff để người dùng duyệt trước khi ghi. Với `cases/*.md`, sau khi cập nhật thì xuất toàn bộ file.

## 2. Quy trình làm việc (Bắt buộc)
- **Bước 1 - Khởi động:** Luôn bắt đầu bằng việc đọc file `cases/<mã-ca>.md` (nếu có) để khôi phục ngữ cảnh. Nếu chưa có, tạo mới từ `_TEMPLATE.md`.
- **Bước 2 - Thu thập:** Dựa vào `medi_his/<triệu-chứng>.md` để hỏi bệnh. Cập nhật dữ kiện vào file ca bệnh.
- **Bước 3 - Biện luận:** Đọc `diseases/` để lấy tiêu chuẩn. Đưa ra Sơ bộ/Phân biệt. KHÔNG chốt xác định khi chưa có CLS.
- **Bước 4 - CLS:** Đọc `cls/` để phân tích kết quả. Chốt chẩn đoán xác định (hoặc đảo ngược nếu CLS bác bỏ).
- **Bước 5 - Giải thích:** Khi người dùng hỏi lý thuyết, đọc `knowledge/README.md` để điều hướng vào đúng chuyên khoa.

## 3. Bước Kiểm chứng (Verification)
Trước khi đưa ra kết luận cuối cùng cho người dùng, BẮT BUỘC phải tự kiểm tra:
- Các ID trích dẫn có tồn tại trong `medi_his/` không?
- Mã nguyên nhân có trong `medi_his/CAUSES.md` không?
- Nội dung giải thích có đúng với nguồn trong `knowledge/` không?
- Nếu phát hiện sai, phải báo cáo và sửa lại trước khi trả kết quả.
