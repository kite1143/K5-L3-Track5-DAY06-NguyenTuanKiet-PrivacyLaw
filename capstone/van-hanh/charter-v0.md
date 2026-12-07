# Charter quản trị dữ liệu CaseCo · v0 · Nhóm NTK

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép từ fork Ngày 2 (`ngay-02/lab-hoi-dong.md`). Ngày 12 rà lại.

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C |  | R |  | C |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I |  | A | C | R |  | C |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | C | R | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | C | R | C | I |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C |  |  |  | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering (custodian).

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu; steward giữ nội dung hằng ngày, Data Engineering vận hành công cụ. Đây là phân vai đề xuất, cần khớp RACI Ngày 2 trước duyệt.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): ngày 2026-12-02, baseline đầu buổi là owner 0/11, mô tả đã duyệt 0/11, dữ liệu cá nhân 3/11, đủ cả ba 0/11 (0%); sau khi hoàn tất phần nhóm Ngày 3 đạt owner 11/11, mô tả đã duyệt 11/11, dữ liệu cá nhân 11/11, đủ cả ba 11/11 (100%). Đo bằng `labkit` tại repo nhóm.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến 2027-03-02, đủ cả ba 11/11 bộ dữ liệu trong phạm vi lab; 100% mô tả trong 11 dòng được steward đối chiếu schema và owner xác nhận, ghi ngày và bằng chứng duyệt. Kiểm lại toàn bộ 11 dòng mỗi tháng, mục tiêu 0 mô tả sai đơn vị, sai kỳ hoặc sai nguồn.
- Quy tắc mô tả do AI viết: luôn gắn [AI, chưa duyệt]; không tính vào độ phủ đã duyệt. Steward đối chiếu schema, SQL và ngoại lệ, owner chấp thuận trước khi bỏ nhãn; lưu dấu duyệt trong commit hoặc issue. Không đưa giá trị dữ liệu cá nhân vào prompt; AI chỉ đề xuất vai trò, người có trách nhiệm quyết định.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): steward soạn bản nháp; owner và bên dùng phản biện; thuật ngữ dùng một khối do trưởng khối ký, dùng nhiều khối do Chủ tịch hội đồng dữ liệu ký. Trạng thái: nháp → chờ duyệt → đã duyệt → ngừng dùng. Lưu sự kiện, cửa sổ thời gian, nguồn, ngoại lệ, phiên bản, ngày hiệu lực và người ký; thay đổi làm đổi số phải báo bên dùng trước 14 ngày, giữ lịch sử phiên bản.
- Nhịp rà lại catalog và glossary: rà hằng tuần trong lab, sau đó mỗi tháng; rà ngay khi schema, đơn vị, logic SQL hoặc owner đổi. Steward mở đợt rà; owner xác nhận kết quả và Data Engineering cập nhật công cụ. Trước mỗi lần nộp chạy labkit đúng mốc.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: điền chữ cho đủ ô, tự bỏ nhãn AI hoặc bỏ dòng khó khỏi mẫu để tăng tỷ lệ. Giữ mẫu số 11, kiểm bằng chứng duyệt và đối chiếu toàn bộ dòng với nguồn; báo riêng độ phủ, số nháp AI và số sai ngữ nghĩa. Labkit kiểm hình thức; owner chịu trách nhiệm chất lượng nội dung.

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Trưởng khối Tài chính (chủ trì chỉ số doanh thu và thanh toán) phối hợp Trưởng khối Vận hành (dữ liệu chuyến đi).
- CDE trọng yếu và số quy tắc của mỗi CDE: `chuyen_di.gia_cuoc_vnd` (3 quy tắc: DQ-R01, DQ-R02, DQ-R10), `chuyen_di.trang_thai` (2 quy tắc: DQ-R03, DQ-R04), `chuyen_di.tai_xe_id` (2 quy tắc: DQ-R05, DQ-R06), cùng các CDE bổ sung `chuyen_di.kenh` (DQ-R07), `thanh_toan.don_vi` (DQ-R08), `thanh_toan.so_tien` (DQ-R09), `chuyen_di.ghi_nhan_luc` (DQ-R11), `chuyen_di.chuyen_id` (DQ-R12) tại [quy-tac-cde.md](fork Ngày 4: capstone/chat-luong/quy-tac-cde.md).
- Mức sự cố 1/2/3 và SLA khoanh vùng: Mức 1 (chạm doanh thu, trả tiền tài xế, mô hình ML) SLA 24 giờ; Mức 2 (báo cáo nội bộ/nhóm dùng) SLA 72 giờ; Mức 3 (chưa chạm quyết định) SLA 240 giờ theo [sla.csv](fork Ngày 4: capstone/chat-luong/sla.csv).
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: Chặn pipeline với lỗi chắc chắn làm hỏng phép cộng/lọc (`DQ-R02` giá âm, `DQ-R03` trạng thái sai, `DQ-R07` kênh sai, `DQ-R08` đơn vị khác `VND`); cách ly bản ghi thiếu khóa/giá (`DQ-R01`, `DQ-R05`, `DQ-R12`); chỉ cảnh báo với quy tắc cần nghiệp vụ đối chiếu hoặc theo dõi SLA (`DQ-R04`, `DQ-R06`, `DQ-R09`, `DQ-R10`, `DQ-R11`) để tránh báo động giả chặn nhầm dữ liệu hợp lệ.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: Xem [lineage-cot.md](fork Ngày 4: capstone/chat-luong/lineage-cot.md). Thay đổi nguy hiểm nhất là đối tác đổi `thanh_toan.don_vi` sang `nghin_VND` (làm sai 1.000 lần `doanh_thu_theo_kenh.doanh_thu_vnd` dù kiểu `INTEGER` không đổi) và ứng dụng đổi chuỗi `trang_thai` làm rớt dòng ở `WHERE` và `CASE WHEN`.
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: Tối thiểu 14 ngày làm việc trước khi thay đổi, quy định tại [hop-dong-chat-luong.md](fork Ngày 4: capstone/chat-luong/hop-dong-chat-luong.md).
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): Mức 1 (ngăn tại ingest) chặn `don_vi <> 'VND'` trước khi vào kho; Mức 10 (sửa trong pipeline) phát hiện ở scorecard sáng, xử lý sự cố `DQ-1` và chạy lại tổng hợp doanh thu tuần; Mức 100 (hậu quả) để lọt số liệu thiếu 1.000 lần của HK02 khiến Tài chính chốt sai sổ và Marketing chia lại ngân sách sai.
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): Trợ lý chỉ nháp thẻ quy tắc (gắn `[đề xuất, cần owner duyệt]`) và nhật ký sự cố từ dữ kiện có thật; nhóm và Owner nghiệp vụ duyệt ngưỡng, xác nhận nguyên nhân gốc và lưu vào repo chính thức.
- Nhịp rà quy tắc và ngưỡng: Rà hằng tuần trên scorecard sau khi chạy pipeline thứ Hai, và rà lại định kỳ mỗi quý hoặc khi có thay đổi hợp đồng dữ liệu với đối tác.

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): CONG_KHAI: lưu và truyền bình thường, chia sẻ tự do, dán vào AI được. NOI_BO: lưu trên hệ thống công ty, truyền qua kênh nội bộ, chỉ chia sẻ trong công ty, chỉ dán vào công cụ AI doanh nghiệp đã duyệt. MAT: mã hóa khi lưu và truyền, chia sẻ theo vai trò trong ma trận, chỉ dán bản đã che. HAN_CHE: mã hóa mức trường, truy cập cần ticket và trong ca, không chia sẻ ra ngoài công ty, không dán vào AI.
- Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): Dữ liệu cá nhân cơ bản xếp MAT; dữ liệu nhạy cảm theo Nghị định 356/2025/NĐ-CP xếp HAN_CHE (riêng `thanh_toan.so_the_token` xếp MAT vì đã giả danh bằng token); dữ liệu không phải cá nhân xếp NOI_BO hoặc CONG_KHAI. Dữ liệu quan trọng và cốt lõi theo Luật Dữ liệu 60/2024/QH15 chưa xác định cho CaseCo, nhóm gửi câu hỏi cho Pháp chế.
- Ai duyệt phân loại một trường mới, và trong bao lâu: Owner nghiệp vụ đề xuất, DPO duyệt trong 5 ngày làm việc; trong lúc chờ, trường mới mặc định xếp HAN_CHE.
- Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: Kết hợp. RBAC theo 4 vai trò, ABAC theo điều kiện `co_ticket` và `trong_ca`; ví dụ tổng đài viên chỉ xem lớp MAT ở dạng che khi có ticket và trong ca. Xem [ma-tran-truy-cap.csv](../../ngay-05/ma-tran-truy-cap.csv).
- Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: Owner nghiệp vụ cùng DPO duyệt từng yêu cầu; rà toàn bộ quyền mỗi quý và khi có người đổi vai trò.
- Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: CONG_KHAI: không cần. NOI_BO: mã hóa khi lưu, hiển thị đầy đủ cho vai trò được phép, phân tích bản đầy đủ hoặc gộp. MAT: mã hóa, che động khi hiển thị, token hóa khi đưa sang phân tích. HAN_CHE: mã hóa mức trường, không hiển thị mặc định, chỉ đưa sang phân tích dạng gộp hoặc ẩn danh.
- Khóa token và khóa mã hóa do ai giữ, ở đâu: Khóa token do Trưởng khối Vận hành giữ trong kho bí mật, ngoài repo và ngoài bản giao cho người phân tích (biến môi trường `CASECO_KHOA_TOKEN`). Khóa mã hóa do Data Engineering (custodian) quản lý trong hệ thống quản lý khóa, Owner phê duyệt việc dùng; người nhận dữ liệu không giữ khóa.
- Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: Owner nghiệp vụ ký lệnh xóa, Data Engineering chỉ chạy lệnh; biên bản và log xóa lưu ở kho nhật ký do Pháp chế quản lý, tách khỏi dữ liệu bị xóa; chỉ Trưởng ban Pháp chế đặt và gỡ lệnh giữ pháp lý. Xem [lich-luu-giu.csv](../../ngay-05/lich-luu-giu.csv).
- Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: Ảnh thẻ căn cước và ảnh khuôn mặt tài xế giữ tối đa bao lâu, thuộc Điều 3 hay Điều 4 Nghị định 356/2025/NĐ-CP; và số điều chính xác của Nghị định 158/2024/NĐ-CP, Thông tư 71/2024/TT-BCA về thời hạn lưu hợp đồng điện tử, dữ liệu GSHT và hình ảnh người lái xe.

## Bảo vệ dữ liệu cá nhân

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): (1) Ghép tài xế và tính cước từ vị trí đón/trả: `THOA_THUAN` (Điều 19.1.d); (2) Gửi SMS khuyến mãi và chạy tệp đối tượng quảng cáo: `DONG_Y` riêng cho từng mục đích (Điều 9); (3) Lưu hóa đơn/chứng từ kế toán và cung cấp hành trình theo văn bản cơ quan điều tra: `LUAT_KHAC` / `CO_QUAN_NHA_NUOC` (Điều 19.1.c, 19.1.đ).
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): Ô chọn chưa tick sẵn cho từng mục đích riêng, nêu rõ loại dữ liệu, thời hạn và bên nhận; lưu nhật ký thời điểm và phiên bản nội dung đồng ý; cho phép tắt/rút lại ngay trong Cài đặt ứng dụng dễ như lúc bật và ngừng xử lý trong ngày.
- Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: Nhận qua app, email và tổng đài; xác minh danh tính chủ tài khoản; Trưởng khối Vận hành (hoặc Owner hệ thống liên quan) phối hợp DPO chịu hạn theo Nghị định 356/2025/NĐ-CP Điều 5 (phản hồi trong 2 ngày làm việc; thực hiện 10–20 ngày nội bộ hoặc 15–30 ngày nếu có bên ngoài), soát đủ cả bản sao phát hiện từ lineage. Xem [ban-do-muc-dich.csv](../../ngay-06/ban-do-muc-dich.csv).
- Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: (1) `app_tai_xe` → API FaceCheck Pte. Ltd. (Singapore); (2) `kho_tai_xe` và `app_dat_xe` → sao lưu đám mây vùng Singapore; (3) `kho_phan_tich` → `danh_sach_quang_cao` (nền tảng quảng cáo nước ngoài); (4) SDK phân tích bên thứ ba chưa rõ nơi lưu. Tình trạng: chưa nộp hồ sơ — bắt buộc lập hồ sơ đánh giá tác động chuyển dữ liệu ra nước ngoài (Mẫu 09, Nghị định 356 Điều 18) gửi Cục A05 (Bộ Công an) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91 Điều 20).
- DPIA đã làm, kết luận, rủi ro còn lại và người ký: Đã hoàn thành DPIA cho FaceCheck & SafeScore với kết luận `CHAP_NHAN_CO_DIEU_KIEN`, rủi ro còn lại cao nhất điểm 3 (`1 × 3`, lộ ảnh khuôn mặt/CCCD tại nhà cung cấp), người ký là Giám đốc vận hành và DPO CaseCo ([dpia.md](../../ngay-06/dpia.md)); đồng thời đã lập bản nháp DPIA cho tệp đối tượng quảng cáo tại [dpia-nhap.md](../dpia-nhap.md).
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): Áp dụng khái quát hóa đạt tối thiểu `k ≥ 3` cho bảng công bố nhỏ (`tuoi` khoảng 10 năm) và kiểm tra `l-đa dạng` để chặn tấn công đồng nhất; với tập công bố lớn hướng tới `k ≥ 5`, `l ≥ 2`, bỏ tối đa 5% số dòng. Xem [khai-quat.json](../../ngay-06/khai-quat.json).
- Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: Nhân sự bảo vệ dữ liệu cá nhân (DPO) của CaseCo là đầu mối tiếp nhận báo cáo sự cố, phối hợp Trưởng ban Pháp chế và Owner nghiệp vụ thông báo cho chủ thể dữ liệu bị ảnh hưởng và Cục A05 (Bộ Công an) trong vòng 72 giờ kể từ khi phát hiện vi phạm (Nghị định 356/2025/NĐ-CP, Điều 28–29).
