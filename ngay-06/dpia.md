# DPIA · FaceCheck và SafeScore · Nhóm NguyenTuanKiet

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck xác thực khuôn mặt tài xế đầu mỗi ca để chống cho mượn tài khoản; SafeScore thu thập GPS, tốc độ và gia tốc để chấm điểm an toàn lái xe hằng tuần, xếp mức ưu tiên nhận chuyến và xét thưởng/kỷ luật. Áp dụng cho toàn bộ tài xế CaseCo, dự kiến triển khai sau Quý 3/2026.
- Bên kiểm soát dữ liệu: Công ty CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (Singapore), nhà cung cấp dịch vụ đám mây sao lưu (vùng Singapore) và nhà cung cấp SDK phân tích bên thứ ba.
- Số tài xế bị ảnh hưởng (ước lượng): Toàn bộ tài xế đang hoạt động trên nền tảng CaseCo (ước lượng vài nghìn đến hàng chục nghìn tài xế).

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: `anh_cccd` (ảnh giấy tờ tùy thân), `anh_khuon_mat` và `vector_khuon_mat` (dữ liệu sinh trắc học đặc trưng không thể thay đổi), `toa_do_gps` (vị trí cá nhân xác định qua dịch vụ định vị), `danh_sach_ung_dung` (dữ liệu theo dõi hành vi trên không gian mạng).

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: Không cần quét đầu mọi ca vì quý 3/2026 chỉ có 41 vụ cho mượn tài khoản; phương án ít xâm phạm hơn là chỉ yêu cầu quét ngẫu nhiên định kỳ hoặc khi hệ thống phát hiện dấu hiệu bất thường (đổi thiết bị, đăng nhập khác vùng, khiếu nại hành khách).
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: Không cần gửi `anh_cccd` lặp lại mỗi ca; chỉ cần tạo `vector_khuon_mat` mẫu một lần lúc xác minh ban đầu (hoặc đối chiếu cục bộ trên thiết bị / máy chủ tại Việt Nam) rồi không gửi lại ảnh giấy tờ tùy thân.
- GPS mỗi giây kể cả lúc không chở khách có cần không: Không cần thiết và quá xâm phạm đời tư khi tài xế đang nghỉ hoặc di chuyển cá nhân; chỉ nên ghi GPS/tốc độ/gia tốc khi tài xế đang trong chuyến chở khách (hoặc tần suất thấp hơn) và xử lý sơ bộ trên thiết bị.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: Hai trường thu thừa là `danh_ba_dien_thoai` và `danh_sach_ung_dung` do SDK phân tích bật mặc định; buộc tắt ngay cấu hình thu thập hai trường này (hoặc gỡ bỏ SDK) và xóa dữ liệu đã lỡ thu trước khi phát hành.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: Từ chối dứt khoát và đàm phán xóa bỏ điều khoản này khỏi hợp đồng (nếu FaceCheck không đồng ý thì đổi nhà cung cấp), vì đây là mục đích thứ cấp không có cơ sở pháp lý.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) `app_tai_xe` → `api_facecheck_sg` (gửi `anh_khuon_mat`, `anh_cccd` sang Singapore); (2) `kho_tai_xe` → `sao_luu_dam_may_sg` (sao lưu hằng đêm toàn bộ kho tài xế sang vùng Singapore); (3) `app_tai_xe` → `sdk_phan_tich_ben_thu_ba` (chưa rõ nơi đặt máy chủ, cần xác minh và tắt thu thừa).
- Hồ sơ cần lập, gửi ai, hạn bao lâu: Lập hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, kèm Mẫu 01a/01b theo Nghị định 356/2025/NĐ-CP, Điều 18) và gửi cơ quan chuyên trách bảo vệ dữ liệu cá nhân thuộc Bộ Công an (Cục A05) trong thời hạn 60 ngày kể từ ngày đầu tiên chuyển dữ liệu (Luật 91/2025/QH15, Điều 20).

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: Mục đích xử lý, danh sách dữ liệu thu thập (kể cả dữ liệu nhạy cảm), bên nhận và nơi đặt máy chủ (Singapore), thời hạn lưu trữ, tác động của điểm an toàn và cách thức thực hiện quyền khiếu nại/xóa/phản đối.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: Khiếu nại trực tiếp trên app tài xế hoặc tổng đài hỗ trợ tài xế; bộ phận Vận hành tài xế (con người) bắt buộc xem xét và phản hồi trong vòng 24 giờ (mở khóa tạm thời trong 15 phút nếu lỗi nhận diện).
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: Xóa `anh_khuon_mat` trong vòng 24 giờ sau xác thực; giữ `vector_khuon_mat` trong thời gian hợp tác và xóa ngay khi tài xế nghỉ việc; xóa `toa_do_gps` thô sau 30 ngày (chỉ giữ điểm tổng hợp). Hết hạn phải xóa vĩnh viễn ở cả kho chính và bản sao lưu.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: Thực hiện trực tiếp trong mục Cài đặt trên app hoặc gửi yêu cầu qua tổng đài/email; CaseCo phải phản hồi trong 2 ngày làm việc và thực hiện trong 15 ngày (20 ngày nếu có bên xử lý/bên thứ ba cùng thực hiện) theo Nghị định 356/2025/NĐ-CP, Điều 5, đồng thời thông báo ngay cho FaceCheck Pte. Ltd. để chấm dứt xử lý/xóa dữ liệu liên quan.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): Báo cho tài xế bị ảnh hưởng và cơ quan chuyên trách Bộ Công an (A05) chậm nhất trong 72 giờ kể từ khi phát hiện vi phạm (Nghị định 356/2025/NĐ-CP, Điều 28–29); lưu hồ sơ vi phạm theo đúng thời hạn quy định pháp luật (cần xác nhận cụ thể với Pháp chế về mẫu biểu thông báo mới nhất); hợp đồng buộc FaceCheck thông báo ngay cho CaseCo (trong vòng 24 giờ) khi phát hiện sự cố.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): (1) Tắt ngay thu thập `danh_ba_dien_thoai` và `danh_sach_ung_dung` trên SDK bên thứ ba; (2) Xóa điều khoản FaceCheck dùng ảnh huấn luyện mô hình và buộc xóa ảnh gốc sau 24 giờ; (3) Chỉ thu GPS/tốc độ/gia tốc khi đang chở khách và bỏ cơ chế khóa tài khoản/hạ ưu tiên hoàn toàn tự động; (4) Hoàn tất hồ sơ đánh giá tác động chuyển dữ liệu ra nước ngoài gửi A05 và chuyển sao lưu về Việt Nam; (5) Bổ sung minh bạch vào thỏa thuận hợp tác tài xế trước khi bật.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: Điểm 3 (`1 × 3`, rủi ro R1: lộ ảnh khuôn mặt/CCCD tại nhà cung cấp). Mức này chấp nhận được với điều kiện kiểm soát chặt bằng hợp đồng xử lý dữ liệu, mã hóa và xóa ảnh sau 24 giờ để giảm khả năng xảy ra xuống mức thấp nhất.
- Người ký (owner nghiệp vụ): Giám đốc vận hành · Nhân sự bảo vệ dữ liệu: Cán bộ bảo vệ dữ liệu (DPO) CaseCo · Ngày: 2026-12-07
