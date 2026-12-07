# Lab 6 · Ghi kết quả · Nhóm …

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H…), và kết luận sau khi chữa: …
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): …
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: …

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

- Số chặng ra nước ngoài máy tìm được: … · số trường thu thừa: …
- Rủi ro còn lại cao nhất sau biện pháp: … · kết luận trong `dpia.md`: …
- Câu hỏi nhóm muốn gửi Pháp chế: …

**Kết luận:** …
