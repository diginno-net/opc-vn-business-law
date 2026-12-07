# Changelog

## 1.6.0 — 2026-12-07 (cập nhật mã nguồn)

- Thêm chuyên đề thuế nhập khẩu hàng qua sàn, kho ngoại quan và kiểm tra chuyên ngành; tách ngưỡng của NĐ 417 đã ban hành khỏi hồ sơ đề xuất 100k thay NĐ 134.
- Thêm quy trình đọc toàn văn bài/ảnh/bình luận, đối chiếu từng nhận định và áp vào bối cảnh đã biết của người hỏi. Ví dụ tổng hợp, không công bố dữ liệu hội thoại.
- Thêm tình huống đánh giá về tiêu đề thiếu dữ kiện, kho ngoại quan và đối chiếu phí/thuế theo cùng SKU.

## Chưa phát hành — 2026-12-05

- Checklist thủ tục đăng ký: xác minh các dữ kiện Luật Doanh nghiệp (trước gắn [LDN]) với văn bản hợp nhất 67/VBHN-VPQH, thay nhãn bằng số điều; bổ sung đăng ký giảm vốn trong 30 ngày khi góp thiếu (Điều 47, 75), thanh toán cổ phần 90 ngày (Điều 113), gửi và niêm yết quyết định giải thể, thứ tự trả nợ (Điều 208). Cập nhật 00, 08.
- Lưu kết quả lượt chạy semantic đầu tiên: `evals/results/2026-12-05-v1.5.0-e11060b.json` (73/77 assertion, 21/25 tình huống). Audit cho phép địa chỉ báo lỗi công khai khi được trích trong `evals/results/`.

## Chưa phát hành — 2026-12-05

- Thêm link **template Lark Base** cho checklist tuân thủ (README, đầu `assets/checklist-tuan-thu-doanh-nghiep.md`): 85 mục, 10 nhóm, ưu tiên gợi ý P0/P1/P2, cột kinh nghiệm thực tế 54 mục (ẩn danh), lịch năm, 15 văn bản mới kèm mức kiểm. Link công khai chỉ xem; người dùng tạo bản sao để điền. Nội dung template viết mới, không dùng câu chữ của checklist cộng đồng.

## 1.5.0 — 2026-12-05 (GitHub Release v1.5.0)

- Thêm `assets/checklist-thu-tuc-dang-ky-kinh-doanh.md`: 29 thủ tục đăng ký doanh nghiệp (thành lập 5 loại hình, chi nhánh/VPĐD/địa điểm, thay đổi, tạm ngừng, giải thể, chấm dứt, chuyển đổi, cập nhật, cấp lại, hiệu đính, dừng thủ tục) và hộ kinh doanh cấp xã (9 thủ tục, gồm chuyển hộ lên doanh nghiệp). Mỗi dòng có số mẫu, hồ sơ chính, thời hạn, bẫy hay gặp và căn cứ; thêm quy tắc cho agent, bảng tra tình huống, bảng việc phải làm sau khi có kết quả.
- **Đối chiếu bản gốc** NĐ 168/2025, NĐ 296/2026 (hiệu lực 23/07/2026) và văn bản hợp nhất 28/2026/VBHN-BTC (TT 68/2025 + TT 121/2026, TT 121 hiệu lực 21/08/2026) từ PDF Công báo; ghi SHA256 trong 08. Những điểm đáng chú ý: tạm ngừng DN tổng liên tiếp tối đa 24 tháng và phải xác nhận kinh doanh trở lại trong 05 ngày làm việc; chủ sở hữu hưởng lợi ngưỡng 25%; dừng thủ tục, hiệu đính giảm còn 02 ngày làm việc; đổi trụ sở mà đổi cơ quan thuế thì làm thủ tục thuế trước; giải thể gồm hai bước (07 ngày làm việc gửi quyết định, 05 ngày làm việc sau khi trả hết nợ nộp hồ sơ), CP chưa niêm yết kèm sổ đăng ký cổ đông; hộ kinh doanh được nhiều địa điểm, uỷ quyền thành viên hộ phải công chứng/chứng thực, tạm ngừng từ 15 ngày mới phải đăng ký, chấm dứt chỉ cần thông báo Mẫu 4; hộ phải ngừng hoạt động từ khi doanh nghiệp chuyển đổi được cấp giấy.
- Thêm `assets/danh-ba-so-noi-vu-34-tinh.md`: địa chỉ, email chung của Sở Nội vụ 34 tỉnh, thành; công văn, hạn, kênh nộp báo cáo tiền lương, thưởng Tết 2027 (đợt 11/2026). Dữ liệu dạng dữ kiện lấy từ một trang cẩm nang cộng đồng, chưa kiểm từng dòng.
- `audit_public.sh`: cho phép email chung đuôi `.gov.vn` chỉ trong file danh bạ Sở Nội vụ; các email, số điện thoại khác vẫn bị chặn.
- Cập nhật 00 (mục đăng ký DN/HKD), 08 (nguồn, hash), SKILL (từ khoá kích hoạt, bản đồ tài liệu), README; thêm kịch bản đánh giá 25 (tạm ngừng vượt 24 tháng, Mẫu 27 mới, xác nhận trở lại).

## 1.4.0 — 2026-12-05 (GitHub Release v1.4.0)

- Thêm `references/11-year-end-labor-reports.md`: 7 báo cáo lao động thường được liệt kê cuối năm (hạn, căn cứ, mức phạt theo bài tổng hợp, nhãn VALIDITY_UNCONFIRMED), câu hỏi tự xác định diện phải nộp, kỳ 6 tháng hay quên, nơi nhận, nguồn số liệu, checklist và 5 kinh nghiệm thực tế ẩn danh.
- Ghi nhận TT 58/2026/TT-BYT (hiệu lực 15/01/2027) thay TT 19/2016 cho báo cáo y tế lao động: báo cáo năm trước 15/01, Mẫu 01 Phụ lục VII; kỳ năm 2026 vẫn nộp theo TT 19/2016 trước 10/01/2027. Đã đọc các điều về báo cáo, chuyển tiếp, hiệu lực từ PDF chính thức.
- Thêm kịch bản đánh giá 24 (diện phải nộp 7 báo cáo, chuyển tiếp TT 19 → TT 58).
- Lịch năm trong checklist tuân thủ: tách hạn 10/01 và 15/01, thêm mốc đầu tháng 7 cho báo cáo TNLĐ 6 tháng.

## 1.3.0 — 2026-12-05 (GitHub Release v1.3.0; gộp các thay đổi 1.1.0 và 1.2.0 chưa từng phát hành)

- Thêm chuyên đề **báo cáo tình hình sử dụng lao động (Mẫu 01/PLI)**: căn cứ, kỳ hạn 05/6 và 05/12, kênh nộp Hà Nội (congvieclam.hanoi.gov.vn, hces.vn), quy tắc kê khai (người có HĐLĐ, chủ sở hữu không HĐLĐ, mã BHXH), ký số và kiểm chữ ký, đọc lại sau khi nộp, lưu hồ sơ phòng thanh tra, các bẫy thường gặp.
- Thêm asset `checklist-bao-cao-su-dung-lao-dong.md` (checklist A–F, mẫu bảng hồ sơ lưu trữ, lịch sử nộp) và 2 kịch bản đánh giá.
- Căn cứ nghị định và mức phạt được dẫn qua công văn Sở Nội vụ Hà Nội, gắn nhãn VALIDITY_UNCONFIRMED; chưa đọc lại bản gốc NĐ145/NĐ35/NĐ283.
- Thêm `assets/checklist-tuan-thu-doanh-nghiep.md`: 85 nghĩa vụ chia 10 nhóm (pháp lý DN, kế toán, thuế, hoá đơn, lao động, ATVSLĐ–PCCC, BHXH–công đoàn, dữ liệu cá nhân, SHTT–hợp đồng, kiểm soát nội bộ), mỗi mục có câu hỏi tự kiểm, khi nào rà, văn bản để tra (đầu mối) và hồ sơ nên lưu; lịch năm; 6 bài học khi rà. Nội dung viết mới, chỉ tham khảo cách chia nhóm của một checklist cộng đồng; không có dữ liệu doanh nghiệp cụ thể.
- Thêm mục **Kinh nghiệm thực tế** (ẩn danh, ghi nơi và thời điểm) cho các mục #4, #16–18, #46, #54, #57, #60–61, #63, #85 và biểu khảo sát phường/xã; mục **Đóng góp kinh nghiệm**, mẫu issue `.github/ISSUE_TEMPLATE/chia-se-kinh-nghiem.md` và nhãn `kinh-nghiem`.

## 1.2.0 — 2026-10-30 (cập nhật mã nguồn, chưa tạo GitHub Release)

- Bổ sung chuyên đề HKD/cá nhân kinh doanh và hóa đơn: tách GTGT/TNCN, ngưỡng đúng 1 tỷ, doanh thu đa kênh trước phí, phương pháp/ổn định, hóa đơn máy tính tiền và ngoại lệ, thời điểm lập, điều chỉnh/thay thế/trả hàng.
- Đối chiếu NĐ68 + NĐ141, Luật109 + Luật09, NĐ254 và TT91 từ PDF chính thức; bổ sung điều khoản thời hạn/thay thế của NĐ252, hiệu lực/bãi bỏ một phần/thay mẫu của TT89 và đính chính QĐ2551. Không coi nguồn gốc đã đọc là chứng nhận toàn bộ hiệu lực; toàn bộ thủ tục sau 01/07/2026 và hướng dẫn NQ43 vẫn chưa khóa.
- Thêm Quy trình F, routing và 5 kịch bản đánh giá HKD–hóa đơn (tổng 20); không mở rộng CLI TNDN thành công cụ tính HKD, không thay engine/site vận hành hay sửa hóa đơn thật.

## Bổ sung sau cập nhật 1.1.0 trên main — chưa tạo Release mới

- Thêm quy tắc báo lỗi/đề xuất cập nhật bằng công cụ email nếu môi trường có hỗ trợ: kiểm nguồn, xin đồng ý trước gửi, ẩn danh và xác minh kết quả; thiếu quyền/tool thì trả bản nháp. Không tự gửi hội thoại/hồ sơ khách hoặc mở issue public.
- Audit chỉ cho phép địa chỉ nhận báo lỗi công khai được tác giả chỉ định trong SKILL; các email khác và số điện thoại vẫn bị chặn.

## 1.1.0 — 2026-10-29 (đã cập nhật trên main)

- **Trạng thái:** mã nguồn và tài liệu đã được gộp vào `main` ngày 29/10/2026 qua [PR #1](https://github.com/diginno-net/opc-vn-business-law/pull/1). Chưa tạo tag/GitHub Release 1.1.0; gói tải trong Releases vẫn là 1.0.2. Dùng repo `main` để lấy bản cập nhật này.
- **Mốc kiểm chứng pháp lý:** 28/10/2026, không phải ngày merge; chỉ rà soát trong phạm vi thuế/kế toán nêu dưới đây.

- **Đính chính:** ví dụ 8 tỷ cũ dùng 20% mặc định; phép tính 17% là 204 triệu và biên hòa vốn 8,82% **trước miễn/giảm**, không xác nhận doanh nghiệp được dùng phương pháp % doanh thu. Sửa chiều kết luận hòa vốn trong tài liệu.
- CLI mặc định `danh-gia`, tách doanh thu kỳ hiện tại với doanh thu căn cứ năm trước; không kết luận khi thiếu dữ kiện/ngoại lệ. Sàng lọc điều kiện % doanh thu <=3 tỷ, khả năng xác định chi phí/thu nhập và nhánh kiểm miễn <=1 tỷ.
- **Thay đổi tương thích:** mô phỏng phải ghi `--che-do mo-phong` cùng hai tỷ lệ tường minh. Chỉ nhận phân số thập phân (0.015, 0.17); bỏ cách nhập 1.5 và hai giá trị mặc định. Giữ `--loi-nhuan` làm alias cho `--thu-nhap-tinh-thue` giả định.
- Chặn đầu vào/kết quả NaN/Infinity; không gắn phương pháp TNDN với quyền khấu trừ GTGT. Không tự tính số thực nộp sau ưu đãi; cảnh báo NQ43/2026 và phần hướng dẫn chưa xác minh.
- Bổ sung TT99, phạm vi/lựa chọn TT133 và kỳ áp dụng TT58. Sửa thông tin môn bài từ 2026, lương chủ TNHH MTV cá nhân và thu nhập sau hoàn thành nghĩa vụ TNDN.
- Thêm regression test stdlib, eval CLI tự động và rubric câu trả lời có cơ chế nhận điểm/bằng chứng; không coi test số học là benchmark tư vấn pháp lý.
- Phạm vi rà soát pháp lý **một phần** ngày 28/10; không tuyên bố cập nhật toàn bộ luật, hiệu lực TT133 hoặc nghị định hướng dẫn NQ43 cuối cùng.
- Đóng gói theo danh sách nguồn công khai, không di chuyển `.git` hay xóa cả `dist`; ZIP đầy đủ có test/eval, `.skill` chỉ chứa runtime/tài liệu cài agent.
- Kiểm bổ sung theo legal-docs-vn: tải đủ 10 phần TT99; kiểm hình TT46 Điều 3/7 sửa Điều 10 TT133; bổ sung TT58 Điều 11 chuyển số dư. Không biến việc chưa tìm được hướng dẫn riêng năm dương lịch 2026 thành khẳng định không có quy tắc chuyển sổ.

## 1.0.2 — 2026-10-18

- Cập nhật link repo public (`diginno-net/opc-vn-business-law`) trong README.
- Không thay đổi nội dung pháp lý.


## 1.0.1 — 2026-10-17

- Đối chiếu OCR 27 trang văn bản gốc: khớp 99,7%, không thiếu trang, không có dữ liệu nhạy cảm.
- Bổ sung `references/02-draft-sme-law-2026.md`: tiêu chí DNNVV (Điều 4), bảng đủ 12 khoản Điều 20, Điều 33–35.
- Không thay đổi kết luận pháp lý; chỉ bổ sung độ phủ.


## 1.0.0 — 2026-10-17

Bản phát hành đầu tiên.

- Skill `opc-vn-business-law`: cẩm nang pháp lý – thuế – kế toán cho doanh nghiệp một người tại Việt Nam.
- 9 tài liệu tham khảo: trạng thái pháp lý, mô hình kinh doanh, dự thảo Luật Phát triển DNNVV 2026, quản trị TNHH MTV, kế toán siêu nhỏ, thuế, playbook chuyển đổi, rủi ro, nguồn.
- Bộ công cụ: checklist chuyển đổi, mẫu điều lệ tối giản, bộ câu hỏi tư vấn 30 phút.
- Script `so_sanh_thue.py` (thuế % doanh thu vs kê khai) + self-test.
- Disclaimer tiếng Việt và tiếng Anh; giấy phép CC BY 4.0 (nội dung) + MIT (script).
- Bộ eval gợi ý cho kiểm thử skill.
- `PROMO.md`: mời cộng đồng (2 nhóm Facebook + YouTube) và CTA dịch vụ Training AI 1:1.
- `scripts/audit_public.sh`: quét secret/PII/đường dẫn và kiểm tra bên trong gói.
- `scripts/package_skill.sh`: đóng gói `.skill` sạch (loại `.git`, `launch/`, `evals/`).
- Phạm vi quảng cáo đợt này: chỉ nhóm Tự động hóa cho bớt việc; nhóm OpenCode để dành cho nội dung build agent/skill.

Nguồn chính: Cổng thông tin Quốc hội (duthaoonline.quochoi.vn), Công báo Chính phủ, Luật Doanh nghiệp 2020, Luật Kế toán 2015, Nghị định 174/2016/NĐ-CP, Thông tư 58/2026/TT-BTC, Nghị định 80/2021/NĐ-CP, Luật Thuế TNDN 67/2025/QH15.

Mốc dữ liệu: 17/10/2026.
