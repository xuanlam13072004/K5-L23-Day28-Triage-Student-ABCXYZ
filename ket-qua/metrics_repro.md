# Tái lập số liệu — Nhóm <tên>

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics sequence_0N --v1   # N = 1..5, trùng dòng tương ứng của lệnh gộp
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 điểm % | 5683 / 6816 | Khớp công bố, cùng giao thức (IoU ≥ 0,3, tham lam, không xét class, cộng tử/mẫu số) |
| Recall | v2 | 79,8% | 79,8% | 0 điểm % | 5438 / 6816 | Khớp công bố, cùng giao thức (IoU ≥ 0,3, tham lam, không xét class, cộng tử/mẫu số) |
| Precision | v1 | 96,8% | 96,8% | 0 điểm % | 5683 / 5869 | Khớp công bố, cùng giao thức (IoU ≥ 0,3, tham lam, không xét class, cộng tử/mẫu số) |
| Precision | v2 | 95,9% | 95,9% | 0 điểm % | 5438 / 5673 | Khớp công bố, cùng giao thức (IoU ≥ 0,3, tham lam, không xét class, cộng tử/mẫu số) |
| IDSW | v1 | 49 | 49 | 0 | số đếm: 18+0+12+10+9 | Đếm mỗi lần track nhãn đổi ID dự đoán giữa hai lần khớp, kể cả khi hai lần khớp không liền frame |
| IDSW | v2 | 94 | 94 | 0 | số đếm: 25+11+22+20+16 | Cùng cách đếm như v1 |
| Frag | v1 | 207 | 207 | 0 | số đếm: 57+26+33+50+41 | Tổng (số đoạn khớp liên tiếp − 1) trên mỗi track có ít nhất một lần khớp |
| Frag | v2 | 225 | 225 | 0 | số đếm: 62+32+34+54+43 | Cùng cách đếm như v1 |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện, ghi số đếm và cách đếm vào cột bằng chứng.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |
| **Gộp** | 6816 | 5869 | 5683 | 83,4% (5683/6816) | 96,8% (5683/5869) | 49 | 207 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |
| **Gộp** | 6816 | 5673 | 5438 | 79,8% (5438/6816) | 95,9% (5438/5673) | 94 | 225 |

## Chênh lệch v2 − v1 theo sequence

| Sequence | Recall v1 | Recall v2 | Δ recall (điểm %) | Δ TP | Δ IDSW |
| --- | --- | --- | --- | --- | --- |
| sequence_01 | 86,1% | 81,2% | -4,9 | -81 | +7 |
| sequence_02 | 91,5% | 86,3% | -5,2 | -56 | +11 |
| sequence_03 | 75,2% | 71,4% | -3,8 | -44 | +10 |
| sequence_04 | 78,1% | 75,3% | -2,7 | -39 | +10 |
| sequence_05 | 85,8% | 84,2% | -1,7 | -25 | +7 |
| **Gộp** | 83,4% | 79,8% | -3,6 | -245 | +45 |

Nhận xét: số hộp nhãn giống nhau ở v1 và v2 (6816), nên chênh lệch recall đến hoàn toàn từ TP (−245 hộp). sequence_03 có recall thấp nhất ở cả hai bản (75,2% và 71,4%) và precision thấp hẳn các sequence khác (86,4% và 85,1%), cần xem ở bước cắt lát và phân loại. sequence_02 không có IDSW ở v1 nhưng có 11 ở v2.

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3 (mặc định của evalkit, đúng giao thức công bố).
- Cách khớp: tham lam, cặp IoU cao nhất được nhận trước, mỗi hộp khớp tối đa một lần trong một frame.
- Có xét class không: không.
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia (kiểm: tổng 5 dòng theo sequence bằng đúng dòng GỘP).
- Nếu có số không khớp công bố: cả 8 số gộp khớp công bố ở giao thức mặc định, không cần phép thử nào để giải thích chênh lệch. Hai phép thử dưới đây kiểm độ nhạy của kết luận, mỗi lần chỉ đổi một yếu tố.

## Phép thử độ nhạy

Lệnh đã chạy:

```
python -m evalkit --metrics all --iou 0.5 --v1
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --consecutive-idsw --v1
python -m evalkit --metrics all --consecutive-idsw
```

| Giao thức | Recall v1 | Recall v2 | Δ recall (điểm %) | Precision v1 | Precision v2 | IDSW v1 → v2 | Frag v1 → v2 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Mặc định (IoU ≥ 0,3) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 | 96,8% (5683/5869) | 95,9% (5438/5673) | 49 → 94 | 207 → 225 |
| Chỉ đổi `--iou 0.5` | 82,1% (5598/6816) | 78,6% (5359/6816) | −3,5 | 95,4% (5598/5869) | 94,5% (5359/5673) | 48 → 92 | 221 → 233 |
| Chỉ đổi `--consecutive-idsw` | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 | 96,8% | 95,9% | 27 → 51 | 207 → 225 |

IDSW theo sequence khi chỉ đếm đổi ID giữa hai frame liền kề (v1 → v2): sequence_01 15 → 17, sequence_02 0 → 6, sequence_03 5 → 11, sequence_04 1 → 7, sequence_05 6 → 10.

Nhận xét:

- **Ngưỡng IoU.** Nâng ngưỡng từ 0,3 lên 0,5 làm mất 85 TP ở v1 và 79 TP ở v2, nhưng mức suy giảm recall gần như không đổi (−3,6 → −3,5 điểm %). Sequence nào cũng thấy v2 thấp hơn v1 ở cả hai ngưỡng. Kết luận "recall v2 giảm" không phụ thuộc ngưỡng IoU. Ở ngưỡng 0,5 Frag tăng (v1 207 → 221) vì một số lần khớp lỏng ở 0,3 bị loại, làm đoạn khớp bị cắt.
- **Cách đếm IDSW.** Khi chỉ đếm đổi ID giữa hai frame liền kề, IDSW còn 27 (v1) và 51 (v2). Như vậy 22/49 lần đổi ID của v1 và 43/94 của v2 (khoảng 45%) xảy ra sau một quãng mất khớp, tức là track bị mất rồi được khởi tạo lại với ID mới. Tỉ lệ v2/v1 gần như giữ nguyên (1,92 so với 1,89), nên kết luận "IDSW của v2 gần gấp đôi v1" đứng vững với cả hai cách đếm.
- Gần một nửa IDSW gắn với quãng mất khớp, nên một phần tăng IDSW có thể là hệ quả của bỏ sót (miss) chứ không chỉ do bộ tracker. Cần đối chiếu với episode `miss` và khoảng đứt dữ liệu ở bước phân loại trước khi quy hết cho mô hình.
