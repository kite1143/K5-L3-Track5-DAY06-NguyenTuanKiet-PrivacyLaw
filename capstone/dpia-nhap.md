# Capstone · Bản nháp DPIA · Nhóm NTK

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: Tải tệp đối tượng quảng cáo (`danh_sach_quang_cao`) hằng tháng từ kho phân tích lên nền tảng quảng cáo bên ngoài để chạy chiến dịch nhắm mục tiêu lại khách hàng · Bên kiểm soát: Công ty CaseCo · Bên xử lý, bên thứ ba: Nền tảng quảng cáo nước ngoài (`BEN_THU_BA`).

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| `app_dat_xe` | `kho_phan_tich` | `khach_id;email;lich_su_chuyen;vi_tri;phan_khuc` | VN | `CASECO` |
| `kho_phan_tich` | `danh_sach_quang_cao` | `email_bam;phan_khuc` | NUOC_NGOAI | `BEN_THU_BA` |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Chạy quảng cáo nhắm mục tiêu theo phân khúc khách hàng | `DONG_Y` (Luật 91/2025/QH15, Điều 9 — bắt buộc có đồng ý riêng cho tiếp thị/chia sẻ đối tác, không mặc định) | `email_bam;phan_khuc` |
| Phân tích hành vi chuyến đi nội bộ để phân khúc | `THOA_THUAN` (Điều 19.1.d) hoặc `DONG_Y` (Điều 9) tùy mức độ cá nhân hóa | `khach_id;lich_su_chuyen;phan_khuc` |

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: Không được đưa `vi_tri` (tọa độ nhạy cảm), `ho_ten` hay `so_dien_thoai` vào tệp tải lên; chỉ khách hàng đã chủ động bật đồng ý tiếp thị mới được đưa vào tệp.
- Cách ít xâm phạm hơn đã cân nhắc: Chạy quảng cáo theo ngữ cảnh (contextual ads) hoặc gửi ưu đãi ngay trong app CaseCo thay vì đẩy `email_bam` ra nền tảng quảng cáo nước ngoài.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---|---|---|---|---|
| Đẩy nhầm `email_bam` của khách chưa đồng ý hoặc đã rút đồng ý tiếp thị (`SAI_MUC_DICH`) | 3 | 2 | Lọc tự động theo cờ đồng ý hợp lệ trước mỗi đợt xuất; đồng bộ danh sách rút đồng ý trong hạn 20 ngày theo Nghị định 356, Điều 5 | Trưởng Marketing | 2 (1×2) |
| Chuyển dữ liệu cá nhân (email băm vẫn là dữ liệu giả danh, chưa ẩn danh) ra nước ngoài chưa có hồ sơ (`CHUYEN_NUOC_NGOAI`) | 3 | 3 | Lập hồ sơ đánh giá tác động chuyển dữ liệu ra nước ngoài (Mẫu 09) gửi A05 trong 60 ngày (Luật 91, Điều 20) | Chủ tịch hội đồng dữ liệu | 2 (1×2) |
| Nền tảng quảng cáo đối chiếu chéo `email_bam` để lập hồ sơ hành vi ngoài mục đích CaseCo (`LO_LOT`) | 2 | 3 | Ký điều khoản giới hạn sử dụng với đối tác, chỉ dùng muối băm riêng nếu nền tảng hỗ trợ và xóa tệp đối tượng sau khi kết thúc chiến dịch | Chủ tịch hội đồng dữ liệu | 3 (1×3) |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **Chấp nhận có điều kiện** — chỉ được tải tệp cho nhóm khách hàng đã có đồng ý riêng hợp lệ cho quảng cáo đối tác, đã hoàn tất hồ sơ chuyển dữ liệu ra nước ngoài gửi A05 và có cơ chế gỡ bỏ ngay khi khách rút đồng ý.
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? Có — khớp RACI Ngày 2 (`Chủ tịch hội đồng dữ liệu` là `A` cho chia sẻ dữ liệu ra bên ngoài, `Trưởng Marketing` là bên chủ trì chiến dịch, `DPO` là `C`, `Data Engineering` là custodian); phân loại `email_bam` (lớp `MAT`, dữ liệu giả danh) khớp Ngày 5.
- Người ký: Chủ tịch hội đồng dữ liệu (Owner chia sẻ dữ liệu đối tác) · DPO CaseCo · Ngày 2026-12-07.
