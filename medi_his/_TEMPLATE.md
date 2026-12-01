---
trieu_chung: <tên triệu chứng>
tien_to_id: <2 chữ cái, vd DN>
nhom_nguyen_nhan: <nhóm nguyên nhân theo checklist gốc>
trang_thai_the: NHAP   # đổi thành DA_RA_SOAT khi đã đối chiếu giáo trình
nguon: <giáo trình / giảng viên / ghi chú của bạn>
nguon_kien_thuc: <tên bài, tác giả, sách/năm>
trang_thai: NHAP   # chỉ người dùng được đổi thành DA_RA_SOAT sau khi duyệt
---

# <Tên triệu chứng>

## PHẦN 1: TIẾP CẬN LÂM SÀNG

### 1.1 Triệu chứng chính
| ID | Nội dung cần hỏi | Gộp với | Nếu CÓ → ủng hộ | Nếu KHÔNG → ít nghĩ |
|---|---|---|---|---|
| XX-01 | ... | — | — | — |

### 1.2 Toàn thân
| ID | Nội dung cần hỏi / khám | Gộp với | Nếu CÓ → ủng hộ | Nếu KHÔNG → ít nghĩ |
|---|---|---|---|---|
| XX-10 | ... | — | — | — |

### 1.3 Cơ quan
| ID | Nội dung cần hỏi / khám | Gộp với | Nếu CÓ → ủng hộ | Nếu KHÔNG → ít nghĩ |
|---|---|---|---|---|
| XX-20 | ... | — | — | — |

### 1.4 Đặc thù
| ID | Nội dung cần hỏi / khám | Gộp với | Nếu CÓ → ủng hộ | Nếu KHÔNG → ít nghĩ |
|---|---|---|---|---|
| XX-30 | ... | — | — | — |

## PHẦN 2: KIẾN THỨC NGUYÊN NHÂN

### Quy ước
- Mỗi nguyên nhân có một khối "## MÃ — tên" (MÃ nằm trong `medi_his/CAUSES.md`). Trong khối, mỗi dòng là một dấu hiệu.
- Nguồn dữ kiện: BS bệnh sử, TC tiền căn, K khám/nghiệm pháp, CLS cận lâm sàng.
- Loại (xác định theo CÂU CHỮ của sách, không theo kiến thức của người soạn):
  - **G** gợi ý: sách dùng "gợi ý", "nghĩ đến", "thường gặp", yếu tố nguy cơ.
  - **C** chẩn đoán: sách nêu là tiêu chuẩn, biểu hiện điển hình/đặc trưng, hoặc "chẩn đoán khi...".
  - **L** loại trừ: sách dùng chữ "loại trừ" hoặc nói có/không có dấu hiệu này thì không phải bệnh đó.
  - **IN** ít nghĩ: sách nói "hiếm", "ít khi", "ít gặp".
  - **LY** lưu ý: "có thể gặp", không đặc hiệu, "không loại trừ hoàn toàn".
  - **CPL** chưa phân loại: câu chữ không rõ, để người dùng quyết định.
- ID dòng: KN-<tiền tố>-<B/K/C/P><số>@<MÃ>. Một câu sách ủng hộ nhiều nguyên nhân thì lặp ở mỗi khối với cùng trích dẫn.
- "Trích nguyên văn": chép Y NGUYÊN từ sách, đặt trong “ ”. Nhiều trích dẫn thì đặt liền nhau, mỗi cái trong “ ”.
- Chỉ ghi điều sách nói. Sách không nói thì KHÔNG điền. Mã suy ra (sách nói chung chung) phải ghi "[mã suy ra]" ở cột Nội dung.

### Bảng nguyên nhân
| ID | Nguyên nhân (theo sách) | Mã nguyên nhân | Nguồn | Trích nguyên văn |
|---|---|---|---|---|
| KN-XX-N01 | ... | MÃ | mục ... | “...” |

### Chi tiết theo từng nguyên nhân
| ID | Nguồn dữ kiện | Loại | Nội dung | Mục checklist | Nguồn sách | Trích nguyên văn |
|---|---|---|---|---|---|---|
| KN-XX-B01@MÃ | BS | G | ... | XX-01 | 2.1 | “...” |

### Sơ đồ tiếp cận (nếu sách có)
| ID | Nhóm | Mã nguyên nhân | Nguồn | Trích nguyên văn |
|---|---|---|---|---|
| KN-XX-S01 | ... | +MÃ | 7 | “...” |

### Bộ tiêu chuẩn / thang điểm của BỆNH (nếu có)
Chỉ đặt ở đây các bộ tiêu chuẩn có quy tắc điểm của bệnh (vd Wells, CURB-65). Phân độ VẤN ĐỀ như mMRC/VAS nằm ở Phần 3. Thẻ bệnh và phân độ bệnh (NYHA, CURB-65) nằm trong `diseases/`.

| ID | Bộ tiêu chuẩn | Tiêu chí | Nguồn dữ kiện | Điểm | Quy tắc kết luận | Nguồn sách | Trích nguyên văn |
|---|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... | “...” |

## PHẦN 3: PHÂN ĐỘ VẤN ĐỀ

Phân độ VẤN ĐỀ (mMRC, VAS, mức độ đau/khó thở của triệu chứng) đặt ở đây.
Phân độ BỆNH (NYHA, CURB-65, Child-Pugh...) đặt trong `diseases/<khoa>/`.
Không viết code Python tính phân độ; AI tự suy luận từ tiêu chí.

| Thang điểm | Tiêu chí | Cách tính / quy tắc kết luận | Nguồn |
|---|---|---|---|
| mMRC | 0: khó thở khi gắng sức mạnh; 1: khi đi nhanh/leo dốc; 2: đi chậm hơn người cùng tuổi hoặc phải dừng thở; 3: dừng thở sau vài phút đi bộ; 4: khó thở khi thay quần áo / ở nhà | Chọn mức cao nhất bệnh nhân đạt | <nguồn> |
| VAS | 0–10 | Bệnh nhân tự đánh dấu | <nguồn> |
