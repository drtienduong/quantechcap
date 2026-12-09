# QuanTechCap - Mô tả dự án

Chủ dự án: Dương. Nguồn: tóm tắt hội thoại `tomtathoithoai.txt` (26/10/2026), đối chiếu với thiết kế `C:\Claude\workspace\claude_traders\QUANTECHCAP_DESIGN.md` (v0.2) và code thử nghiệm trong `claude_traders\quantechcap\`.

Ghi chú: mục nào ghi "chưa kiểm chứng" nghĩa là chưa ai đo hoặc thử.

---

## 1. Mục đích

Hệ thống cho một nhóm quant trader cùng nghiên cứu alpha forex:

- Mục tiêu của mỗi trader: tạo alpha vượt bộ lọc IS (sau đó OS1 và xác nhận). OS2 là holdout mù do Dương giữ.
- Mọi trader dùng chung một bộ dữ liệu tick (`data-tickstory`, khoảng 627 GB) nằm trên máy bàn của Dương.
- Trader tự dùng AI của họ trên máy của họ để viết alpha theo bộ khung QuanTechCap, nộp mã nguồn lên web, chạy backtest/optimize trên data-server, rồi xem báo cáo trên web (quyết định 29/10/2026).
- Toàn bộ platform đặt tại một địa chỉ: `research.quantechcap.com` (Dương chốt 28/10/2026). Không tạo subdomain riêng cho từng trader; mỗi trader chỉ có một tài khoản đăng nhập. Slug trader (ASCII, gạch ngang, ví dụ `nguyen-an`) chỉ dùng nội bộ.
- Dương thấy tất cả. Trader không thấy alpha của nhau.

Ngoài phạm vi giai đoạn đầu: giao dịch thật, thanh toán, chia sẻ dữ liệu thô ra ngoài.

---

## 2. Các quyết định đã chốt

1. Dương sở hữu `quantechcap.com`, DNS ở Cloudflare.
2. Máy bàn của Dương chạy 24/7.
3. Trader đăng nhập bằng email và mật khẩu do Dương cấp trực tiếp. Không đăng ký tự do.
4. Web server đặt ở VPS OVHcloud Singapore: 2 vCore, 4 GB RAM, đĩa 40 GB.
5. **Máy bàn tính toán, VPS chỉ hiển thị.** Máy bàn luôn là bên gọi ra VPS, VPS không có đường vào máy bàn. Lý do: bộ tick quá nặng để kéo qua mạng, VPS nhỏ không chạy nổi optimizer, và nếu VPS bị tấn công thì không có đường vào máy bàn.
6. **Alpha nộp qua web, có cổng kiểm** (đổi ngày 29/10/2026, thay cho "cách 1" agent viết alpha):
 - Trader tự viết alpha bằng AI của họ, dựa trên bộ khung + alpha mẫu tải trên web. Dương KHÔNG cung cấp agent cho trader, KHÔNG phát SDK/engine, KHÔNG phát dữ liệu mẫu. Mọi lần chạy đều trên data-server.
 - Trader nộp MÃ NGUỒN `.rs` (không nộp file chạy). Web chỉ giữ mã tạm đến khi data-server kéo về rồi xóa; mã và report lưu ở data-server.
 - Data-server: khu cách ly -> công cụ kiểm tra tự động (danh sách cho phép) -> biên dịch thử (chỉ trả lỗi thuộc alpha) -> duyệt (agent platform duyệt; trader được Dương cấp quyền trong desk_config thì tự duyệt) -> mới vào thư mục alpha của trader.
 - Alpha chỉ được dùng dữ liệu engine đưa vào (tick/bar trong data-server). Không đọc file, mạng, tiến trình, biến môi trường, không `unsafe`, không dữ liệu ngoài.
 - Bắt buộc trước khi nhận mã của trader ngoài Dương: `data-is` (giấu OS2) và tài khoản Windows quyền thấp `qc_runner` để biên dịch/chạy alpha.
7. **Web không nhận file `.ini` thô.** Form có cấu trúc, máy bàn tự dựng lại file cấu hình và tự ép `data_folder`, `swap_folder`, `todate`.
8. **Tách job IS và OS1.** Job optimize chạy đến 2024-01-01 nên `results.sqlite` không bao giờ chứa OS1. OS1 là loại job riêng, chỉ cho biến thể đã pass IS, qua cổng có ghi sổ.
9. **Tải báo cáo theo nhu cầu.** Web chỉ nhận bản tóm tắt. Danh sách lệnh (phần nặng nhất) chỉ tải khi trader bấm xem, mỗi trang 100 lệnh. Phần run cũng làm tương tự.
10. **OS2:** Dương không chấp nhận để mã alpha đọc được OS2 (đã nói rõ trong hội thoại). Nhưng bản thử nghiệm hiện tại chưa cần giấu OS2 (Dương xác nhận). Việc giấu OS2 vẫn là điều kiện bắt buộc trước khi cho trader thật dùng.

---

## 3. Kiến trúc

```
Trader (trình duyệt)                 Trader (Telegram)
       |                                   |
       v                                   v
VPS OVH Singapore                    MÁY BÀN CỦA DƯƠNG (24/7)
 - web: đăng nhập, form job,          - (bỏ agent cho trader từ 29/10/2026)
   hàng đợi, trạng thái, báo cáo      - desk: gọi ra web lấy job
 - lưu bản tóm tắt báo cáo            - backtest tool (rq_run) + data-tickstory
                                      - thư mục report của từng trader
        ^                                     |
        |  máy bàn gọi ra (long-poll,         |
        +-- đẩy tóm tắt, tiến độ, trang lệnh -+
```

Luồng một job (như đã thống nhất):
1. Trader đăng nhập web, chọn alpha trong danh sách, nhập lưới tham số (start, step, stop), symbol, khung thời gian bằng form.
2. Cấu hình có cấu trúc (không phải ini, không phải mã) nằm trong hàng đợi trên VPS.
3. Máy bàn hỏi VPS có job mới không. Nhận job, kiểm tra lại độc lập (không tin web), tự dựng ini, ép đường dẫn và `todate`.
4. Máy bàn chạy `rq_run.py` (giới hạn CPU 50%, mỗi lúc một run nặng). Kết quả lưu ở `<trader>\report\<alpha>\ver_..._opt_...\`.
5. Máy bàn đẩy lên VPS bản tóm tắt (bảng biến thể) và tiến độ. Trades và equity chỉ gửi khi trader bấm xem.
6. Máy bàn offline thì web phải báo rõ job đang chờ.

Thành phần máy bàn (data-server): desk, công cụ kiểm tra alpha, worker, thư mục alpha/submissions/report của từng trader.
Thành phần VPS (đề xuất): Caddy (TLS cho research.quantechcap.com), lớp đăng nhập, viewer.
Cloudflare: một bản ghi A `research.quantechcap.com` trỏ về VPS (không cần wildcard). Lần đầu DNS-only để Caddy xin chứng chỉ; bật proxy hay không thì chưa quyết.

---

## 4. Bộ lọc và quy tắc dữ liệu

- IS: từ đầu dữ liệu đến 2024-01-01. OS1: 2024 đến 2026. OS2: từ 2026-01-01, holdout mù chỉ Dương dùng.
- Trader không được thấy OS1 của mọi biến thể (tránh chọn tham số theo OS1, tức overfit). Web chỉ đăng bản IS-only.
- OS2 không lên web cho tài khoản loại 1. Từ 2026-11-21 (Dương quyết) tài khoản loại 2 chạy và xem được cả OS2 (xem mục "OS2 cho loại 2").
- Luật crypto (IS >= 5.9 năm, Sharpe sqrt(365), TIT 7/7) áp khi mọi symbol thuộc BTCUSD, ETHUSD và 5 symbol Binance `_BN` (BTC, ETH, BNB, LTC, NEO). Trước 2026-12-07 thiếu BNB/LTC/NEO nên các run có 3 symbol này bị chấm theo luật FX (đòi IS 9.9 năm) và trượt oan; đã sửa rq_eval (3 bản) và qc_common, chấm lại report trader.
- Tên alpha có đuôi `_<tên trader>` (ví dụ `alpha_breakout_day_duong_nguyen`). Desk chỉ liệt kê alpha khớp đuôi này. Từ 2026-11-11 trader nộp với tên tùy ý: platform tự thêm đuôi cố định của tài khoản (không thêm lần nữa nếu đã có) và desk tự đặt `fn name()` theo tên cuối.

---

## 5. Hiện trạng (bản thử nghiệm)

Đang thử với một trader: **duong-nguyen**, agent `duong_nguyen_claude`.

Cây code: `C:\Claude\workspace\claude_traders\quantechcap\`
- `common\qc_common.py`: phần dùng chung (kiểm tra job, dựng ini, giới hạn mặc định).
- `desk\qc_desk.py`: tác tử trên máy bàn. Chỉ gọi ra web, kiểm tra lại cấu hình, chạy `rq_run`, báo tiến độ, trả trang lệnh/equity khi được hỏi, hỗ trợ hủy job.
- `web\qc_web.py`, `qc_admin.py`, `static\*`: web (hiện nghe `127.0.0.1:8800`), SQLite `qc.sqlite`, đăng nhập.
- Workspace trader: `duong_nguyen_claude\` (alpha, report, notes, lab).

Đã quan sát được:
- Ít nhất 9 job chạy qua luồng web → desk, đều exit 0. Job optimize (job 3) tạo report đúng cấu trúc `ver_..._opt_...` kèm `_eval`.
- Các job chạy chỉ vài giây trong khi một run thật mất khoảng 77 phút. Cấu hình thử có vẻ rất ngắn nên kết quả chỉ dùng để kiểm tra luồng. Nguyên nhân chưa xác nhận.

Docker (2026-10-27): web đóng gói được bằng `docker-compose.yml` ở gốc repo (xem `DOCKER.md`): image python slim, không cần pip, user thường, root chỉ đọc, chỉ mở 127.0.0.1:8800, config + SQLite trong volume `qc_web_data`, tự tạo desk_token lần đầu. Đã kiểm luồng khởi động bằng Python với cùng biến môi trường; CHƯA build/chạy image thật vì máy bàn chưa có Docker. Desk không nằm trong compose (engine .exe Windows, cpucap dùng API Windows); desk tự gọi ra web. Caddy nằm trong compose ở profile `prod`: VPS có `.env` (COMPOSE_PROFILES=prod) thì `docker compose up` ra https://research.quantechcap.com; localhost không có `.env` thì chỉ web ở http://127.0.0.1:8800. Đã kiểm: Caddyfile hợp lệ (caddy validate 2.8.4), chạy thử Caddy proxy trước web: đăng nhập được, cookie có Secure, header HSTS/nosniff/DENY có. Chưa kiểm: xin chứng chỉ thật trên VPS, build image Docker thật.

VPS (2026-10-28): VPS 15.235.208.240 (Ubuntu 26.04) dùng chung với các dịch vụ có sẵn của Dương (Nginx Proxy Manager giữ 80/443 cho note.quantechcap.com, Portainer, RustDesk, webnote, openclaw). Vì vậy KHÔNG dùng Caddy; web chạy ở /opt/stacks/quantechcap (docker-compose.yml + docker-compose.npm.yml, .env từ .env.npm.example), container quantechcap-web nối mạng `proxy` của NPM, chỉ publish 127.0.0.1:8800. NPM proxy host research.quantechcap.com -> quantechcap-web:8800 (Let's Encrypt). Đã kiểm: build image thật trên VPS OK, healthy, NPM gọi được web (200). Token desk đã đổi (tạo mới trên VPS), tài khoản web mới (mật khẩu ở file trên máy bàn, ngoài repo). Desk chạy qua Task Scheduler QuanTechCap_desk (lúc đăng nhập, run_desk.ps1 tự khởi động lại), web_url https://research.quantechcap.com.
Đã lên mạng (2026-10-28): https://research.quantechcap.com qua NPM (Let's Encrypt, Force SSL, HSTS). Kiểm thử đầu-cuối 18/18 PASS (đăng nhập, cô lập 2 tài khoản, CSRF, chặn todate > 2024, job smoke web -> desk -> kết quả, trang lệnh theo yêu cầu). Chưa kiểm trên trình duyệt thật. Admin chưa có màn xem dữ liệu của trader (API lọc theo user_id). VPS đã cập nhật hết gói và reboot sau snapshot.
Desk 24/7 (2026-10-29): desk đã dừng từ 17:55 ngày 28 (mã 0xC000013A, nhiều khả năng cửa sổ console bị Windows Terminal mở thành tab rồi bị đóng); tác vụ chỉ khởi động lúc đăng nhập nên không tự lên lại. Sửa: `install_desk_task.ps1` đăng ký lại QuanTechCap_desk với watchdog mỗi 5 phút (MultipleInstances=IgnoreNew), RestartCount 999, không giới hạn thời gian; run_desk.ps1 có mutex một vòng chạy và không bật qc_desk.py thứ hai nếu bản cũ còn sống. Chế độ hiện tại (không admin): khởi động lúc đăng nhập, chạy qua `conhost --headless` (không cửa sổ). Đã kiểm: giết desk lúc 10:48:40, watchdog bật lại 10:51:01; giết riêng run_desk thì không sinh desk trùng. Chưa làm (cần Dương chạy script bằng quyền admin một lần): chế độ S4U khởi động cùng máy không cần đăng nhập, chưa kiểm chứng.
Nộp alpha qua web (2026-10-29): bộ khung `testversion/web/static/kit/` (AI_GUIDE.md, HUONG_DAN.md, qc_alpha_api.rs, alpha_template.rs, 2 alpha mẫu, reserved_names.txt, local_check.rs), tải ở trang "Nộp alpha" (cần đăng nhập). Web nhận mã nguồn `.rs` (<= 200 KB, tên phải có hậu tố `_<slug với _>`, giới hạn 30 lần/giờ, 3 bản chờ), giao cho desk rồi XÓA mã khỏi web. Desk: khu cách ly `<trader>/submissions/<id>_<tên>/` -> `qc_alpha_check.py` (kiểm tĩnh theo danh sách cho phép + biên dịch thử --emit=metadata trong khung engine thật, chỉ trả lỗi thuộc alpha) -> chờ duyệt (`qc_review.py list/show/approve/reject`) hoặc tự duyệt nếu `auto_approve: true` trong desk_config -> chép vào `<trader>/alpha/`. Smoke: tối đa 92 ngày, 3 symbol, được ưu tiên trước optimize đang chờ (KHÔNG chạy song song: Job Object RustQuantCPU50 của cpucap không nhận tiến trình thứ hai khi đã có run; sửa cần đổi cpucap.py của claude_traders). Desk không còn chờ mãi khi run không khởi động được (lỗi sau 2 phút, hoặc 20 giây sau khi tiến trình run chết). Đã kiểm: checker chặn 32/32 mẫu lách, 35/47 alpha cũ qua (12 bị chặn đúng: đọc CSV ngoài, static, > 200 KB); 2 alpha mẫu chạy smoke thật trên engine; kiểm thử đầu-cuối cục bộ 40/40 (D:\quantechcap-data-research\e2e\e2e_submit.py). Chưa kiểm trên trình duyệt thật.
Thư mục trader (2026-10-29): mọi trader ở D:\quantechcap-data-research	raders\<name>\ (duong_nguyen đã dời từ claude_traders, bản cũ giữ làm dự phòng).
Trader thứ hai (2026-10-29): duong-hoang (hậu tố alpha _duong_hoang), thư mục D:\quantechcap-data-research	raders\duong_hoang, auto_approve tắt. Bước 5 (data-is, qc_runner) Dương CHƯA đồng ý làm: alpha của trader vẫn chạy dưới tài khoản zicza và đọc được OS2; chặn duy nhất là checker + duyệt tay.
Báo lỗi vận hành cho trader (2026-10-29): web có luồng giám sát 30 giây/lần: bản nộp "đang kiểm tra" quá 3 phút -> lỗi "hãy nộp lại"; job đang chạy không có cập nhật 5 phút trong khi data-server online liên tục >= 2 phút -> lỗi "Chạy lại job này" (desk gửi tiếp cập nhật thì tự trả về đang chạy). Banner + ghi chú khi data-server offline (việc sẽ tự xử lý khi online lại); job chờ hiện số job đứng trước. Desk: chờ khi có run khác giữ giới hạn CPU (kể cả run ngoài web) và báo trader, thử khởi động lại tối đa 4 lần; khi khởi động lại thì nhận lại job dở (run còn sống -> theo dõi tiếp; đã xong -> gửi kết quả; đã chết -> báo lỗi); thông báo tiến độ tiếng Việt, cảnh báo khi 30 phút không có tiến độ; lỗi engine trích lý do từ log (không lộ đường dẫn), quá thời gian thì báo thu hẹp job. Nút "Chạy lại job này" cho job lỗi/hủy. Kiểm thử: D:\quantechcap-data-research\e2e\e2e_ops.py.
Khung bắt buộc và cảnh báo 0 lệnh (2026-10-29): alpha có thể khai báo `const REQUIRED_PERIOD: &str = "M5";` (một lần, giá trị M1..D1; checker từ chối sai dạng). Desk đọc và gửi kèm danh mục (alphas.meta_json); form chạy chọn sẵn khung đó, cảnh báo + hỏi lại nếu chọn khác; trang Alpha có cột "Khung". Job xong mà tổng 0 lệnh -> cảnh báo trên trang job và cột ghi chú (chỉ ra khung yêu cầu nếu job chạy sai khung); quá nửa biến thể 0 lệnh -> ghi chú nhẹ. Kiểm thử: e2e\e2e_period.py.
Mở rộng symbol (2026-10-31, Dương yêu cầu): web cho chạy 47 symbol có trong data-tickstory (trừ USDHKD, chỉ dùng quy đổi HKD): 29 FX (FX25 + NZDCAD, NZDCHF, NZDJPY, USDCNH), XAUUSD, XAGUSD, BRENTCMDUSD, LIGHTCMDUSD, 7 chỉ số (USA500IDXUSD, DEUIDXEUR, GBRIDXGBP, EUSIDXEUR, ESPIDXEUR, AUSIDXAUD, HKGIDXHKD), crypto (BTCUSD, ETHUSD, BTC/ETH/BNB/LTC/NEO USDT_BN). Bảng qc_common.SYMBOLS: nhóm, point value/lot (FX 100000 lấy từ form; XAU 100, XAG 5000, dầu 1000, chỉ số 1, HKG 100, crypto 1 - theo ini của Dương; desk ép point_value_map), ngày bắt đầu dữ liệu (job phải có dữ liệu trước todate), swap synthetic chỉ FX + XAUUSD. Chưa kiểm chứng: point value HKGIDXHKD = 100 (chỉ thấy trong 3 ini). Alpha dùng point_size kiểu FX sẽ sai trên symbol khác; AI_GUIDE đã dặn dùng % giá/ATR.
Hướng dẫn AI công khai (2026-11-06, Dương quyết): trang https://research.quantechcap.com/guide_ai (HTML dựng phía server, không cần JS, không cần đăng nhập) và /guide_ai.md (văn bản thuần cho AI) gộp toàn bộ static/kit/; phiên bản tự tính theo nội dung kit (ngày + mã 8 ký tự). Cập nhật bộ khung = sửa static/kit/ rồi deploy. Zip offline /kit/quantechcap_alpha_kit.zip cũng công khai (thêm bản gộp QUANTECHCAP_GUIDE_AI.md). Trang Nộp alpha bỏ thẻ bộ khung; menu có link Hướng dẫn AI; #/guide_ai chuyển sang /guide_ai. Đã kiểm: e2e_submit 44/44, production 200 cho cả 3 link, API vẫn 401, WebFetch (AI thật) đọc đúng phiên bản và nội dung. Hệ quả: API alpha, luật và tên dành riêng ai cũng xem được (không lộ alpha, dữ liệu hay đường dẫn data-server).
Quy tắc tài khoản trong engine (2026-11-07, Dương quyết, Dương cho agent sửa engine trực tiếp): engine rust-quant mặc định leverage 1:1000, margin call 100% (chặn lệnh mới khi free margin < 0 hoặc margin level < 100%), stop-out 50% kiểm mỗi tick (đóng lệnh lỗ lớn nhất trước, rồi đóng hết và dừng biến thể), margin tính theo giá hiện tại, crypto Binance *_BN miễn trừ. Alpha override qua trait account_leverage/margin_call_level/stopout_level; platform ép alpha_account_rules=stricter, form chỉ cho 1:1..1:1000. results.sqlite thêm bảng account_rules; web có nhãn STOP-OUT, biến thể stop-out không tính pass. Bản gốc và hướng dẫn hoàn tác: rust-quant\backtest-optimzie-rust-tool\backup_quantechcap_261107\CHANGES.md. Đã kiểm: tắt quy tắc = giống hệt engine cũ (job 98 và độc lập 4 symbol), thử từ chối lệnh, stop-out đơn/nhiều lệnh, portfolio có *_BN, alpha override allow/stricter, e2e 44/44 + 11/11 + 17/17. Rủi ro: các agent khác dùng engine chung bị đổi mặc định (xem CHANGES.md).
Tài khoản (2026-11-07, Dương yêu cầu): drtienduong@gmail.com đổi thành trader slug duong-tien (hậu tố alpha _duong_tien, thư mục D:\quantechcap-data-research\traders\duong_tien, auto_approve bật); tài khoản admin mới admin@quantechcap.com (is_admin=1, không có thư mục data-server, không dùng để backtest). Hiện có 5 tài khoản: duong-tien, duong-nguyen, duong-hoang, daiming (trader) và admin. Cờ is_admin chưa có chức năng riêng trên web. Mật khẩu ở ~/.quantechcap/vps_accounts.txt; DB sao lưu trước khi đổi: /opt/backup/qc-web-20261107-191447.sqlite trên VPS.
Thư mục rust-quant (2026-11-08): data-tickstory và data-swap ở lại ổ C (SSD); alpha-source, alpha-lab, report, smoke, viewer, backtest-optimzie-rust-tool chuyển sang D:\rust-quant\ (HDD), đường dẫn cũ C:\Users\zicza\Documents\rust-quant\<tên> là junction trỏ sang D nên mọi ini, script, agent không phải sửa. Bản cũ *__moved_20261108 (~15 GB) còn trên C, chờ xóa. Nhật ký chi tiết và cách hoàn tác: platform-journal.md.

Cập nhật 2026-12-08 (ổ C gần đầy): data-tickstory (678,8 GB, 55 file) chuyển sang E:\rust-quant\data-tickstory (NVMe), engine backtest-optimzie-rust-tool chuyển từ D sang E:\rust-quant\; cả hai đường dẫn cũ dưới C:\Users\zicza\Documents\rust-quant\ là junction trỏ sang E nên không sửa ini, script hay cấu hình nào. Thư mục dữ liệu trên E đã tắt kế thừa quyền, chỉ SYSTEM/Administrators/zicza đọc được (gốc ổ E mặc định mở cho mọi tài khoản đã đăng nhập). Đã kiểm: SHA256 khớp 55/55 file, smoke qua rq_run cho kết quả trùng lần chạy 23/11, desk chạy lại bình thường. data-swap, alpha-source, alpha-lab, report, smoke, viewer giữ nguyên chỗ cũ; code platform vẫn ở C. Bản lưu data-tickstory.OLD-moved-to-E-261208 trên C và bản engine .OLD trên D đã xóa cùng ngày sau khi Dương xác nhận (ổ C trống 695,7 GB); từ đây dữ liệu giá chỉ có một bản, trên E. Còn mở: thư mục engine trên E còn cho mọi tài khoản đã đăng nhập quyền sửa, phải siết khi làm tài khoản quyền thấp; chưa chạy job thật từ web và chưa có lần qc_data_update nào sau khi chuyển (lần tới 12/12).
OS1 (2026-11-08, Dương duyệt): tài khoản loại 1 (duong-nguyen, duong-hoang, daiming) chỉ chạy job tới 2024-01-01; loại 2 (duong-tien) tới 2026-01-01; không ai chạy OS2 qua web. Biến thể pass IS hiện ở trang Alpha pass IS, trader chọn để nộp chạy OS1 (mỗi biến thể một lần, chưa có hạn mức); desk tự kiểm lại pass IS từ report gốc và chạy đúng bản alpha + cấu hình đó, liền từ đầu IS tới 2026-01-01, tiêu chí giống rq_eval (đỉnh mới, DD OS1 <= DD IS, Sharpe OS1 > 0.7 x Sharpe IS); trader chỉ thấy phần OS1 ở trang Lịch sử OS1. Sổ ghi OS1: D:\quantechcap-data-research\os1_ledger.csv. Đặt loại tài khoản: qc_admin set-os1 EMAIL 0|1 trên web và os1_access trong desk_config.
Engine có phiên bản và report offline (2026-11-08): engine là repo git trong D:\rust-quant\backtest-optimzie-rust-tool (VERSION, CHANGELOG, RELEASE.md, tag engine-<bản>); mỗi results.sqlite ghi engine_info (version, sha, commit). Desk quét D:\rust-quant\report mỗi 10 phút và đưa report (Dương + agent) lên web cho tài khoản duong-tien dưới dạng job offline (chỉ bảng tóm tắt; lệnh/equity lấy từ máy bàn khi xem; OS2 và report thiếu todate bị loại, web kiểm lại). Lịch sử chạy có lọc nguồn Web/Offline; trang job hiện phiên bản engine. Lần nhập đầu: 253 report.
Hàng hóa (2026-11-09, Dương duyệt): thêm COPPERCMDUSD (Kim loại, 25000 lb/lot, từ 2012-03-02) và nhóm Nông sản COCOACMDUSD (10 tấn), COFFEECMDUSX (37500 lb), COTTONCMDUSX (50000 lb), OJUICECMDUSX (15000 lb), SUGARCMDUSD (50 tấn), dữ liệu từ cuối 2017; đã bỏ tick ask<bid và ngày 2012-03-01 sai thang giá của copper. Đuôi USX = giá bằng cent, engine 2026.11.09 tự quy đổi. Nông sản dùng ngưỡng IS 5,9 năm. Web có 54 symbol.
Hỏi AI (2026-11-09): trang Hỏi AI và nút Hỏi AI ở job/bản nộp; câu hỏi xếp hàng trên web (20 câu/24h/trader), desk gom ngữ cảnh chỉ của trader đó và gọi agent C:\Claude\agents\quantechcap_support_claude (claude -p không công cụ, không MCP, dưới quyền platform; không nhận mã alpha, chỉ sự kiện chẩn đoán). Nhật ký logs/qa.jsonl. Dùng hạn mức gói Claude của Dương.
Chạy tiếp run bị dừng (2026-11-11, Dương duyệt: lưu sau mỗi symbol, không chia lô biến thể): engine 2026.11.11 lưu kết quả từng symbol vào data/_checkpoint (chế độ từng symbol), `--continue` dùng lại symbol đã xong (vân tay alpha + ini + runner + helper). rq_run.py có `--continue-run <run_id>` (sửa trong claude_traders\_shared\tools, bản cũ: engine-dev
q_run.before_continue_20261111.py). Desk: khởi động lại thấy run đã chết, hoặc run bị giết khi desk đang chạy -> tự chạy tiếp vào đúng report cũ, tối đa 3 lần/job. Portfolio vẫn chạy lại từ đầu. Đã kiểm: kết quả chạy tiếp giống hệt chạy liền (metrics, daily, trades, account_rules); e2e_continue 19/19, e2e_ops 18/18 (tình huống E đổi sang tự chạy tiếp), e2e_submit 53/53. Chưa kiểm: tắt máy thật giữa job.
Xóa report và trang Quản trị (2026-11-13, Dương duyệt): tài khoản loại 2 xóa job của mình (Lịch sử chạy: chọn nhiều + "Xóa đã chọn"; trang job: "Xóa report này"); admin xóa và khôi phục job của mọi tài khoản. Xóa mềm: job ẩn khỏi web (cột jobs.deleted, sổ OS1 giữ nguyên), desk chuyển report vào <trader>\trash\, tự xóa hẳn sau 30 ngày (trash_days trong desk_config). Report offline chỉ ẩn, desk không nhập lại, không đụng file. Không xóa: job đang chờ/chạy, job OS1, job IS đã có biến thể chạy OS1. Trang Quản trị (chỉ is_admin): Tài khoản (tạo, đặt lại mật khẩu, khóa/mở, đổi loại web, so với cấu hình data-server do desk gửi khi đồng bộ alpha), Alpha, Bản nộp, Backtest (lọc, xóa, khôi phục, mở chi tiết và xem lệnh job của mọi tài khoản). Tài khoản admin trên bản thật: slug admin (drtienduong là loại 2, không phải admin). Lưu ý: đổi loại hoặc tạo tài khoản trên web không đổi desk_config; data-server vẫn quyết định khi chạy job. Đã kiểm: e2e_admin 48/48, submit 53/53, ops 18/18, import 15/15, os1 32/32, Edge headless các trang mới. Chưa kiểm: trình duyệt thật với tài khoản thật.
Engine 2026.11.16 (2026-11-16, Dương yêu cầu tăng tốc job Portfolio): job 450 (25 cặp, 4 biến thể) chỉ dùng ~1,8 lõi vì phần trộn tick của Portfolio chạy một luồng và xen kẽ với xử lý biến thể (giới hạn CPU 50% không phải chỗ nghẽn, giữ nguyên). Sửa: mỗi symbol một luồng đọc tick, một luồng trộn (heap, giữ thứ tự), xử lý biến thể chạy chồng với trộn lô sau. Đo: 6,3 -> 2,8 phút (25 cặp H1 2007-2010, 4 biến thể), 3,2 lõi. Kết quả giống hệt bản trước trên 3 cấu hình Portfolio. Chế độ từng symbol không đổi. Commit 889b369, tag engine-2026.11.16.
Trang kết quả job (2026-11-16, Dương yêu cầu): biểu đồ equity có lưới mốc đẹp trục tung, mốc năm/tháng trục hoành, đường balance, tô đoạn max drawdown (data-server tính đỉnh/đáy trên toàn bộ điểm, giữ hai điểm này khi lấy mẫu); khung "Alpha code" dưới Trades Preview với nút Show code; nút "Xóa report này" chuyển xuống dưới khung code; nút "Export HTML" cuối dòng tên run (file HTML tự chứa, bố cục theo Rust Quant Viewer offline, có ảnh equity, job, lưới tham số, mã alpha, Inputs/Tester/Metrics; không chứa đường dẫn data-server); link trực tiếp #/job/<job>/run/<run> + nút Sao chép link. THAY ĐỔI NGUYÊN TẮC (Dương quyết): trước đây web không gửi mã alpha; nay chủ job (và admin) xem được mã alpha ĐÚNG bản đã chạy (alpha.rs trong report) khi bấm Show code/Export. Web chỉ chuyển tiếp: mã bị xóa khỏi DB web ngay khi giao cho trình duyệt (hoặc sau 10 phút nếu không ai nhận), đường dẫn trong mã bị che, giới hạn 400 KB.
Giới hạn CPU theo loại tài khoản (2026-11-17, Dương quyết, thay quy tắc 50% cho mọi run): job của tài khoản loại 2 (os1_access trong desk_config) chạy hard cap 80% (desk_config cpu_cap_os1, mặc định 80); loại 1 và các agent khác giữ 50%. rq_run.py có --cpu-cap 50..80 (ghi cpu_cap vào trạng thái, chạy tiếp giữ mức cũ). Cùng một Job Object RustQuantCPU50: mức do run khởi động sau cùng đặt (một run nền của agent bắt đầu trong lúc job loại 2 chạy sẽ kéo cả nhóm về 50%). RAM hiện KHÔNG có giới hạn (Job Object chỉ giới hạn CPU). Đã kiểm: 24 tiến trình đốt CPU -> 55% (cap 50) và 84% (cap 80) toàn máy; e2e_os1 ghi cpu_cap 80 cho loại 2, 50 cho loại 1. Desk: rq_run thoát không in gì -> thử lại (trước đây báo 'từ chối chạy').
Engine 2026.11.18 (2026-11-18, yêu cầu của claude_zigzag cho trader duong-tien, Dương duyệt): AccountView.portfolio = &[SymbolExposure{symbol, buy/sell_positions, buy/sell_lots, floating_profit}] cho mọi symbol của tài khoản (Portfolio: mọi symbol của job; từng symbol với wants_account: 1 phần tử), trạng thái ngay trước lời gọi. Checker thêm SymbolExposure vào API công khai; kit qc_alpha_api.rs + AI_GUIDE (kèm đoạn tách tên FX/kim loại). Kết quả alpha cũ giống hệt 2026.11.16 (3 cấu hình); alpha kiểm tra assert mọi tick chạy xong 2 chế độ, cố ý sai thì lỗi. Commit engine ec13aae, tag engine-2026.11.18.
Engine 2026.12.09 (2026-12-09, Dương yêu cầu tăng tốc job Portfolio ít biến thể sau job 668, duyệt đề xuất rồi duyệt phát hành): job 668 (20 cặp FX, 2003-2026, 2 biến thể) chỉ dùng ~2,2 lõi, ước 140 phút; đĩa, RAM, hạn mức CPU không phải chỗ nghẽn. Đo bằng đồng hồ trong bản sao engine: 90,6% thời gian xử lý tick là quét lại cả danh mục (~15 lượt mỗi tick: lãi/lỗ nổi 7, margin 4, đếm/gom vị thế 4), alpha on_tick dưới 3%. Sửa: mỗi biến thể nhớ floating, margin, số lệnh, SymbolExposure theo từng symbol (px_*), chỉ tính lại symbol vừa có tick hoặc vừa đổi lệnh bằng chính các hàm cũ, tổng cộng theo đúng thứ tự cũ; API alpha không đổi. Đo: cấu hình job 668 năm 2019 327s -> 35-58s, eazz 25 cặp có stop-out 223 -> 96s, từng symbol không đổi. Đã kiểm: 6 cấu hình giống hệt 2026.11.18 (metrics, daily, trades, account_rules); QC_PX_VERIFY=1 (so từng bit với cách tính cũ ở mọi tick) không lệch qua 4,54 tỉ lượt trên cấu hình job 668 năm 2019 và 3,04 tỉ trên eazz 25 cặp; bản cố ý bỏ một bước cập nhật bị bắt ngay lệnh đầu; sau phát hành engine thật chạy lại 2 cấu hình portfolio giống hệt, engine_info 2026.12.09 / af57a18; checker biên dịch 3 alpha mẫu OK. Commit af57a18, tag engine-2026.12.09 (hoàn tác: git checkout engine-2026.11.18 -- src/runner_template.rs VERSION). Chưa kiểm: swap khác zero, nạp bù equity âm, chạy tiếp run portfolio bị dừng, job thật qua web/desk, cả giai đoạn 2003-2026 của job 668. Mỗi biến thể vẫn chạy một lõi. Phát hiện kèm (có từ trước, chưa sửa): engine gọi "python" theo PATH; Python 3.14 của venv và Python 3.11 của máy cộng số thực khác nhau nên số tổng hợp của job nhiều symbol chế độ từng symbol lệch ở chữ số thứ 15 tùy nơi khởi chạy (lệnh giống hệt).
Ngày bắt đầu mặc định (2026-11-21, Dương yêu cầu): form chạy job mặc định 0 = ngày đầu dữ liệu sớm nhất của các symbol đã chọn (thay 2010.01.01), tự đi theo khi đổi symbol cho tới khi trader gõ ngày cụ thể. Loại 2 (duong-tien) đã chạy được từ đầu dữ liệu (2003.05.05) tới 2026.01.01 từ 08/11, không đổi giới hạn; loại 1 giữ 2024.01.01; OS2 vẫn chặn ở web và desk. Đã kiểm: Edge headless (loại 2: 2003.05.05 -> 2026.01.01, chỉ BTCUSD -> 2017.05.07, gõ ngày giữ nguyên, gõ 0 quay về đầu dữ liệu; loại 1: -> 2024.01.01), API (loại 2 tới 2026.01.01 nhận, 2026.01.02 từ chối; loại 1 tới 2026 từ chối). Commit ce513f7, deploy healthy.
OS2 cho loại 2 (2026-11-21, Dương quyết, THAY ĐỔI NGUYÊN TẮC "OS2 không bao giờ lên web"): tài khoản loại 2 (hiện chỉ duong-tien) chạy job không giới hạn todate, kể cả OS2 và tới hết dữ liệu; report offline có OS2 hoặc không ghi todate được nhập lên web cho loại 2. Loại 1 giữ 2024.01.01, job OS1 và tiêu chí OS1 giữ 2024-2026. Mốc đặt ở limits.t2_end trong web_config/desk_config ("" = không giới hạn; đặt "2026.01.01" là khóa lại như cũ). rq_run.py (claude_traders\_shared\tools) có cờ --allow-os2, chỉ hiệu lực khi TRADER_DIR là thư mục trader có os1_access: true trong desk_config thật hoặc desk_config của e2e (đường dẫn cố định trong rq_run, không nhận qua biến môi trường); agent trader khác vẫn bị chặn. Bản cũ: engine-dev\rq_run.before_os2_20261121.py. Agent hỗ trợ (quantechcap_support_claude) được bàn OS2 với loại 2 (bản cũ SYSTEM_PROMPT.before_os2_20261121.md). Ngày cuối dữ liệu (đọc từ file tick 21/11): FX 2026-04-28; XAU, XAG, dầu, chỉ số 2026-10-02 (USA500 10-01); BTCUSD/ETHUSD 2026-10-03; BTCUSDT_BN 2026-09-30, các *_BN khác 2025-12-31; nông sản 2026-11-06; đồng 2026-11-09. Hệ quả: OS2 không còn là holdout mù cho alpha nào đã chạy OS2 trên web; nâng ai lên loại 2 là cho người đó thấy OS2. Đã kiểm: e2e_import 22/22 (4 report gồm OS2/không todate, loại 1 vẫn bị chặn ở desk và web, job thật 2026.02.01-2026.05.01 có 33 lệnh tới 2026-04-24, equity tới 2026-04-28), rq_run từ chối --allow-os2 cho thư mục loại 1, Edge headless form loại 2/loại 1.
Cập nhật dữ liệu tick hằng tuần (2026-11-22, Dương duyệt): datasync\qc_data_update.py nối tiếp rust-quant\data-tickstory từ Dukascopy (49 symbol) và Binance (*_BN), sinh tiếp USDHKD peg, kéo dài swap synthetic (FX theo lãi suất dòng cuối, XAU/chỉ số xấp xỉ). Chỉ ghi nối tiếp, kiểm chỗ nối từng tick, sổ ghi + tự khôi phục, --rollback. Task Scheduler QuanTechCap_data_update Chủ nhật 04:00; desk chờ khi đang ghi. Đã kiểm 10 symbol trùng từng byte trên bản sao. Rủi ro: Dukascopy chậm/503 làm lần chạy dừng sớm (tuần sau tải tiếp); Tickstory không dùng xuất dữ liệu nữa. Việc mở: đồng bộ symbol tùy chỉnh *_Tickstory trong MT5 (cần service MQL5).
Hardening VPS đã làm: chặn cổng 81 (admin NPM) và 9443 (Portainer) từ internet bằng DOCKER-USER trong /etc/ufw/after.rules, after6.rules (vào qua SSH tunnel); tắt SSH mật khẩu (kiểm phiên khóa mới OK); fail2ban sshd; unattended-upgrades vốn đã bật. Sao lưu cấu hình trước khi sửa: /opt/backup/pre-qc-20261028-1510.

Không bật cửa sổ khi chạy job (2026-12-02, Dương đồng ý sửa ngoài repo): rq_run.py (claude_traders\_shared\tools) thêm CREATE_NO_WINDOW cho engine CLI, tasklist, rq_eval; trước đó mỗi job mở một cửa sổ console chiếm chuột. Bản cũ: rq_run.py.bak-20261202-nowindow. Đã kiểm bằng 2 smoke detached + theo dõi EnumWindows (không cửa sổ mới), có đối chứng.

Chưa làm: cắt dữ liệu `data-is` (hiện `data_folder` trỏ thẳng vào `data-tickstory` đầy đủ), tài khoản Windows quyền thấp, cổng OS1, sao lưu, hạn mức và ledger.

Lưu ý bảo mật: token desk nằm dạng chữ thường trong `desk_config.json` và `web_config.json`. Cần đổi và quản lý riêng trước khi đưa lên VPS. Bật `secure_cookie` khi dùng HTTPS.

---

## 6. Tần suất máy bàn gọi lên web

Câu hỏi này Dương nêu trong hội thoại; theo code `qc_desk.py` hiện tại:
- Vòng chính (long-poll): khi rảnh, giữ kết nối tối đa 25 giây để nhận job tức thì. Khi đang chạy job, chỉ chờ 4 giây để vẫn phục vụ yêu cầu xem trang lệnh/equity và nhận job kế tiếp ngay khi xong.
- Tiến độ job: cập nhật khoảng 8 giây một lần.
- Danh mục alpha: quét mỗi 60 giây, chỉ gửi lên web khi có thay đổi, và gửi lại đầy đủ mỗi 10 lần quét.
- Mất kết nối: thử lại với thời gian chờ tăng dần, tối đa 30 giây.

---

## 7. Rủi ro và việc còn mở

Rủi ro chính:
1. **OS2 đọc được:** chốt chặn `todate` chỉ chống nhầm. Cách chắc duy nhất là worker chỉ thấy bộ dữ liệu đã cắt tại 2026-01-01 (`data-is`). `data-is` vẫn chứa OS1 thô, nên cổng OS1 chỉ là kiểm soát quy trình.
2. **Mã alpha lạ chạy trên máy bàn:** cần tài khoản quyền thấp cho khâu biên dịch và chạy (cần Administrator, chưa làm).
3. **Hàng đợi:** mỗi run nặng khoảng 2 giờ, nhiều trader phải xếp hàng. Chưa đo thông lượng.
4. **Sao lưu:** chưa có cho data (627 GB), báo cáo (14 GB), alpha.
5. **Dung lượng VPS 40 GB:** mỗi `results.sqlite` có thể trên 100 MB, nên chỉ giữ phần cần xem và xóa báo cáo cũ.
6. **Chi phí AI:** có `cost.csv` và lệnh `/cost`, cần gom và đặt hạn mức.
7. **Điều khoản:** chưa kiểm tra điều khoản dữ liệu (TickStory, broker), Anthropic, OVH, Cloudflare.

Việc cần Dương cung cấp hoặc quyết:
1. Dung lượng trống của máy bàn và ổ dùng cho cây `quantechcap`/`data-is`.
2. ~~Phạm vi symbol cho trader~~: đã chốt 31/10/2026, mở toàn bộ symbol trong data-tickstory (trừ USDHKD).
3. VPS: hệ điều hành và đã có SSH chưa.
4. TLS Cloudflare: DNS-only hay proxy.
5. Danh sách trader và slug.
6. Vị trí chính xác của `quytrinh.md` (chưa tìm thấy; Dương nói nằm ở thư mục Documents).

Chưa kiểm chứng: toàn bộ phần VPS, hành vi Cloudflare, công cụ cắt TICKBIN1 trên toàn bộ file (mới kiểm tra header và hai bản ghi của file EURUSD), viewer với SQLite đã cắt và nhiều thể hiện song song, phân quyền Windows, thông lượng nhiều trader.

---

## 8. Lộ trình

- Giai đoạn 0 (đang làm): bản thử web → desk với một trader (duong-nguyen), chạy cục bộ, chưa giấu OS2.
- Giai đoạn 1: cắt dữ liệu `data-is`. Điều kiện bắt buộc trước khi cho trader thật chạy backtest.
- Giai đoạn 2: tài khoản quyền thấp, hàng đợi, ledger; dời cây sang ổ riêng.
- Giai đoạn 3: dựng VPS (Caddy, đăng nhập, viewer, cổng nhận báo cáo), DNS research.quantechcap.com, thử với 1-2 trader.
- Giai đoạn 4: cổng OS1, agent tổng hợp, hạn mức, báo cáo chi phí, sao lưu; mở lên 5 trader.

Tiêu chí qua cửa mỗi giai đoạn: trader tự đi hết chu kỳ (ý tưởng → alpha → smoke → optimize IS → xem web) mà không cần Dương can thiệp, và kiểm thử chủ động xác nhận không có truy cập vượt quyền (alpha/agent không đọc được OS2, dữ liệu của trader khác, token).
