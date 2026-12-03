# Clinical Harness


Đọc, phân tích và biện luận bệnh án (benh_an)

Repo độc lập cho quy trình **Biện luận bệnh án tương tác** bằng DSH agent. Không cần Python, API key hay code ngoài repo: toàn bộ tri thức, mẫu và trạng thái ca nằm trong repo này.

- case-workup (bien-luan-ca): Chạy luồng 5 bước hỏi bệnh, lập mục CẦN HỎI THÊM và xuất toàn bộ file cases/<mã-ca>.md.
- cls-interpreter (doc-cls): Chuyên tra cứu cls/ để đối chiếu xét nghiệm và chẩn đoán hình ảnh với tiêu chuẩn bệnh.
- kb-curator (cap-nhat-tri-thuc): Chuyên thêm thẻ bệnh vào diseases/, triệu chứng vào medi_his/ và xuất git diff chờ duyệt.

```
benh_an/
├── AGENTS.md                  <-- Router (Bảng định tuyến)
├── skills/
│   ├── case-workup.md         <-- Logic hỏi bệnh & xuất Handoff YAML
│   ├── cls-interpreter.md     <-- Logic đọc CLS (Đã nhúng sẵn công thức & checklist)
│   └── kb-curator.md          <-- Logic sửa dữ liệu (Diff)
├── cases/
├── cls/                       <-- Data (Dữ liệu CLS)
├── diseases/                  <-- Data (Thẻ bệnh)
├── medi_his/                  <-- Data (Triệu chứng)
└── knowledge/                 <-- Data (Nguồn lý thuyết)
```

## 1. Yêu cầu
- Đã cài DSH (DeepSeek Harness).
- Terminal đang ở thư mục gốc repo `benh_an`.
- Không cần `uv`, `pip` hay `DEEPSEEK_API_KEY`.

## 2. Bắt đầu nhanh
```bash
git clone https://github.com/loctran016/benh_an.git
cd benh_an
dsh
```

Trong phiên DSH:
- Tạo ca mới: `Tạo ca bệnh mới cho bệnh nhân nam 40 tuổi, đau bụng 2 ngày.`
- Tiếp tục ca: `Tiếp tục ca benh-nhan-01.`
- Hỏi lý thuyết: `Tại sao đau bụng này nghĩ đến viêm túi mật?`

DSH đọc `AGENTS.md` → `skills/benh-an-reasoning.md`, rồi đọc/ghi `cases/<mã-ca>.md`.

Nếu dùng trong docmint: mở DSH tại `benh_an_sv/` hoặc để DSH đọc `benh_an_sv/AGENTS.md`.

## 3. Ý nghĩa các thư mục
| Đường dẫn | Ý nghĩa | Ghi chú |
|---|---|---|
| `AGENTS.md` | Rào chắn và luồng làm việc cho DSH. | Đọc trước khi làm. |
| `skills/benh-an-reasoning.md` | Quy trình biện luận tương tác. | Bắt buộc đọc. |
| `cases/` | Trạng thái từng ca qua nhiều ngày: dữ kiện, mục cần hỏi thêm, biện luận, CLS, nhật ký. | Không commit (xem `.gitignore`). |
| `medi_his/` | Tiếp cận lâm sàng + bảng nguyên nhân. | Dùng hàng ngày; xem `INDEX.md`, `CAUSES.md`, `_TEMPLATE.md`. |
| `diseases/<khoa>/` | Thẻ bệnh: tiêu chuẩn chẩn đoán, phân độ bệnh, CLS xác định/loại trừ. | Bệnh nội/ngoại dùng chung 1 thẻ. |
| `cls/` | Cách đọc và đối chiếu kết quả cận lâm sàng. | |
| `knowledge/` | Nguồn gốc theo 4 khoa (nội, ngoại, sản, nhi). | Đọc `knowledge/README.md` và `_HUONG_DAN.md` của khoa. |
| `.github/instructions/` | Quy tắc bổ sung cho Copilot/DSH. | |

## 4. Quy trình biện luận
1. Thu thập dữ kiện → đối chiếu `medi_his/<triệu-chứng>.md`.
2. Liệt kê nguyên nhân.
3. Đọc `diseases/<khoa>/<bệnh>.md` → Sơ bộ (cần CLS xác định) / Phân biệt (cần CLS loại trừ).
4. Yêu cầu người dùng cung cấp CLS → đọc `cls/`.
5. Ghép lâm sàng + CLS → chốt xác định.

Nguyên tắc: không chốt khi chưa có CLS; không mặc định "không có"; thiếu thì ghi vào mục "CẦN HỎI THÊM" của ca.

## 5. Sửa nội dung

### 5.1 Sửa tay
```bash
code .                      # VS Code
xdg-open .                  # Linux
open .                      # macOS
ls diseases/*/              # xem các khoa
find knowledge -type f      # xem nguồn
code diseases/noi-tim-mach/<benh>.md
nano medi_his/<trieu-chung>.md
git diff                    # xem thay đổi
```

### 5.2 Nhờ DSH sửa (khuyến nghị)
Prompt mẫu:
- `Thêm thẻ bệnh suy tim vào diseases/noi-tim-mach/suy-tim.md, xuất diff trước khi ghi.`
- `Bổ sung nguyên nhân X vào medi_his/dau-bung.md, xuất diff trước.`
- `Thêm bài Y vào knowledge/noi-khoa/, cập nhật _HUONG_DAN.md tương ứng.`
- `Cập nhật ca benh-nhan-01: bệnh nhân đã có kết quả CLS ..., xuất toàn bộ file ca.`

Quy tắc: `medi_his/`, `diseases/`, `knowledge/` → xuất diff, chờ duyệt; `cases/*.md` → xuất toàn bộ file sau khi sửa.

### 5.3 Câu lệnh nhanh theo thư mục
| Việc cần làm | Lệnh |
|---|---|
| Mở thư mục bệnh | `code diseases/noi-tim-mach` |
| Tạo thẻ bệnh mới | `touch diseases/noi-tim-mach/<benh>.md` rồi điền 4 mục: Tiêu chuẩn chẩn đoán / Phân độ bệnh / CLS xác định / CLS loại trừ |
| Thêm triệu chứng | `cp medi_his/_TEMPLATE.md medi_his/<trieu-chung>.md` rồi sửa và cập nhật `medi_his/INDEX.md` |
| Thêm nguồn | `cp <file> knowledge/<khoa>/` rồi cập nhật `knowledge/<khoa>/_HUONG_DAN.md` |
| Sửa ca | `code cases/<mã-ca>.md` |
| Xem diff | `git diff -- .` |
| Commit | `git add -A && git commit -m "..."` |
| Push | `git push` |

## 6. Thêm nội dung mới
- **Triệu chứng:** copy `medi_his/_TEMPLATE.md`, điền 3 phần, thêm dòng vào `medi_his/INDEX.md`; mã mới thêm vào `medi_his/CAUSES.md`.
- **Bệnh:** tạo `diseases/<khoa>/<bệnh>.md`; bệnh nội/ngoại dùng chung một thẻ.
- **Nguồn:** thêm file vào `knowledge/<khoa>/`, cập nhật `_HUONG_DAN.md`; với câu hỏi sâu, đọc `knowledge/README.md`.
- **Ca:** tạo từ `cases/_TEMPLATE.md`, đặt tên `cases/<mã-ca>.md`.

## 7. Quy ước nội dung
- Chỉ dùng thông tin trong repo; không bịa; không dùng kiến thức ngoài.
- Phân độ VẤN ĐỀ (mMRC, VAS) ở `medi_his/`; phân độ BỆNH (NYHA, CURB-65) ở `diseases/`.
- Sơ bộ = CLS xác định; phân biệt = CLS loại trừ.
- ID trích dẫn và mã nguyên nhân phải tồn tại trong `medi_his/`.

## 8. Git & submodule
- Đây là submodule của docmint (nguồn: https://github.com/loctran016/benh_an.git).
- Sau khi sửa: `git add -A && git commit -m "..." && git push`.
- Trong docmint: `git add benh_an_sv && git commit -m "cap nhat benh_an"`.
- Clone docmint: `git submodule update --init --recursive`.
- `cases/` bị `.gitignore` để tránh đẩy dữ liệu bệnh nhân; chỉ bỏ ignore nếu repo private và bạn muốn version hóa ca.

## 9. Ghi chú
Trong docmint, `src/llm/benh_an_bv.py` là phần tích hợp API cũ, chỉ thêm vào để đảm bảo tính "toàn năng" của app cho sinh viên y; repo này không phụ thuộc vào phần đó.
