# Báo cáo cá nhân · Day 28

- MSSV: `2A202604059`
- Họ và tên: Lê Quang Vinh
- Mã nhóm và vai trò: `ABCXYZ` · `P3 · Trưởng sửa nhãn (kiêm Điều phối)`

## Việc đã thực hiện

- **T1 (0–10′) · Thiết lập nhóm & repo:** Điền đầy đủ thông tin nhóm `ABCXYZ` (lớp `lv2`), MSSV và phân công 4 vai (P1–P4, P3 kiêm Điều phối) trong [TEAM.md](../../TEAM.md); tạo [sample40.json](../../ket-qua/sample40.json) bằng `python -m evalkit --sample ABCXYZ` và kiểm tra sẵn sàng bằng `python check_setup.py`.
- **T3 (30–45′) · Quét track nghi lỗi nhãn (LBL):** Quét 5 sequence tìm các đoạn nhãn 0 điểm LiDAR kéo dài, nhãn lật hướng ~180° đơn frame và nhãn nhảy class trong cùng track (ghi tại [phan_bien_P3_for_P4.md](../../ket-qua/phan_bien_P3_for_P4.md)).
- **T4 (45–85′) · Phân loại 10 ca & phản biện chéo 5 ca:** Hoàn thành phân loại 10 episode được giao theo [phan_cong_40.md](../../phan_cong_40.md) trong [triage_P3.json](../../ket-qua/triage_P3.json) (mỗi `evidence` đều có số liệu LiDAR/IoU/v1-v2) và phản biện chéo 5 ca của P4 trong [phan_bien_P3_for_P4.md](../../ket-qua/phan_bien_P3_for_P4.md).
- **T5 (90–110′) · Sửa nhãn theo bằng chứng LiDAR:** Lập [fixes.csv](../../ket-qua/fixes.csv) gồm **26/30** thao tác (14 `delete_label`, 3 `set_yaw`, 9 `set_class`).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Đã kiểm chứng toàn bộ 26 thao tác trong `ket-qua/fixes.csv` trên dữ liệu `student_pack`: **0 lỗi định dạng/track**, xóa **163/163 hộp nhãn có 0 điểm LiDAR**, sửa **3 frame lật hướng ~180°** có 137–727 điểm LiDAR, và chuẩn hóa **12 frame nhảy class** trong 9 track. Trong 10 ca triage của P3 có 9 ca là **MDL** và 1 ca là **LBL** (`01-fp-P20118-18`).
- **Điều đã học:** Không được gán nguyên nhân hàng loạt theo loại lỗi hay sửa nhãn cho khớp v2; cần đối chiếu đồng thời số điểm LiDAR, khoảng đứt dữ liệu và đầu ra v1 (ví dụ `03-size-L1363-50` và `04-size-L1204-8` có nhãn 12,0–12,4 m khớp với v1, chứng tỏ v2 cắt ngắn chiều dài xe tải/buýt ~38%).
