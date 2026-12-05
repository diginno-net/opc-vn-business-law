# Hướng dẫn duy trì & phát hành

Tài liệu dành cho người duy trì skill. Trước khi phát hành, chạy qua checklist bên dưới.

## Kiểm chứng sau 1.5.0 — 05/12/2026 (trên main, chưa phát hành)

- **Luật Doanh nghiệp:** đọc Văn bản hợp nhất 67/VBHN-VPQH (Luật 59/2020 + 03/2022 + 76/2025) từ PDF Công báo; xác minh toàn bộ dữ kiện [LDN] trong checklist thủ tục đăng ký (Điều 26, 30, 31, 46, 47, 75, 111, 113, 120, 177, 188, 208), không có dòng nào sai; bổ sung hạn đăng ký giảm vốn 30 ngày khi góp thiếu, hạn thanh toán cổ phần 90 ngày, nơi gửi quyết định giải thể, thứ tự trả nợ.
- **Chạy bộ semantic 25 tình huống lần đầu** (`evals/results/2026-12-05-v1.5.0-e11060b.json`): người trả lời là subagent `claude-opus-5-5` chỉ đọc bản chụp skill commit `e11060b` (không có evals/tests, không có web). Người chấm là subagent `claude-opus-5-5` khác, độc lập, đối chiếu rubric, skill và bản trích văn bản gốc. `run_evals.py --grades`: schema hợp lệ; **77 assertion: 73 đạt, 4 trượt; 21/25 tình huống đạt trọn**. Trượt: 8 `annualization` (quy đổi doanh thu kỳ ngắn, DN mới), 9 `industry-not-vat` (không giải thích 5%/2% là tỷ lệ GTGT/thuế hộ), 14 `domain-validation` (công cụ vẫn tính khi thu nhập > doanh thu), 15 `verify-error` (đề xuất sửa lỗi khi chưa đối chiếu nguồn).
- **Giới hạn:** người trả lời và người chấm cùng họ mô hình, có thể cùng điểm mù; đây là một lượt chạy, không phải tỷ lệ chính xác của skill. Kết quả gắn với commit và mô hình nêu trên.

## Kiểm chứng 1.5.0 — chạy local 05/12/2026, phát hành GitHub Release v1.5.0

- Thêm `assets/checklist-thu-tuc-dang-ky-kinh-doanh.md`, `assets/danh-ba-so-noi-vu-34-tinh.md`, kịch bản đánh giá 25; cập nhật 00, 08, SKILL, README; audit cho phép email `.gov.vn` chỉ trong file danh bạ.
- Đã tải PDF Công báo NĐ 168/2025 (2 phần), NĐ 296/2026, VBHN 28/2026 (TT 68 + TT 121), kiểm SHA256, trích chữ bằng `pdftotext` và đọc các điều ghi trong 08. Luật Doanh nghiệp chưa đọc lại (nhãn [LDN]); PDF TT 121 riêng chưa đọc, dùng văn bản hợp nhất.
- Kết quả test, eval, đóng gói, audit: xem mục kiểm chứng trong release note v1.5.0.

## Kiểm chứng 1.4.0 — chạy local 05/12/2026, phát hành GitHub Release v1.4.0

- Thêm `references/11-year-end-labor-reports.md` (7 báo cáo lao động cuối năm, câu hỏi tự xác định diện phải nộp, kỳ 6 tháng, checklist, kinh nghiệm ẩn danh) và kịch bản đánh giá 24.
- `python3 -B -m unittest discover -s tests -q`: **42 test pass**. `python3 -B scripts/run_evals.py`: **58/58 ca CLI pass**; semantic **24 tình huống / 74 assertion** chưa chạy/chấm mô hình.
- `--self-test`, `git diff --check`, hai lệnh đóng gói (ZIP 37 file, `.skill` 25 file, cả hai có chuyên đề 11, không chứa `.github/`, `launch/`) và `audit_public.sh`: pass.
- TT 58/2026/TT-BYT: đã đọc Điều 17 khoản 2, Điều 19, Điều 20 từ PDF trên cổng văn bản Chính phủ. Các căn cứ khác của chuyên đề 11 (TT 07/2016, NĐ 39/2016, TT 19/2016, Luật Việc làm, NĐ 283/2026) dẫn qua bài tổng hợp, nhãn VALIDITY_UNCONFIRMED.

## Kiểm chứng 1.3.0 — chạy local 05/12/2026, phát hành GitHub Release v1.3.0

- Thêm `references/10-labor-usage-report.md`, `assets/checklist-bao-cao-su-dung-lao-dong.md`, `assets/checklist-tuan-thu-doanh-nghiep.md` (viết mới, đo độ trùng với checklist cộng đồng tham khảo: chỉ còn tên nghĩa vụ/tên luật), mẫu issue góp kinh nghiệm.
- `python3 -B -m unittest discover -s tests -q`: pass. `python3 -B scripts/run_evals.py`: **58/58 ca CLI pass**; semantic **23 tình huống / 70 assertion** chưa chạy/chấm mô hình.
- `--self-test`, `git diff --check`, hai lệnh đóng gói (ZIP 36 file, `.skill` 24 file) và `audit_public.sh`: pass; đã kiểm gói có hai chuyên đề mới, không chứa `.github/`, `launch/`.
- Căn cứ chuyên đề lao động (NĐ145/NĐ35/NĐ283, CV 1804) dẫn qua công văn Sở Nội vụ Hà Nội, nhãn VALIDITY_UNCONFIRMED; chưa đọc bản gốc.

## Kiểm chứng 1.2.0 — chạy local 31/10/2026, chưa phát hành

- `quick_validate.py`: metadata skill hợp lệ.
- Thêm chuyên đề HKD/hóa đơn, routing và 5 kịch bản semantic; không mở rộng calculator TNDN sang HKD. Nguồn HKD thu thập/đối chiếu 29–30/10, không chứng nhận toàn bộ sửa đổi tới 31/10.
- `python3 -B -m unittest discover -s tests -q`: **42 test pass** (số học/cổng CLI, runner/grader, đóng gói, kèm chuyên đề HKD trong runtime).
- `python3 -B scripts/run_evals.py`: **58/58 ca CLI pass**; `skill_grading.status=not_run` — chưa chạy/chấm bộ câu trả lời mô hình.
- `--self-test`, `git diff --check`, hai lệnh đóng gói và `audit_public.sh`: pass. Quét mẫu không thay việc soát thủ công dữ liệu riêng tư hoặc xác minh luật.
- Bộ semantic có **23 tình huống / 70 assertion** (thêm 21–22 báo cáo sử dụng lao động, 23 checklist tuân thủ ngày 05/12/2026), chưa chạy/chấm câu trả lời mô hình; không công bố tỷ lệ chính xác của skill từ test CLI. Review độc lập 31/10 không phát hiện lỗi cần sửa trong chuyên đề HKD, routing, eval 16–20 và cấu trúc gói 1.2.0; đã đối chiếu điều khoản với nguồn cache, kiểm hash 20 file manifest. Review độc lập bổ sung đã kiểm riêng các đoạn/row NĐ252/TT89/QĐ2551 trong chuyên đề và tài liệu trạng thái/nguồn: không có lỗi cần sửa; 4 hash/số trang khớp PDF cache. Không chứng nhận hiệu lực pháp luật toàn diện.
- Lượt legal-docs-vn bổ sung 28/10 đã kiểm hình TT46 Điều 3/7 (sửa Điều 10 TT133) và TT99 Điều 2/31; tải đủ 10 phần TT99. TT58 có Điều 11 chuyển số dư; còn phải kiểm chuỗi sửa đổi sau đó, hướng dẫn riêng cho khoảng giao năm dương lịch 2026, nghị định hướng dẫn NQ43 cuối cùng. Nội dung ngoài thuế/kế toán chưa được rà toàn bộ.
- ZIP chứa đầy đủ eval/test; `.skill` chứa runtime/tài liệu để cài agent. Builder không di chuyển `.git`, không xóa cả thư mục bản đóng gói cũ. Đóng gói local không đồng nghĩa được phép publish.

## 1. Trước khi publish — checklist

- [ ] `SKILL.md` có `name`, `description`, `license`, `metadata.version`, `metadata.as_of`.
- [ ] `references/00-legal-status.md` đúng mốc thời gian; không còn văn bản hết hiệu lực bị ghi là "đang áp dụng".
- [ ] Mọi tuyên bố pháp lý có nguồn; dự thảo được đánh dấu rõ.
- [ ] `DISCLAIMER.md` có tiếng Việt + tiếng Anh; xuất hiện trong `SKILL.md` và `README.md`.
- [ ] Không có dữ liệu nội bộ: tên khách, số liệu sống, giá nội bộ, chiến lược kinh doanh, token, đường dẫn máy cá nhân.
- [ ] `python3 scripts/so_sanh_thue.py --self-test` chạy OK.
- [ ] `python3 -m unittest discover -s tests -v` và `python3 scripts/run_evals.py` chạy OK; các ca thiếu dữ kiện không trả số chắc chắn.
- [ ] Rubric câu trả lời được chấm riêng với bằng chứng; chưa chạy model eval thì báo rõ, không dùng kết quả CLI thay thế.
- [ ] `CHANGELOG.md` khớp version.
- [ ] Không có link chết trong `references/08-sources.md`.

Kiểm tra nhanh:

```bash
bash scripts/audit_public.sh
```

Script sẽ quét secret/token, đường dẫn máy, email/số điện thoại, tên hệ thống nội bộ, và kiểm tra bên trong file zip/.skill (không có `.git`, `dist`, file lạ). Bước soát tên khách/nhân sự vẫn phải làm thủ công theo danh sách nội bộ — **không lưu danh sách đó trong repo**.

Sau khi đóng gói, chạy lại audit; chỉ phát hành khi PASS.

## 2. Chốt đích publish

Trước khi tạo repo/release, xác nhận:

- **Repo:** `diginno-net/opc-vn-business-law` (public) — hoặc repo khác do người duyệt chọn.
- **License:** CC BY 4.0 (nội dung) + MIT (script).
- **Tên hiển thị:** OPC VN Business Law.
- **Mô tả ngắn:** "Skill tham khảo pháp lý – thuế – kế toán cho doanh nghiệp một người tại Việt Nam."

Không tạo repo trùng. Kiểm tra `git remote -v` trước khi push.

## 3. Phát hành bản đầu

```bash
cd opc-vn-business-law
git init
git add .
git commit -m "feat: opc-vn-business-law v1.0.0"
git branch -M main
git remote add origin https://github.com/diginno-net/opc-vn-business-law.git
git push -u origin main

bash scripts/package_skill.sh   # tao .skill, loai .git/launch/evals
bash scripts/build_dist.sh      # tao .zip, loai .git/launch
gh release create v1.0.0 dist/opc-vn-business-law-v1.0.0.zip \
  --title "v1.0.0" \
  --notes "Bản đầu tiên: mô hình doanh nghiệp một người, chuyển đổi hộ kinh doanh, dự thảo Luật Phát triển DNNVV 2026, kế toán siêu nhỏ, thuế."
```

Nếu chưa có `gh`, tạo release thủ công và đính kèm file zip trong `dist/`.

## 4. Gói phát hành

Hai script đóng gói:

- `scripts/package_skill.sh` → `dist/opc-vn-business-law.skill` (không có `.git`, `launch/`, `evals/`).
- `scripts/build_dist.sh` → `dist/opc-vn-business-law-v<version>.zip` (không có `.git`, `launch/`; có `evals/`).

Sau khi đóng gói, chạy `bash scripts/audit_public.sh` và chỉ phát hành khi PASS.

Nội dung zip giữ nguyên cấu trúc thư mục, có `SKILL.md` ở gốc.

## 5. Sau khi publish

- Ghim issue mẫu: báo lỗi pháp lý, đề xuất cập nhật, câu hỏi.
- Ghi rõ trong README: "Không phải tư vấn pháp lý; không trả lời câu hỏi cá nhân qua issue."
- Lịch rà soát: hàng tháng (thuế), hàng quý (dự thảo luật), 6 tháng (toàn bộ).
- Khi có luật mới: cập nhật `00-legal-status.md` trước, tăng version, release mới.
- Không hứa SLA trả lời.

## 6. Truyền thông đề xuất

- Bài giới thiệu: "Vì sao 'không cần kế toán trưởng' không phải là tin mới" — dùng đúng insight trong `references/02-draft-sme-law-2026.md`.
- Demo 3 prompt mẫu (chọn mô hình, kiểm tra Chủ tịch, so sánh thuế).
- Kèm disclaimer ngay trong bài, không chỉ trong repo.

## 7. Dữ liệu không đưa vào bản công khai

- Số liệu tài chính nội bộ, giá dịch vụ, chiến lược bán.
- Tên khách hàng, hợp đồng, hồ sơ thật.
- Đường dẫn máy cá nhân, token, API key.
- `launch/` là nháp nội bộ (bài đăng, CTA, kế hoạch); không commit, không đóng gói, không publish khi chưa duyệt.
- `.audit-internal-terms` chứa tên khách/hệ thống nội bộ để audit local; đã gitignore, **không commit**.

## 8. Rollback

Nếu phát hiện nội dung sai hoặc lộ thông tin:

1. Sửa hoặc xoá file trong repo.
2. Release bản vá (patch version).
3. Ghi rõ trong `CHANGELOG.md`.
4. Nếu đã chia sẻ zip: thu hồi link, thông báo bản thay thế.
