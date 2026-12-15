# Phân công 40 episode · nhóm ABCXYZ

- Nguồn: `ket-qua/sample40.json` (40 episode, tổng toàn bộ 1009 episode, BEV IoU 0.3, bản v2)
- Chia theo kiểu round-robin trong từng loại lỗi, xoay vai xuất phát để loại hiếm rải đều.

## Phần việc chính

| Vai | Vai trò | Số ca | Thành phần loại lỗi |
| --- | --- | ---: | --- |
| P1 | Trưởng đánh giá | 10 | cls 1, fp 1, size 1, miss 3, id 4 |
| P2 | Trưởng phân loại | 10 | yaw 1, fp 1, size 1, miss 3, id 4 |
| P3 | Trưởng sửa nhãn (kiêm Điều phối) | 10 | fp 1, size 2, miss 3, id 4 |
| P4 | Trưởng báo cáo | 10 | fp 1, size 2, miss 3, id 4 |

## Danh sách episode từng người

### P1 · Trưởng đánh giá (10 ca)

- `01-cls-L1339-43` · sequence_01 · cls (lệch class)
- `01-id-L1110-12` · sequence_01 · id (đổi ID)
- `01-id-L1339-43` · sequence_01 · id (đổi ID)
- `03-id-P20028-8` · sequence_03 · id (đổi ID)
- `03-miss-L1267-22` · sequence_03 · miss (nhãn không có dự đoán khớp)
- `04-fp-P20284-53` · sequence_04 · fp (dự đoán không có nhãn khớp)
- `04-id-L1183-25` · sequence_04 · id (đổi ID)
- `04-miss-L1183-11` · sequence_04 · miss (nhãn không có dự đoán khớp)
- `05-miss-L1489-42` · sequence_05 · miss (nhãn không có dự đoán khớp)
- `05-size-L1145-3` · sequence_05 · size (lệch kích thước > 1,3 lần)

### P2 · Trưởng phân loại (10 ca)

- `01-id-L1404-56` · sequence_01 · id (đổi ID)
- `02-fp-P20261-1` · sequence_02 · fp (dự đoán không có nhãn khớp)
- `02-id-L1298-37` · sequence_02 · id (đổi ID)
- `03-id-P20038-18` · sequence_03 · id (đổi ID)
- `03-id-P20066-18` · sequence_03 · id (đổi ID)
- `03-miss-L1262-38` · sequence_03 · miss (nhãn không có dự đoán khớp)
- `04-miss-L1208-13` · sequence_04 · miss (nhãn không có dự đoán khớp)
- `05-miss-L1500-41` · sequence_05 · miss (nhãn không có dự đoán khớp)
- `05-size-L1297-19` · sequence_05 · size (lệch kích thước > 1,3 lần)
- `05-yaw-L1424-31` · sequence_05 · yaw (lệch hướng > 90°)

### P3 · Trưởng sửa nhãn (kiêm Điều phối) (10 ca)

- `01-fp-P20118-18` · sequence_01 · fp (dự đoán không có nhãn khớp)
- `01-id-L1228-26` · sequence_01 · id (đổi ID)
- `01-miss-L1242-22` · sequence_01 · miss (nhãn không có dự đoán khớp)
- `02-id-P20026-3` · sequence_02 · id (đổi ID)
- `02-miss-L1188-9` · sequence_02 · miss (nhãn không có dự đoán khớp)
- `03-miss-L1140-12` · sequence_03 · miss (nhãn không có dự đoán khớp)
- `03-size-L1363-50` · sequence_03 · size (lệch kích thước > 1,3 lần)
- `04-id-L1246-23` · sequence_04 · id (đổi ID)
- `04-size-L1204-8` · sequence_04 · size (lệch kích thước > 1,3 lần)
- `05-id-L1368-27` · sequence_05 · id (đổi ID)

### P4 · Trưởng báo cáo (10 ca)

- `01-id-L1239-27` · sequence_01 · id (đổi ID)
- `01-size-L1101-0` · sequence_01 · size (lệch kích thước > 1,3 lần)
- `02-fp-P20264-11` · sequence_02 · fp (dự đoán không có nhãn khớp)
- `02-id-L1139-6` · sequence_02 · id (đổi ID)
- `02-miss-L1221-15` · sequence_02 · miss (nhãn không có dự đoán khớp)
- `03-id-P20227-47` · sequence_03 · id (đổi ID)
- `03-miss-L1362-46` · sequence_03 · miss (nhãn không có dự đoán khớp)
- `04-id-L1183-21` · sequence_04 · id (đổi ID)
- `05-miss-L1491-39` · sequence_05 · miss (nhãn không có dự đoán khớp)
- `05-size-L1115-1` · sequence_05 · size (lệch kích thước > 1,3 lần)

## Phản biện chéo (mỗi người 5 ca của người kế tiếp)

| Người phản biện | Phản biện ca của | 5 episode |
| --- | --- | --- |
| P1 | P2 | `01-id-L1404-56`, `02-id-L1298-37`, `03-id-P20066-18`, `05-miss-L1500-41`, `05-yaw-L1424-31` |
| P2 | P3 | `01-fp-P20118-18`, `01-miss-L1242-22`, `02-miss-L1188-9`, `04-id-L1246-23`, `05-id-L1368-27` |
| P3 | P4 | `01-id-L1239-27`, `02-fp-P20264-11`, `02-miss-L1221-15`, `04-id-L1183-21`, `05-size-L1115-1` |
| P4 | P1 | `01-cls-L1339-43`, `01-id-L1339-43`, `03-miss-L1267-22`, `04-miss-L1183-11`, `05-size-L1145-3` |

## Ghi chú

- `cls` và `yaw` chỉ có 1 ca mỗi loại trong mẫu nên không thể chia cho cả 4 người; người còn lại phản biện chéo các ca đó.
- Mỗi ca cần mã nguyên nhân gốc (LBL/MDL/SNS/PRC) và bằng chứng có ít nhất một con số.
- Mã nhóm giữ nguyên `ABCXYZ` tới lúc nộp; mẫu 40 ca cố định theo mã nhóm.
- Mọi người điền báo cáo cá nhân và phần đóng góp của mình; P2 hợp nhất `triage.json`.
