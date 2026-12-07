# OPC VN Business Law

**Skill tham khảo pháp lý – thuế – kế toán cho doanh nghiệp một người tại Việt Nam.**

Dành cho chủ hộ kinh doanh, freelancer, chủ công ty nhỏ và người hỗ trợ họ. Thay vì hỏi AI chung chung “luật này nói gì?”, bạn có thể đưa câu hỏi cùng hồ sơ liên quan để agent giải thích **quy định nào áp dụng cho trường hợp của bạn, còn thiếu gì và nên kiểm gì tiếp theo**.

> **Đây là tài liệu tham khảo, không phải tư vấn pháp lý, thuế hay kế toán.** Xem [miễn trừ trách nhiệm](DISCLAIMER.md) trước khi dùng.

## Cách hoạt động

```mermaid
flowchart TD
    U["Bạn hỏi<br/>Mục tiêu, tình huống, link hoặc ảnh"]
    F["Tệp trên hệ thống của bạn<br/>Hồ sơ và số liệu liên quan mà bạn cho phép đọc"]
    S["Skill OPC VN Business Law<br/>Quy trình tra cứu và nguồn chính thức"]
    A["Agent đối chiếu<br/>Dữ kiện của bạn với quy định đúng kỳ"]
    O["Câu trả lời theo trường hợp của bạn<br/>Kết luận có điều kiện, căn cứ và việc cần kiểm tiếp"]
    U --> A
    F --> A
    S --> A
    A --> O
```

**Bạn cho biết mình muốn quyết định gì; tệp của bạn cho biết doanh nghiệp đang vận hành ra sao; skill giúp agent biết cần kiểm quy định nào.** Tệp có thể là bản tóm tắt doanh nghiệp, bảng doanh thu theo kênh, quy trình xuất hóa đơn hoặc bảng chi phí nhập hàng. Không cần dán lại hết vào chat: đính kèm bản đã che thông tin riêng hoặc chỉ đúng đường dẫn trong workspace mà agent có quyền đọc.

Skill không tự kết nối hay quét hệ thống của bạn. Nếu agent không mở được tệp hoặc chỉ thấy tiêu đề bài viết, nó nên nói rõ, xin đúng đoạn cần kiểm hoặc trả lời theo giả định được ghi rõ. Không đưa hồ sơ riêng lên repo hay issue công khai.

### Thử ngay với câu hỏi của bạn

> Dùng `opc-vn-business-law`. Tôi bán phụ kiện trên sàn và nhập nguyên lô về kho thường. Hãy đọc `quy-trinh-nhap-hang.md` và `chi-phi-mot-sku.xlsx` trong workspace của tôi, rồi đối chiếu với bài tôi gửi về hàng qua kho ngoại quan. Tách quy định đã có hiệu lực, quy định đã ký nhưng chưa áp dụng và dự thảo. Chỉ ra khác biệt với luồng hàng của tôi, khoản nào có thể làm lệch giá và dữ kiện nào còn thiếu trước khi tính.

Hai tên tệp trong ví dụ là minh họa, không có sẵn trong repo. Nếu chỉ muốn kiểm bài viết, gửi link hoặc đoạn trích là đủ; không cần gửi hồ sơ doanh nghiệp.

## Skill giúp bạn hỏi gì?

- Nên kinh doanh dưới mô hình nào?
- Chuyển hộ kinh doanh lên công ty cần gì?
- Có bắt buộc Chủ tịch công ty, kế toán trưởng không?
- Dự thảo Luật Phát triển DNNVV 2026 có gì mới, đã áp dụng được chưa?
- Điều kiện áp dụng thuế theo % doanh thu là gì?
- Tin về miễn thuế hàng qua sàn nói đúng đến đâu, và ảnh hưởng gì tới shop của tôi?

---

## Nội dung

| File | Nội dung |
|---|---|
| `SKILL.md` | Hướng dẫn cho AI: quy trình, nguyên tắc, mẫu câu trả lời, disclaimer |
| `references/00-legal-status.md` | **Nguồn sự thật** về văn bản nào đang hiệu lực, văn bản nào là dự thảo |
| `references/01-entity-models.md` | So sánh hộ kinh doanh, DNTN, TNHH MTV, TNHH 2TV, cổ phần |
| `references/02-draft-sme-law-2026.md` | Dự thảo Luật Phát triển DNNVV 2026, Điều 20 khoản 8 |
| `references/03-governance-tnhh-mtv.md` | Chủ tịch công ty, Giám đốc, người đại diện, điều lệ |
| `references/04-accounting.md` | Kế toán trưởng, Thông tư 58/2026, chế độ kế toán siêu nhỏ |
| `references/05-tax.md` | Thuế TNDN/GTGT, chọn phương pháp, lịch kê khai |
| `references/06-conversion-playbook.md` | 12 bước chuyển đổi hộ kinh doanh |
| `references/07-risk-and-red-flags.md` | Rủi ro, cờ đỏ, khi nào chuyển luật sư |
| `references/08-sources.md` | Nguồn chính thức, quy trình cập nhật |
| [09 — HKD và hóa đơn](<references/09-hkd-tax-invoices.md>) | Tách TNCN/GTGT HKD, doanh thu đa kênh, ngưỡng, hóa đơn điện tử và xử lý sai sót |
| [10 — Báo cáo sử dụng lao động](<references/10-labor-usage-report.md>) | Mẫu 01/PLI: hạn 05/6 và 05/12, kênh nộp Hà Nội (congvieclam, hces.vn), kê khai, ký số, lưu hồ sơ phòng thanh tra; checklist ở `assets/checklist-bao-cao-su-dung-lao-dong.md` |
| [11 — Báo cáo lao động cuối năm](<references/11-year-end-labor-reports.md>) | 7 báo cáo thường được liệt kê cuối năm: bảng hạn và căn cứ, câu hỏi tự xác định diện phải nộp (DN văn phòng nhỏ thường 5/7), kỳ 6 tháng hay quên, nguồn số liệu, checklist, kinh nghiệm thực tế |
| [12 — Hàng nhập qua sàn](references/12-cross-border-ecommerce.md) | Miễn thuế nhập khẩu khác VAT; phân biệt 100k và 1 triệu; kho ngoại quan, kiểm tra chuyên ngành và so chi phí cùng mặt hàng |
| [13 — Kiểm nhận định chính sách](references/13-policy-claim-review.md) | Đọc bài/ảnh/bình luận, đối chiếu văn bản gốc và phân tích theo bối cảnh người hỏi |
| [Checklist tuân thủ](<assets/checklist-tuan-thu-doanh-nghiep.md>) | 85 nghĩa vụ thường gặp của DN nhỏ mới thành lập, chia 10 nhóm: câu hỏi tự kiểm, khi nào rà, văn bản để tra (đầu mối), hồ sơ nên lưu; lịch việc trong năm; bài học khi rà |
| [Template Lark Base checklist tuân thủ](https://due-tmdt46k.sg.larksuite.com/base/QgygbUHdcasUbJsBOk5lwJicgnX) | Bản Lark Base của checklist tuân thủ: 6 bảng liên kết, tiến độ theo nhóm, ưu tiên gợi ý, kinh nghiệm thực tế 54 mục. Mở link → ••• → Tạo bản sao |
| [Checklist thủ tục đăng ký](<assets/checklist-thu-tuc-dang-ky-kinh-doanh.md>) | 29 thủ tục đăng ký doanh nghiệp và hộ kinh doanh, đối chiếu bản gốc NĐ 168/2025, NĐ 296/2026, TT 68/2025 + TT 121/2026: số mẫu, hồ sơ, thời hạn, bẫy hay gặp, căn cứ từng dòng; bảng tra tình huống và việc làm sau khi có kết quả |
| [Danh bạ Sở Nội vụ](<assets/danh-ba-so-noi-vu-34-tinh.md>) | Địa chỉ, email chung của Sở Nội vụ 34 tỉnh, thành; công văn, hạn và kênh nộp báo cáo tiền lương, thưởng Tết 2027 theo tỉnh (đợt 11/2026) |
| `assets/` | Checklist, mẫu điều lệ, bộ câu hỏi tư vấn |
| `scripts/so_sanh_thue.py` | Tính nhanh thuế % doanh thu vs kê khai |
| `evals/evals.json` | Bộ kiểm thử gợi ý cho skill |

## Cài đặt

### Cách 1 — Copy thư mục

Sao chép thư mục này vào nơi agent đọc skill:

| Agent | Thư mục |
|---|---|
| Claude Code | `~/.claude/skills/opc-vn-business-law/` |
| Codex | `~/.codex/skills/opc-vn-business-law/` |
| OpenCode | `~/.config/opencode/skills/opc-vn-business-law/` |
| Harness khác | thư mục `skills/` của harness đó |

Giữ nguyên cấu trúc thư mục (SKILL.md phải nằm ở gốc).

### Cách 2 — Clone từ Git

```bash
git clone https://github.com/diginno-net/opc-vn-business-law.git ~/.claude/skills/opc-vn-business-law
```

> Repo: https://github.com/diginno-net/opc-vn-business-law

### Kiểm tra

Chạy từ **repo clone hoặc gói ZIP đầy đủ**. Gói `.skill` chỉ để cài agent, không chứa bộ eval/kiểm thử phát triển.

```bash
python3 scripts/so_sanh_thue.py --self-test
python3 -m unittest discover -s tests -v
python3 scripts/run_evals.py
```

## Cách dùng

Nói với agent bằng ngôn ngữ tự nhiên:

- "Tôi đang là hộ kinh doanh bán hàng online, doanh thu 6 tỷ/năm. Có nên lên công ty TNHH một thành viên?"
- "Công ty TNHH một thành viên có bắt buộc Chủ tịch công ty không?"
- "Doanh nghiệp siêu nhỏ có cần kế toán trưởng không?"
- "Dự thảo Luật Phát triển DNNVV 2026 có gì mới về doanh nghiệp một người?"
- "So sánh giúp tôi thuế theo % doanh thu và kê khai, doanh thu 8 tỷ, lợi nhuận 1,2 tỷ."
- "Soạn checklist chuyển đổi hộ kinh doanh lên công ty cho tôi."
- "Hộ kinh doanh bán qua sàn và cửa hàng, sàn đã giữ thuế thì còn phải khai và xuất hóa đơn không?"
- "Doanh thu đúng 1 tỷ có phải dùng hóa đơn máy tính tiền? Hóa đơn sai mã số thuế thì sửa thế nào?"

Agent sẽ đọc `SKILL.md`, mở file chuyên đề tương ứng, và trả lời theo mẫu có disclaimer.

## Tính thuế: kiểm điều kiện trước, mô phỏng sau

Từ **1.1.0**, CLI mặc định sàng lọc điều kiện, không còn tự dùng 1,5%/20%. Đây là thay đổi giao diện có chủ đích để tránh trả số sai khi thiếu dữ kiện. Phạm vi đánh giá: doanh nghiệp thành lập theo pháp luật Việt Nam, kỳ 2026; không phải công cụ tính thuế hộ kinh doanh hoặc quyết toán tự động.

```bash
# Chỉ có doanh thu/lợi nhuận: trả thiếu dữ kiện, không kết luận chọn cách nộp.
python3 scripts/so_sanh_thue.py --doanh-thu 8e9 --loi-nhuan 1.2e9 --json

# Sàng lọc: doanh thu căn cứ là năm trước đã xác định/quy đổi đúng NĐ320.
python3 scripts/so_sanh_thue.py --doanh-thu 8e9 --doanh-thu-can-cu 8e9 \
  --nganh dich-vu --xac-dinh-chi-phi khong --ngoai-le khong --json
# Không đạt nhánh % doanh thu <=3 tỷ; không sinh bảng chọn phương pháp.

# Phép tính giả định thuần túy, không chứng minh quyền áp dụng hay số thực nộp:
python3 scripts/so_sanh_thue.py --che-do mo-phong --doanh-thu 8e9 \
  --thu-nhap-tinh-thue 1.2e9 --ty-le 0.015 --thue-suat 0.17 --json
# 120 triệu so với 204 triệu trước miễn/giảm; biên hòa vốn 8,82%.
```

- Tỷ lệ nhập **thập phân duy nhất**: 1,5% → `0.015`, 17% → `0.17`; cách nhập cũ `1.5` bị từ chối, không đoán định dạng.
- `--thu-nhap-tinh-thue` là thu nhập **giả định** trước ưu đãi; `--loi-nhuan` là alias tương thích, không tự chuyển lợi nhuận kế toán thành căn cứ thuế.
- Cần biết ngành, doanh thu căn cứ, khả năng xác định chi phí/thu nhập và ngoại lệ. Doanh nghiệp mới/chưa loại trừ ngoại lệ phải kiểm riêng, không tự gán thuế suất.
- Có nhánh kiểm miễn ngưỡng 1 tỷ và cảnh báo giảm số thuế theo NQ43/2026; **chưa tính miễn/giảm**, chưa xác minh đầy đủ nghị định hướng dẫn cuối cùng. 204 triệu không phải cam kết số thực nộp.
- GTGT được đánh giá độc lập với TNDN. Chọn TT58/TT133/TT99 cũng không tự tạo quyền chọn phương pháp thuế.

Xem `references/05-tax.md` về nguồn/điều kiện, `evals/README.md` về cách chấm. Unit test và eval CLI chạy tự động; rubric câu trả lời cần người hoặc mô hình chấm bằng chứng, không suy test script xanh thành tư vấn pháp lý đúng toàn diện.

## Cộng đồng & dịch vụ

- **Tự động hóa cho bớt việc** — nhóm Facebook cho chủ doanh nghiệp/vận hành: https://www.facebook.com/groups/tudonghoachobotviec/
- **OpenCode VN** — nhóm Facebook cho người build agent/skill: https://www.facebook.com/groups/opencode.io.vn/
- **YouTube**: https://www.youtube.com/@nguyenngothuong
- **Training AI 1:1 cho doanh nghiệp** — làm trên quy trình thật, bàn giao workflow chạy được. Chi tiết: [PROMO.md](PROMO.md).

Nội dung pháp lý/kinh doanh đăng chủ yếu ở nhóm Tự động hóa; nhóm OpenCode dành cho build agent/skill.

## Phạm vi

**Có:** chọn mô hình, chuyển đổi, quản trị công ty một người, kế toán siêu nhỏ, thuế cơ bản, checklist hồ sơ, dự thảo luật 2026; tra cứu TNCN/GTGT HKD và xuất/sửa hóa đơn điện tử có dẫn nguồn. Không có công cụ tính thuế HKD tự động hoặc chức năng phát hành/sửa hóa đơn thật.

**Không:** tranh chấp, tố tụng, M&A, đầu tư nước ngoài, phá sản, ngành nghề có điều kiện phức tạp, tối ưu thuế xuyên biên giới. Những việc này cần luật sư/kế toán hành nghề.

## Trạng thái dữ liệu

- **Thuế/kế toán DN rà soát một phần ngày 28/10/2026; HKD/hóa đơn đối chiếu nguồn 29–30/10**, hoàn thiện tài liệu/kiểm thử 31/10; không phải xác nhận hiệu lực toàn bộ tài liệu. Nội dung mô hình/quản trị/dự thảo khác giữ mốc 17/10/2026 và phải kiểm lại trước dùng.
- Dự thảo Luật Phát triển DNNVV: **chưa phải luật theo hồ sơ 17/10**, dự kiến hiệu lực 01/7/2027; cần kiểm tiến trình mới trước trích dẫn.
- TT58/2026: hiệu lực 01/7/2026, áp dụng năm tài chính bắt đầu từ/sau ngày đó. TT99/2025: hiệu lực 01/01/2026; DNNVV có quyền lựa chọn, không mặc nhiên thay TT133.
- Đã kiểm trực quan TT46 Điều 3 sửa Điều 10 TT133 và TT99 Điều 2/31; chưa khóa toàn bộ chuỗi sửa đổi trên VBPL hoặc nghị định hướng dẫn NQ43 cuối cùng. Xem giới hạn tại `references/00-legal-status.md` và `references/08-sources.md`.
- Kiểm văn bản hiện hành ở mỗi lần tư vấn thuế; không chờ hết 6 tháng mới kiểm.

## Miễn trừ trách nhiệm (tóm tắt)

Nội dung là thông tin tham khảo, không phải tư vấn pháp lý/thuế/kế toán, không tạo quan hệ luật sư – khách hàng, không bảo đảm tính đầy đủ hoặc cập nhật. Người dùng tự chịu trách nhiệm với quyết định của mình. Tác giả và Diginno loại trừ trách nhiệm trong phạm vi pháp luật cho phép. Xem `DISCLAIMER.md`.

## Giấy phép

- Nội dung: **CC BY 4.0** — dùng, sửa, chia sẻ, kể cả thương mại, với điều kiện ghi công và giữ disclaimer.
- Script: **MIT**.

Ghi công đề xuất:

> Dựa trên skill `opc-vn-business-law` của Diginno (CC BY 4.0).

## Đóng góp

1. Kiểm tra `references/00-legal-status.md` trước khi sửa.
2. Cập nhật file chuyên đề + `CHANGELOG.md` + `version`.
3. Chạy đủ ba lệnh ở mục **Kiểm tra**; với câu trả lời skill, chấm rubric riêng theo hướng dẫn eval.
4. Mở pull request mô tả văn bản/nguồn thay đổi.

**Góp kinh nghiệm thực tế (không cần sửa code):** mở issue theo mẫu *Chia sẻ kinh nghiệm tuân thủ* — ghi số mục trong [checklist tuân thủ](<assets/checklist-tuan-thu-doanh-nghiep.md>), tỉnh/thành, thời điểm, chuyện đã xảy ra, cách xử lý và nguồn. Ẩn danh trước khi gửi. Kinh nghiệm được đưa vào mục *Kinh nghiệm thực tế* với nhãn [CĐ #số-issue] sau khi đối chiếu nguồn.

## Phiên bản

- **1.6.0** — 07/12/2026 — thêm chuyên đề hàng nhập qua sàn, kho ngoại quan và quy trình kiểm nhận định từ bài, ảnh, bình luận theo bối cảnh người hỏi. Đã có trên `main`, chưa có GitHub Release riêng.
- **1.5.0** — 05/12/2026 — thêm checklist thủ tục đăng ký doanh nghiệp/hộ kinh doanh và danh bạ Sở Nội vụ. Xem [changelog](CHANGELOG.md) để biết phạm vi đối chiếu nguồn.
- **1.4.0** — 05/12/2026 — thêm bộ 7 báo cáo lao động cuối năm (tự xác định diện phải nộp, kỳ 6 tháng hay quên, kinh nghiệm thực tế); ghi nhận TT 58/2026/TT-BYT thay TT 19/2016 cho báo cáo y tế lao động từ 15/01/2027; 1 kịch bản đánh giá.
- **1.3.0** — 05/12/2026 — thêm báo cáo tình hình sử dụng lao động (Mẫu 01/PLI), checklist tuân thủ 85 nghĩa vụ kèm kinh nghiệm thực tế và mẫu issue góp kinh nghiệm; 3 kịch bản đánh giá. **Đã tạo GitHub Release v1.3.0** (gồm cả thay đổi 1.1.0 và 1.2.0); căn cứ lao động dẫn qua công văn, chưa đọc lại bản gốc.
- **1.2.0** — 30/10/2026 — bổ sung HKD và hóa đơn điện tử, routing và 5 kịch bản đánh giá; hoàn thiện/kiểm thử local 31/10. Bản cập nhật mã nguồn, **chưa tạo tag/GitHub Release 1.2.0**; nguồn đã đọc không đồng nghĩa khóa toàn bộ hiệu lực.
- **1.1.0** — 28–29/10/2026 — kiểm điều kiện thuế trước mô phỏng, bỏ mặc định tỷ lệ, bổ sung TT99 và nguồn miễn/giảm 2026, regression test và rubric; đã tích hợp main, không đồng nghĩa tạo GitHub Release.
- **1.0.2** — 18/10/2026 — cập nhật link repo public, giữ nguyên nội dung pháp lý.
- **1.0.1** — 17/10/2026 — bổ sung Điều 4, đủ 12 khoản Điều 20, Điều 33–35 sau đối chiếu OCR.
- **1.0.0** — 17/10/2026 — bản đầu tiên.
