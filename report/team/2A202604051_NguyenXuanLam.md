# Báo cáo cá nhân · Day 28

- MSSV: `2A202604051`
- Họ và tên: Nguyễn Xuân Lam
- Mã nhóm và vai trò: `ABCXYZ` · `P1 · Trưởng đánh giá`

## Việc đã thực hiện

- **T2 · Tái lập số liệu** ([metrics_repro.md](../../ket-qua/metrics_repro.md)): chạy `python -m evalkit --metrics all` cho v1 và v2, gộp 5 sequence và theo từng sequence. Cả 8 số gộp khớp đúng số đội mô hình công bố: recall v1 83,4% (5683/6816), v2 79,8% (5438/6816), precision 96,8% / 95,9%, IDSW 49 / 94, Frag 207 / 225. Làm thêm hai phép thử độ nhạy, mỗi lần đổi một yếu tố: `--iou 0.5` và `--consecutive-idsw`.
- **T3 · Cắt lát và phân tích theo thời gian** ([slices.md](../../ket-qua/slices.md)): cắt recall v1/v2 theo khoảng cách, class, số điểm LiDAR, vị trí trong sequence và khoảng cách tới khoảng đứt dữ liệu; mỗi ô ghi tử số / mẫu số. Thêm lát tự chọn tách riêng class 5.
- **T4 · Phân loại 10 episode** theo [phan_cong_40.md](../../phan_cong_40.md): gán 8 LBL và 2 MDL, mỗi bằng chứng có số đo của chính episode (số điểm LiDAR, khoảng cách, v1 có khớp không, gần khoảng đứt không, nhãn có nhảy kích thước/hướng không). Gửi tệp cho trưởng phân loại qua kênh nội bộ để gộp vào `triage.json`.
- **Phản biện chéo 5 episode của P2:** <!-- bổ sung sau khi làm: số ca đồng ý / không đồng ý và lý do tổng hợp -->

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** suy giảm recall của v2 gần như chỉ đến từ class 5. Recall class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522); class 5 chiếm 210 trong 245 hộp v2 đánh mất (86%) dù chỉ là 7,7% số hộp nhãn. Bỏ class 5 ra thì recall v1 và v2 là 83,3% (5242/6294) và 82,7% (5207/6294), chỉ chênh 0,6 điểm %.

**Cách kiểm:**
- Tổng 5 dòng theo sequence bằng đúng dòng gộp, xác nhận gộp bằng cách cộng tử số và mẫu số.
- So từng hộp nhãn giữa hai bản trên cùng `labels.csv`: không có hộp nào v2 khớp mà v1 không khớp, nên toàn bộ chênh lệch là 245 hộp v2 đánh mất.
- Tách class 5 theo khoảng cách và số điểm: hộp class 5 ở 0–20 m giảm từ 91,7% (121/132) xuống 26,5% (35/132), hộp có từ 8 điểm trở lên giảm từ 94,5% (433/458) xuống 49,1% (225/458). Vật gần, đủ điểm, v1 vẫn khớp được nên nghiêng về lỗi mô hình. Phép khớp không xét class nên nhãn sai class không thể làm recall giảm.
- Kiểm độ nhạy: đổi ngưỡng IoU 0,3 → 0,5, mức giảm recall vẫn là 3,5–3,6 điểm %; chỉ đếm đổi ID giữa hai frame liền kề, IDSW còn 27 → 51 nhưng tỉ lệ v2/v1 vẫn gần gấp đôi.

**Điều đã học:**
- Một chỉ số gộp có thể che chỗ lỗi thật. "Recall giảm 3,6 điểm %" nghe như suy giảm đều, nhưng cắt lát cho thấy đó là một class gần như bị bỏ sót. Lát nào làm thay đổi kết luận mới là lát cần báo.
- Lát thấp ở cả hai bản (dưới 8 điểm LiDAR: 8,2% và 8,0%; từ 50 m trở lên: 74,5% và 74,4%) kéo recall chung xuống nhưng không giải thích phần suy giảm của v2; đó là giới hạn cảm biến chứ không phải lỗi v2.
- Khoảng 45% lần đổi ID (22/49 ở v1, 43/94 ở v2) xảy ra sau một quãng mất khớp, nên không thể mặc định mọi lỗi `id` là lỗi tracker; cần xem từng episode.

## Công cụ đã dùng và cách kiểm lại

Hai script phân tích dùng tại máy nhóm (cắt lát và in bằng chứng episode) được viết với hỗ trợ của trợ lý AI; trợ lý chỉ nhận số liệu tổng hợp, không nhận dữ liệu từng hộp hay từng episode. Mã nguyên nhân nháp do script tạo từ số đo; tôi duyệt lại từng episode trên trình xem BEV của `error_triage.html` (kéo thanh frame trước và sau episode, đối chiếu điểm LiDAR với hộp nhãn và hộp v2) trước khi xuất. Số trong T2 được đối chiếu với kết quả `evalkit` chạy trực tiếp.
