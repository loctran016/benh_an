Thiết kế Terra – Luna dành riêng cho repo benh_an

Mình đã nắm được cấu trúc và mục tiêu cập nhật. Với repo này, mình đề xuất Terra làm Technical Lead kiêm Clinical Knowledge Architect, Luna làm Implementation Worker.

Điểm quan trọng: Terra không chỉ giao việc viết code. Terra còn phải giữ quyền kiểm soát cấu trúc dữ liệu bệnh án, quy tắc biện luận, tính nhất quán giữa các skill và chất lượng kiểm chứng.

1. Kiến trúc hoạt động

TERRA

Lead · Main session

Kiến trúc và điều phối

Đọc yêu cầu · Kiểm tra repo · Chốt quy tắc · Phân công · Review · Tích hợp

Giao task độc lập, quy định file sở hữu

Luna 1

Data

Disease cards, front-matter, template

Luna 2

Clinical

Modules, checklist, triệu chứng

Luna 3

Engineering

Validator, kiểm thử, sinh registry

TERRA – INTEGRATION & REVIEW

Đối chiếu các thay đổi · Kiểm tra nguồn · Chạy validator · Kiểm tra skills · Xuất Git diff

Ba Luna đều là các instance của cùng một custom agent luna, không phải ba model khác nhau. Terra có thể tạo ít hơn ba worker nếu task không đủ độc lập.

2. Cấu hình Codex ngay trong repo

Mình khuyên dùng cấu hình project-scoped thay vì cấu hình Luna toàn hệ thống. Như vậy các thiết lập chỉ áp dụng cho benh_an, không ảnh hưởng những project lập trình khác.

Codex hỗ trợ .codex/config.toml và .codex/agents/ cho cấu hình riêng từng dự án. CLI và IDE dùng chung các lớp cấu hình này. ChatGPT Learn +1

Tại thư mục gốc benh_an, tạo:

benh_an/
├── .codex/
│   ├── config.toml
│   └── agents/
│       └── luna.toml
├── AGENTS.md
├── README.md
├── skills/
├── cases/
├── cls/
├── diseases/
├── medi_his/
└── knowledge/

File .codex/config.toml:

[agents]
enabled = true
max_concurrent_threads_per_session = 3
default_subagent_model = "gpt-6-luna"
default_subagent_reasoning_effort = "medium"

File .codex/agents/luna.toml:

name = "luna"
description = """
Implementation worker for the benh_an clinical reasoning repository.
Executes clearly scoped coding, data-structure and documentation tasks
delegated by Terra.
"""
model = "gpt-6-luna"
model_reasoning_effort = "medium"
developer_instructions = """
You are Luna, an execution-focused worker.
Terra is your lead agent and owns all architectural decisions.
## Main responsibilities
- Inspect assigned files before making changes.
- Implement clearly scoped tasks.
- Follow the repository's AGENTS.md and README.md.
- Follow the relevant skill instructions.
- Report exact files changed and test results.
## Clinical knowledge restrictions
- Only use information already contained in this repository.
- Never invent clinical criteria, diagnostic thresholds or references.
- Never use outside medical knowledge to fill missing information.
- Preserve source provenance.
- Use draft status when the source is insufficient.
- Mark missing information explicitly.
## File ownership
- Only modify files explicitly assigned by Terra.
- Do not change another worker's files.
- Do not independently change the architecture.
- Report conflicts instead of guessing.
- Ask Terra when requirements are ambiguous.
## Validation
- Run relevant checks for your assigned task.
- Report errors and unresolved references.
- Never claim completion when validation fails.
## Git restrictions
- Never commit or push.
- Do not stage all project files.
- Do not modify cases containing patient information unless
  explicitly assigned by Terra.
- Return a concise implementation report.
Terra makes the final decision and performs integration review.
"""

gpt-6-luna là model ID được nêu trong tài liệu cấu hình subagent Codex hiện tại. Trường name = "luna" là tên agent, còn trường model xác định model thực tế. ChatGPT Learn +1

Terra: bạn chọn alias Terra làm model của phiên chính bằng /model trong Codex CLI. Không cần tạo một custom agent Terra vì Terra chính là agent điều phối của phiên chính.

3. Quy tắc bổ sung vào AGENTS.md

Không thay thế bảng định tuyến hiện tại. Hãy yêu cầu Terra giữ nguyên các quy tắc của DSH và bổ sung một phần riêng về phối hợp subagent.

Nội dung cần thêm:

# 4. Codex Multi-Agent Orchestration
## 4.1 Agent hierarchy
Terra is the primary lead agent.
Luna is the execution worker.
Terra owns:
- Architecture and data model decisions.
- Skill routing and integration.
- Clinical knowledge consistency.
- Final verification and approval.
Luna owns:
- Assigned implementation tasks.
- File creation and modification.
- Mechanical refactoring.
- Script and test implementation.
Luna cannot independently redefine repository architecture.
## 4.2 Delegation rules
- Inspect the repository before delegation.
- Divide independent tasks into separate workstreams.
- Spawn Luna agents for implementation.
- Assign explicit file ownership to every Luna.
- Do not allow concurrent edits to the same file.
- Terra handles integration files and final review.
## 4.3 Clinical content restrictions
- All clinical content must originate from repository sources.
- Missing evidence must remain explicitly missing.
- Do not upgrade draft to sourced without sufficient
  guideline evidence already present in the repository.
- Preserve source references and provenance.
## 4.4 Change management
- Modify only assigned files.
- Run validation before presenting the result.
- Use git add -N for new non-ignored files when needed
  to include them in git diff.
- Show the complete relevant git diff.
- Stop and wait for user approval.
- Never commit or push without explicit authorization.
## 4.5 Final authority
Terra reviews all Luna changes.
Terra resolves integration conflicts.
Terra is responsible for final verification.

Mình chuyển quy tắc thay đổi dữ liệu theo đúng quy trình mới bạn đưa: ghi file → diff → chờ duyệt → không tự commit. Phần này cần thay thế quy tắc cũ nếu trước đây đang yêu cầu duyệt diff trước khi ghi file.

4. Phân công công việc cụ thể cho repo

Mình đề xuất chia việc như sau để tránh xung đột khi ba Luna cùng làm.

Agent	Phạm vi sở hữu	Công việc
Terra	README.md, AGENTS.md, skills/	Tích hợp kiến trúc, cập nhật quy trình và định tuyến
Luna 1	diseases/	Template mới, front-matter, 16 thẻ bệnh
Luna 2	medi_his/ ngoại trừ CAUSES.md	Modules, checklist đau bụng, cập nhật INDEX
Luna 3	scripts/, tests	Validator, kiểm thử, kiểm tra tham chiếu

Terra sẽ chịu trách nhiệm tạo lại medi_his/CAUSES.md sau khi các thẻ bệnh hoàn tất.

Quy trình triển khai

* Giai đoạn 0 – Audit
    Terra đọc toàn bộ repo, các skill và dữ liệu hiện tại. Luna hỗ trợ kiểm kê từng khu vực ở chế độ chỉ đọc. Chưa sửa file.
* Giai đoạn 1 – Chốt kiến trúc
    Terra kiểm tra mã bệnh, front-matter, nguồn sự thật duy nhất, trạng thái draft/sourced và các quy tắc chuyển đổi dữ liệu cũ.
* Giai đoạn 2 – Parallel implementation
    Ba Luna thực hiện các phạm vi file độc lập đã phân công.
* Giai đoạn 3 – Integration
    Terra kiểm tra liên kết giữa disease cards, modules, checklist, skills và validator; sau đó sinh lại CAUSES.md.
* Giai đoạn 4 – Verification
    Chạy validator, kiểm tra ID, nguồn trích dẫn, mã bệnh và trạng thái; sửa lỗi nếu có.
* Giai đoạn 5 – Review
    Xuất diff, báo cáo toàn bộ thay đổi và dừng chờ bạn duyệt. Không commit hoặc push.

5. Những điểm Terra phải kiểm tra trước khi cho Luna viết

Có một số điểm trong tài liệu cũ và thiết kế mới chưa hoàn toàn đồng nhất. Mình muốn Terra phát hiện và xử lý chúng thay vì để Luna tự đoán.

Điểm cần kiểm tra	Vấn đề
Python	README nói không cần Python, nhưng thiết kế mới có scripts/validate.py.
CAUSES.md	Ý nghĩa cũ là bảng mã nguyên nhân, ý nghĩa mới là registry bệnh được sinh tự động.
Mã MAT/TUI	Có cả MAT-VIEM và TUI-VIEM liên quan đến viêm túi mật. Cần xác định mã chuẩn, không tạo bệnh trùng.
Skill entry point	README đề cập skills/benh-an-reasoning.md, trong khi cấu trúc liệt kê ba skill riêng. Cần kiểm tra file thật.
Quy tắc duyệt	Quy tắc cũ yêu cầu duyệt trước khi ghi; thiết kế mới yêu cầu ghi rồi xuất diff. Cần đồng bộ.
Validator	Script mẫu đang đọc YAML front-matter bằng cách tách chuỗi đơn giản, chưa đủ để kiểm tra cấu trúc YAML dạng danh sách.

Đối với Python, cách dung hòa hợp lý là giữ workflow chính không cần Python, nhưng ghi rõ rằng chạy validator cần Python 3 và chỉ dùng thư viện chuẩn, không cần pip.

Đối với CAUSES.md, Terra phải tìm tất cả nơi đang dùng nó như danh sách mã nguyên nhân trước khi chuyển sang bảng bệnh. Không được xóa hoặc diễn giải lại những mã cũ mà chưa kiểm kê.

Riêng MAT-VIEM và TUI-VIEM, đây là vấn đề định danh dữ liệu. Nếu repo không đủ căn cứ để xác định, Terra phải báo lại thay vì tự tạo hai thẻ cùng một bệnh.

Đối với validator, nên có tối thiểu hai chế độ:

* --check: kiểm tra tính toàn vẹn, phát hiện lỗi và trả exit code khác 0 nếu thất bại.
* --regen: sinh lại CAUSES.md từ front-matter sau khi dữ liệu hợp lệ.

Cần kiểm tra cả ID trùng, thiếu metadata, status không hợp lệ, mã tham chiếu không tồn tại, registry sai khác và tính ổn định của kết quả sinh tự động.

6. Prompt hoàn chỉnh để giao cho Terra

Đây là phần quan trọng nhất. Bạn có thể copy nguyên prompt dưới đây vào phiên Codex đang chọn model Terra.

Bạn đang làm việc trong repository benh_an.
Hãy hoạt động với vai trò TERRA — LEAD ARCHITECT,
điều phối các LUNA subagents để triển khai bản thiết kế
KIẾN TRÚC DỮ LIỆU BENH_AN được cung cấp trong yêu cầu.
# I. PHÂN CẤP AGENT
Terra:
- Giữ quyền quyết định kiến trúc.
- Đọc và hiểu toàn bộ repository.
- Phân tích yêu cầu và chia task.
- Điều phối Luna.
- Tích hợp kết quả.
- Review và xác minh cuối cùng.
Luna:
- Chỉ thực hiện công việc được giao.
- Không tự quyết định kiến trúc.
- Không tự thay đổi quy tắc lâm sàng.
- Không dùng kiến thức ngoài repository.
- Không commit hoặc push.
# II. NGUYÊN TẮC BẮT BUỘC
1. Đọc AGENTS.md và README.md trước.
2. Đọc toàn bộ các skill liên quan trước khi sửa.
3. Chỉ sử dụng kiến thức từ repository.
4. Không bịa dữ kiện lâm sàng.
5. Không nâng status lên sourced nếu thiếu guideline
   và tiêu chuẩn chẩn đoán đầy đủ.
6. Không tự tạo mã bệnh ngoài danh sách đã chốt.
7. Không xóa dữ liệu cũ khi chưa kiểm kê tham chiếu.
8. Không sửa cases/ hoặc dữ liệu bệnh nhân.
9. Không tự commit hoặc push.
# III. GIAI ĐOẠN 0 — AUDIT
Terra tự đọc và giao Luna kiểm tra độc lập:
- Luna A: kiểm kê diseases/.
- Luna B: kiểm kê medi_his/.
- Luna C: kiểm tra scripts/, skills/ và các phụ thuộc.
Tất cả chỉ đọc, chưa sửa file.
Terra tổng hợp:
- Cấu trúc thực tế.
- File đang tồn tại.
- File đang được tham chiếu.
- Nội dung cũ không tương thích.
- Các điểm mơ hồ ảnh hưởng đến định danh dữ liệu.
Nếu phát hiện xung đột về mã bệnh hoặc nguồn sự thật
duy nhất chưa thể giải quyết bằng nội dung repository,
hãy dừng trước khi tạo dữ liệu bị ảnh hưởng và báo cáo.
# IV. GIAI ĐOẠN 1 — TRIỂN KHAI SONG SONG
Sau khi chốt được quy tắc, phân công:
LUNA 1 — DISEASE REGISTRY
Phạm vi:
diseases/
Công việc:
- Tạo hoặc cập nhật diseases/_TEMPLATE.md.
- Chuẩn hóa YAML front-matter.
- Sử dụng ma_benh làm định danh duy nhất.
- Tạo 6 mục cho thẻ bệnh.
- Tạo các thẻ bệnh được yêu cầu từ nguồn chỉ định.
- Điền nguyên nhân và tiêu chuẩn từ nguồn.
- Phần thiếu để CHƯA CÓ NGUỒN.
- Đặt status draft khi chưa đủ căn cứ.
- Kiểm tra mã trùng và tên bệnh trùng.
LUNA 2 — SYMPTOM MODULES
Phạm vi:
medi_his/ ngoại trừ CAUSES.md.
Công việc:
- Tạo cấu trúc _modules.
- Tạo module triệu chứng kèm theo.
- Tạo module tiền căn.
- Cập nhật checklist medi_his/dau-bung.md.
- Chỉ reference module và mã bệnh.
- Không hardcode nội dung module vào checklist.
- Cập nhật INDEX.md nếu cần.
- Không tự đặt mã bệnh chưa được Terra chốt.
LUNA 3 — VALIDATOR
Phạm vi:
scripts/ và các file kiểm thử cần thiết.
Công việc:
- Tạo scripts/validate.py.
- Chỉ dùng Python standard library.
- Không yêu cầu pip hoặc package bên ngoài.
- Kiểm tra front-matter và metadata.
- Kiểm tra mã bệnh trùng.
- Kiểm tra status.
- Kiểm tra mã tham chiếu không tồn tại.
- Kiểm tra CAUSES.md có khớp registry hay không.
- Có chế độ --check và --regen.
- Chỉ regenerate khi dữ liệu hợp lệ.
- Báo lỗi rõ ràng và trả exit code phù hợp.
Không để các Luna chỉnh sửa cùng một file.
# V. GIAI ĐOẠN 2 — TERRA TÍCH HỢP
Terra chịu trách nhiệm:
1. Xóa diseases/_INDEX.md nếu tồn tại và không còn
   phụ thuộc nào sau khi migration.
2. Sinh medi_his/CAUSES.md từ front-matter.
3. Cập nhật skills/case-workup.md:
   B3 tra front-matter, không dùng CAUSES.md làm nguồn sự thật.
4. Cập nhật skills/cls-interpreter.md:
   Đối chiếu CLS với mục 4 và 5.
5. Cập nhật skills/kb-curator.md.
6. Cập nhật toàn bộ tham chiếu cũ.
7. Cập nhật README.md.
8. Cập nhật AGENTS.md.
9. Đảm bảo routing và handoff vẫn hoạt động.
Không được chỉ cập nhật hai skill được nêu mà bỏ sót
các file khác đang tham chiếu đến cấu trúc cũ.
# VI. DANH SÁCH BỆNH
Dùng đúng các mã sau:
MAT-VIEM
GAN-VIEM
GAN-XO
TUY-VIEM
DD-LOET
TT-LOET
TANG-THUNG
RT-TAC
RTH-VIEM
DT-VIEM
MM-TAC
TIM-NMCT
DMC-PHINH
SAN-TNTC
TN-SOI
PHUC-VIEM
Nguồn nội dung:
knowledge/noi-khoa/11-dau-bung-cap.md
Không lấy kiến thức ngoài repository.
# VII. GIAI ĐOẠN 3 — KIỂM CHỨNG
Terra trực tiếp kiểm tra:
- Toàn bộ front-matter.
- Mã bệnh duy nhất.
- Các tham chiếu trong medi_his/.
- Các mục trong disease cards.
- Nguồn của tiêu chuẩn chẩn đoán.
- Trạng thái draft/sourced.
- Checklist và modules.
- Logic của case-workup.
- Logic của cls-interpreter.
- Tính đúng đắn của CAUSES.md.
- Kết quả scripts/validate.py.
Chạy:
python3 scripts/validate.py --check
Sau khi dữ liệu hợp lệ, chạy:
python3 scripts/validate.py --regen
Sau đó chạy lại --check.
Không tự bỏ qua lỗi validator.
# VIII. GIAI ĐOẠN 4 — XUẤT DIFF
Sau khi hoàn tất:
1. git status --short.
2. git add -N cho các file mới không bị ignore,
   chỉ giới hạn trong phạm vi thay đổi của task.
3. git diff.
4. Đối chiếu diff với yêu cầu ban đầu.
5. Xuất danh sách toàn bộ file mới, sửa và xóa.
6. Báo cáo kết quả validator.
Không dùng git add -A.
Không commit.
Không push.
DỪNG VÀ CHỜ NGƯỜI DÙNG DUYỆT.
# IX. BÁO CÁO CUỐI
Trả kết quả theo cấu trúc:
1. Kiến trúc đã triển khai.
2. Công việc của từng Luna.
3. Danh sách file đã tạo/sửa/xóa.
4. Những thay đổi quan trọng.
5. Các lỗi validator đã phát hiện và xử lý.
6. Những phần chưa thể hoàn thành.
7. Kết quả git diff.
8. Các vấn đề cần người dùng quyết định.
Terra chịu trách nhiệm cuối cùng cho toàn bộ kết quả.
Không được xem báo cáo của Luna là bằng chứng
thay thế cho việc Terra tự kiểm tra.

7. Cách khởi chạy trên Linux

cd /path/to/benh_an
# Kiểm tra trạng thái trước khi chạy
git status --short
# Khởi động Codex
codex

Trong phiên Codex:

/model

Chọn alias Terra, sau đó gửi prompt ở mục 6.

Theo dõi agent:

/subagents

Codex cho phép các subagent hoạt động song song, nhưng chúng cùng kế thừa quyền truy cập và chế độ sandbox của phiên cha. Vì thế, việc phân chia file sở hữu và kiểm soát quyền sửa là rất quan trọng. ChatGPT Learn +1

8. Kết quả cuối cùng mong muốn

Bạn sẽ có một quy trình:

Clinical Harness – Terra/Luna Edition

Terra: Kiến trúc và điều phối

Luna: Thực thi và chỉnh sửa

Validator: Kiểm tra dữ liệu tự động

Human review: Duyệt diff trước khi commit

Terra kiểm soát kiến trúc · Luna làm việc · Validator kiểm chứng · Bạn quyết định chấp nhận.

Một lưu ý cuối: Mình mới xây dựng cấu hình và prompt triển khai dựa trên README, AGENTS.md và bản thiết kế bạn gửi; chưa trực tiếp truy cập hay sửa repository GitHub. Hãy chạy prompt trong thư mục repo để Terra kiểm tra dữ liệu thật trước khi triển khai.

Tài liệu Codex: Subagents và custom agents⁠￼ · Project configuration⁠￼.

Với repo benh_an, mình nghĩ có thể giảm đáng kể token mà không làm giảm chất lượng bằng cách tối ưu cách Terra đọc repo, cách chia việc cho Luna và cách kiểm chứng kết quả.

Điểm quan trọng: không nên tiết kiệm bằng cách giảm reasoning của Terra hoặc cắt bớt quy trình kiểm chứng y khoa. Nên tiết kiệm token ở những phần lặp lại, đọc thừa và giao tiếp không cần thiết.

1. Tối ưu kiến trúc Terra – Luna

Mình đề xuất cấu hình:

Thành phần	Cấu hình đề xuất	Lý do
Terra	Reasoning High	Giữ chất lượng quyết định kiến trúc
Luna	Reasoning Medium	Đủ cho công việc thực thi
Luna đồng thời	2–3	Tránh tạo quá nhiều context
Luna đọc repo	Chỉ file được giao	Tránh đọc trùng
Terra review	Chỉ diff và file trọng yếu	Không đọc lại toàn bộ repo

Nguyên tắc: Terra suy nghĩ sâu, Luna làm việc có phạm vi.

Không nên cho cả ba Luna cùng đọc toàn bộ repo. Việc này vừa tốn token, vừa tạo ra nhiều kết quả trùng lặp.

2. Tối ưu cách đọc repository

Đây có thể là nguồn tiết kiệm lớn nhất.

Hiện tại, nếu mỗi agent đều đọc:

* README.md
* AGENTS.md
* Toàn bộ skills/
* Toàn bộ diseases/
* Toàn bộ medi_his/
* Toàn bộ knowledge/

thì lượng context sẽ tăng rất nhanh.

Thay vào đó, áp dụng nguyên tắc đọc theo tầng:

Tầng 1 – Terra đọc một lần

README.md · AGENTS.md · Cấu trúc thư mục · Các quy tắc kiến trúc

Tầng 2 – Luna 1

Chỉ đọc diseases/ và nguồn được chỉ định

Tầng 2 – Luna 2

Chỉ đọc medi_his/ và module liên quan

Tầng 3 – Terra review

Đọc diff, kiểm tra tham chiếu và kết quả validator. Chỉ mở lại file gốc khi phát hiện bất thường.

Đặc biệt, không yêu cầu Luna đọc toàn bộ knowledge/ nếu chỉ được giao tạo thẻ bệnh từ một tài liệu cụ thể.

3. Dùng Validator thay cho LLM kiểm tra những thứ máy có thể kiểm tra

Đây là tối ưu rất đáng làm với Clinical Harness.

Không nên để Terra và Luna tiêu thụ token để kiểm tra những lỗi đơn giản như:

* Mã bệnh có trùng không?
* Có thiếu ma_benh không?
* Status có hợp lệ không?
* Mã tham chiếu có tồn tại không?
* File registry có khớp front-matter không?
* Có thiếu trường bắt buộc không?

Hãy chuyển các tác vụ này sang scripts/validate.py.

Công việc	Người thực hiện
Kiểm tra mã bệnh trùng	Python
Kiểm tra front-matter	Python
Kiểm tra tham chiếu	Python
Sinh CAUSES.md	Python
Kiểm tra nguồn lâm sàng	Terra
Đánh giá tiêu chuẩn chẩn đoán	Terra
Review tính nhất quán kiến trúc	Terra

Như vậy, Terra chỉ cần xem báo cáo lỗi thay vì tự đọc và đối chiếu hàng trăm file.

Không được thay thế kiểm chứng nguồn y khoa bằng validator đơn giản. Script chỉ kiểm tra cấu trúc và tính toàn vẹn dữ liệu, không thể chứng minh một tiêu chuẩn chẩn đoán là chính xác.

4. Tối ưu cách Luna báo cáo

Một lỗi thường gặp của multi-agent là mỗi Luna trả về một báo cáo rất dài, khiến Terra phải đọc lại nhiều nội dung.

Hãy chuẩn hóa output của Luna.

## LUNA IMPLEMENTATION REPORT
Task: [Task ID]
Status: SUCCESS / PARTIAL / BLOCKED
Files:
- Created:
- Modified:
- Deleted:
Implementation:
- [Tóm tắt thay đổi]
Validation:
- [Các lệnh đã chạy]
- [Kết quả]
Issues:
- [Chỉ liệt kê vấn đề thực sự]
Architecture concerns:
- [Chỉ báo nếu phát hiện vấn đề]
No full file contents unless requested.
No repetition of task instructions.

Quy tắc quan trọng: Luna chỉ báo cáo những thay đổi, không cần kể lại toàn bộ quá trình suy nghĩ.

Terra nhận báo cáo ngắn, sau đó kiểm tra diff khi cần.

5. Chia task để tránh context bị lặp

Với 16 thẻ bệnh, không nên yêu cầu từng Luna tạo tất cả thẻ cùng lúc.

Có thể chia theo nhóm file:

Worker	Phạm vi
Luna 1	6 thẻ bệnh
Luna 2	5 thẻ bệnh
Luna 3	5 thẻ bệnh

Tuy nhiên, chỉ chia sau khi Terra đã xác định rõ template, mã bệnh, quy tắc nguồn và phạm vi nội dung.

Các Luna không cần trao đổi trực tiếp với nhau. Terra là đầu mối duy nhất.

Lưu ý: Chia task nhỏ không phải lúc nào cũng giảm token. Nếu chia quá nhỏ, overhead khởi tạo agent và truyền context có thể lớn hơn phần tiết kiệm. Nên chia theo nhóm file độc lập.

6. Sử dụng Git diff thay vì đọc lại file

Đây là một quy tắc nên thêm vào AGENTS.md:

## Token Efficiency Rules
1. Read only files relevant to the assigned task.
2. Never reread the entire repository unnecessarily.
3. Do not duplicate information already provided by the parent agent.
4. Do not return full file contents in implementation reports.
5. Use concise structured reports.
6. Use git diff to inspect modifications.
7. Use scripts for deterministic validation.
8. Do not repeat completed analysis.
9. Do not ask multiple agents to perform identical audits.
10. Escalate only genuine ambiguities or architecture conflicts.
Terra:
- Maintains the shared architecture context.
- Delegates file-specific work.
- Reviews diffs instead of rereading unchanged files.
Luna:
- Reads only assigned files and required dependencies.
- Reports changes and validation results.
- Does not generate unnecessary explanations.

7. Cấu hình token và reasoning đề xuất

Mình đề xuất bắt đầu bằng cấu hình này:

Terra – Main Agent

Reasoning

High

Phân tích kiến trúc, quyết định mã bệnh, đánh giá nguồn và review cuối.

Luna – Worker

Reasoning

Medium

Thực thi theo specification, tạo file, sửa code và chạy test.

Concurrency

2–3

Số worker tối đa đồng thời.

Review

Diff-first

Chỉ đọc phần thay đổi và mở file gốc khi có dấu hiệu bất thường.

Ví dụ cấu hình:

[agents]
enabled = true
max_concurrent_threads_per_session = 3
default_subagent_model = "gpt-6-luna"
default_subagent_reasoning_effort = "medium"

Lưu ý: cấu hình reasoning là mức nỗ lực suy luận, không phải giới hạn token. Không nên tự đặt max_tokens hoặc các tham số không được Codex hỗ trợ trong config.toml.

8. Phân bổ mức tiết kiệm theo công đoạn

Công đoạn	Cách tối ưu	Ưu tiên
Audit repo	Chỉ đọc file cần thiết	Rất cao
Chốt kiến trúc	Terra đọc kỹ, không cắt	Không tiết kiệm
Tạo 16 thẻ bệnh	Chia nhóm độc lập	Cao
Tạo modules	Luna thực thi theo template	Cao
Validator	Dùng Python	Rất cao
Review	Diff-first	Rất cao
Báo cáo	Structured report	Cao

9. Prompt tối ưu token nên thêm vào Terra

Bạn có thể bổ sung đoạn sau vào cuối prompt điều phối hiện tại:

TOKEN EFFICIENCY POLICY
Optimize token usage without reducing correctness,
clinical safety or verification quality.
1. Terra reads repository-wide instructions once.
2. Luna reads only assigned files and necessary dependencies.
3. Do not duplicate repository audits.
4. Do not ask workers to repeat completed tasks.
5. Assign independent file scopes.
6. Use Python validator for deterministic checks.
7. Use concise structured worker reports.
8. Inspect git diff instead of rereading unchanged files.
9. Do not return full file contents unless explicitly needed.
10. Do not use parallel agents for trivial tasks.
11. Do not reduce Terra reasoning for architectural
    or clinical decisions.
12. Never skip source verification or final validation.
Priority:
Correctness > Clinical safety > Data integrity >
Architecture consistency > Token efficiency.
Terra must minimize redundant context,
not minimize necessary reasoning.

10. Khuyến nghị quan trọng nhất của mình

Với Clinical Harness, mình sẽ chọn ba nguyên tắc:

* Terra giữ context kiến trúc: không bắt Luna tự suy luận lại toàn bộ thiết kế.
* Luna chỉ nhận specification và phạm vi file: không cho worker tự khám phá toàn repo.
* Python chịu trách nhiệm kiểm tra cấu trúc: LLM chỉ tập trung vào phần cần phán đoán.

Đây là cách giảm token mà không hy sinh chất lượng chuyên môn.

Một nâng cấp đáng cân nhắc: Context Manifest

Bạn có thể tạo một file knowledge/ARCHITECTURE_MANIFEST.md hoặc ARCHITECTURE_MANIFEST.md ở root, chứa:

* Sơ đồ thư mục.
* Quy tắc mã bệnh.
* Schema front-matter.
* Quy tắc SSOT.
* Quan hệ giữa skills.
* Quy tắc nguồn và status.
* Danh sách file được phép sửa theo từng task.

Terra đọc manifest khi bắt đầu; Luna chỉ nhận những phần liên quan đến nhiệm vụ.

Điều này đặc biệt hữu ích khi repo lớn dần và có hàng trăm thẻ bệnh.

Mình khuyên triển khai Context Manifest cùng Validator trước, rồi mới mở rộng số Luna. Đây là hai cải tiến có giá trị lâu dài nhất đối với repo của bạn.
