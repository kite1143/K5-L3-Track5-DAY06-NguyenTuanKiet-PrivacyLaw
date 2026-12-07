# Lab 6 · Ghi kết quả · Nhóm NguyenTuanKiet

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H7), và kết luận sau khi chữa: H7 (dùng số chuyến đã gộp theo quận để điều phối xe) — kết luận `DUOC` (`LUAT_KHAC`) vì dữ liệu đã tổng hợp/ẩn danh, không còn định danh từng cá nhân.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 (`DUOC`, dùng vị trí đón/trả để ghép tài xế và tính cước theo `THOA_THUAN`) so với H5 (`KHONG`, bán lịch sử chuyến cho công ty bảo hiểm — `KHONG_CO`).
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: Màn hình **B** là duy nhất hợp lệ; màn hình **C** hỏng điều kiện **`tu_nguyen`** vì bấm "Để sau" thì tắt nhận chuyến, tài xế không nhận được cuốc nào.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý (hoàn thành 04/12 đúng hạn 30 ngày vì có bên ngoài, nhưng phản hồi 12/11 trễ 3 ngày so với hạn 09/11) |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý (chỉ xử lý nội bộ tại `tap_huan_luyen_goi_y` nên hạn 15 ngày; cần hoàn thành trước 12/12) |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý (đã quá hạn phản hồi 2 ngày làm việc là 07/12; cần phản hồi ngay và gỡ khỏi `cong_cu_sms`, `danh_sach_quang_cao` trước 23/12) |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý (đã phản hồi đúng hạn 01/12; cần xóa ở 9 hệ thống và giữ lại `he_thong_ke_toan` trước 30/12) |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac` (một nhân viên xuất file Excel từ `kho_phan_tich` gửi cho đối tác bảo hiểm tháng 9/2026).
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: `he_thong_ke_toan` phải giữ lại hóa đơn điện tử và chứng từ thanh toán theo quy định lưu trữ chứng từ kế toán (Luật Kế toán 88/2015/QH13, Điều 41), nhưng phải ngừng dùng dữ liệu này cho mọi mục đích khác; 9 nơi còn lại (kể cả `sao_luu` và `file_excel_doi_tac`) phải xóa.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: `tuoi: {"khoang": 10}`, `quan: "giu"`, `gioi_tinh: "giu"` → 4 nhóm, **k = 3**, **l = 1**, bỏ 0 dòng (0.0%), kết quả `ĐẠT`.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: Nhóm **`30–39 · Quận 3 · Nữ`** vẫn lộ vì cả 3 người trong nhóm đều có cùng điểm đến nhạy cảm là **`Bệnh viện Ung bướu`** (l = 1, tấn công đồng nhất / homogeneity attack: chỉ cần biết ai đó là nữ 30–39 tuổi ở Quận 3 trong bảng là biết chắc họ đi Bệnh viện Ung bướu).
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: Không làm phần mở rộng.

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 3 chặng (API FaceCheck Singapore, sao lưu đám mây Singapore, SDK bên thứ ba chưa rõ nơi lưu) · số trường thu thừa: 2 (`danh_ba_dien_thoai`, `danh_sach_ung_dung`).
- Rủi ro còn lại cao nhất sau biện pháp: 3 (`1 × 3`, rủi ro R1) · kết luận trong `dpia.md`: `CHAP_NHAN_CO_DIEU_KIEN`.
- Câu hỏi nhóm muốn gửi Pháp chế: (1) Mẫu biểu thông báo vi phạm dữ liệu cá nhân hiện hành theo Nghị định 356/2025/NĐ-CP và thời hạn lưu hồ sơ vi phạm cụ thể là bao lâu? (2) Điều khoản thỏa thuận hợp tác tài xế cần bổ sung nội dung gì để áp dụng SafeScore theo Điều 19.1.d mà không cần dựa vào sự đồng ý bị ép buộc?

**Kết luận:** Hoàn thành đủ 3 chu trình và DPIA 6 bước cho FaceCheck & SafeScore với kết luận `CHAP_NHAN_CO_DIEU_KIEN`; mọi bài làm đã kiểm tra qua bộ script của lab (có sử dụng trợ lý AI để rà soát cấu trúc và tổng hợp, nhóm đã tự đối chiếu lại với Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP).
