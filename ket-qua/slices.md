# Cắt lát — Nhóm <tên>

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số. Lát có mẫu số dưới 30 thì ghi rõ là ít mẫu. Cùng tập hộp nhãn (6816 hộp, `labels.csv`) cho v1 và v2. Một hộp được tính vào tử số khi `lab_match >= 0`. Giao thức khớp như công bố: BEV IoU ≥ 0,3, tham lam, không xét class.

Khoảng cách = khoảng cách BEV từ tâm hộp nhãn tới xe thu, `hypot(x, y)`. Số điểm LiDAR lấy từ `support.csv`, dòng `src=label`, cột `n_points`, ghép theo frame và ID nhãn. Khoảng đứt dữ liệu lấy từ `ego.json` (frame k có `T[k] = None`): sequence_01 không có; sequence_02 frame 28, 49, 52; sequence_03 frame 5, 21; sequence_04 frame 4, 7; sequence_05 frame 3, 20, 26, 29, 36.

"Mới mất ở v2" = số hộp v1 khớp mà v2 không khớp. Không có hộp nào v2 khớp mà v1 không khớp, nên toàn bộ 245 TP chênh lệch là hộp v2 đánh mất.

## Các lát chính

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Tất cả | mọi hộp nhãn | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm %, 245 hộp mất |
| Khoảng cách 0–10 m | khoảng cách BEV < 10 m | 92,3% (492/533) | 91,2% (486/533) | −1,1; chỉ 6 hộp mất |
| Khoảng cách 10–20 m | 10 ≤ d < 20 m | 89,2% (1044/1171) | 80,8% (946/1171) | −8,4; giảm mạnh nhất theo khoảng cách, 98 hộp mất |
| Khoảng cách 20–30 m | 20 ≤ d < 30 m | 84,8% (1077/1270) | 79,1% (1004/1270) | −5,7; 73 hộp mất |
| Khoảng cách 30–50 m | 30 ≤ d < 50 m | 83,2% (1985/2386) | 80,4% (1919/2386) | −2,8; 66 hộp mất |
| Khoảng cách ≥ 50 m | d ≥ 50 m | 74,5% (1085/1456) | 74,4% (1083/1456) | −0,1; thấp ở cả hai bản |
| Class 1 | `cls = 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 |
| Class 2 | `cls = 2` | 91,0% (202/222) | 91,0% (202/222) | 0 |
| Class 3 | `cls = 3` | 80,6% (125/155) | 80,6% (125/155) | 0 |
| Class 4 | `cls = 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 |
| **Class 5** | `cls = 5` | **84,5% (441/522)** | **44,3% (231/522)** | **−40,2; 210/245 hộp mất (86%) thuộc class 5** |
| < 8 điểm LiDAR | `n_points < 8` | 8,2% (73/888) | 8,0% (71/888) | −0,2; thấp ở cả hai bản |
| ≥ 8 điểm LiDAR | `n_points ≥ 8` | 94,6% (5610/5928) | 90,5% (5367/5928) | −4,1; 243/245 hộp mất nằm ở đây |
| Vị trí đầu sequence | frame < n/3 | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 |
| Vị trí giữa sequence | n/3 ≤ frame < 2n/3 | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 |
| Vị trí cuối sequence | frame ≥ 2n/3 | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 |
| Gần khoảng đứt | trong vòng ±2 frame quanh một khoảng đứt | 89,2% (1333/1495) | 85,2% (1274/1495) | −3,9 |
| Xa khoảng đứt | còn lại | 81,8% (4350/5321) | 78,3% (4164/5321) | −3,5 |

## Lát nhóm tự chọn: tách class 5

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| **Trừ class 5** | `cls ≠ 5` | **83,3% (5242/6294)** | **82,7% (5207/6294)** | **chỉ −0,6; bỏ class 5 thì v2 gần như bằng v1** |
| Class 5 · 0–20 m | `cls = 5`, d < 20 m | 91,7% (121/132) | 26,5% (35/132) | −65,2; gần xe nhưng v2 bỏ sót |
| Class 5 · 20–50 m | `cls = 5`, 20 ≤ d < 50 m | 88,6% (279/315) | 49,2% (155/315) | −39,4 |
| Class 5 · ≥ 50 m | `cls = 5`, d ≥ 50 m | 54,7% (41/75) | 54,7% (41/75) | 0 |
| Class 5 · ≥ 8 điểm | `cls = 5`, `n_points ≥ 8` | 94,5% (433/458) | 49,1% (225/458) | −45,4; đủ điểm LiDAR |
| Class 5 · < 8 điểm | `cls = 5`, `n_points < 8` | 12,5% (8/64) | 9,4% (6/64) | −3,1 |
| Class khác · 10–20 m | `cls ≠ 5`, 10 ≤ d < 20 m | 88,9% (936/1053) | 87,7% (924/1053) | −1,1; mức giảm 10–20 m chủ yếu do class 5 |

Class 5 theo sequence (v1 → v2): sequence_01 87,4% (132/151) → 39,1% (59/151); sequence_02 88,9% (96/108) → 41,7% (45/108); sequence_03 74,5% (70/94) → 36,2% (34/94); sequence_04 80,8% (59/73) → 38,4% (28/73); sequence_05 87,5% (84/96) → 67,7% (65/96). Cả 5 sequence đều giảm, nên đây không phải hiện tượng riêng của một sequence.

## Phân tích theo thời gian và khoảng đứt dữ liệu

| Lát | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- |
| Gần khoảng đứt · sequence_02 | 93,9% (169/180) | 91,7% (165/180) | −2,2 |
| Gần khoảng đứt · sequence_03 | 80,4% (300/373) | 74,0% (276/373) | −6,4; lớn hơn mức chung |
| Gần khoảng đứt · sequence_04 | 90,1% (209/232) | 82,3% (191/232) | −7,8; lớn hơn mức chung |
| Gần khoảng đứt · sequence_05 | 92,3% (655/710) | 90,4% (642/710) | −1,8 |

Gộp cả 5 sequence, mức giảm gần khoảng đứt (−3,9) xấp xỉ mức giảm xa khoảng đứt (−3,5), nên khoảng đứt không giải thích được phần lớn suy giảm. Riêng sequence_03 và sequence_04, lỗi dồn quanh khoảng đứt: các frame có nhiều hộp "v1 khớp, v2 mất" nhất gồm sequence_03 frame 18–20 (5–6 hộp mỗi frame, ngay trước khoảng đứt ở frame 21) và sequence_04 frame 1–3 (5–6 hộp mỗi frame, ngay trước khoảng đứt ở frame 4). Đây là ứng viên PRC cần kiểm ở bước phân loại. sequence_01 frame 2 mất 8 hộp dù sequence này không có khoảng đứt; giả thuyết là v2 khởi động track chậm ở đầu sequence, cần kiểm bằng episode.

Recall của cả hai bản giảm dần từ đầu đến cuối sequence (v1 88,0% → 76,9%), nên đuôi sequence khó ở cả hai bản, không phải do v2.

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

**Class 5**: 84,5% (441/522) → 44,3% (231/522), giảm 40,2 điểm %. Class 5 chiếm 210 trong 245 hộp v2 đánh mất (86%), dù chỉ chiếm 522/6816 hộp nhãn (7,7%). Lát này làm thay đổi kết luận chung: khi bỏ class 5, recall v2 chỉ thấp hơn v1 0,6 điểm % (83,3% so với 82,7%). Vậy "recall v2 giảm 3,6 điểm %" thực chất là "v2 gần như không còn phát hiện class 5", chứ không phải suy giảm đều.

Bằng chứng nghiêng về lỗi mô hình (MDL): hộp class 5 bị mất nằm gần xe (0–20 m: 91,7% → 26,5%) và đủ điểm LiDAR (≥ 8 điểm: 94,5% → 49,1%), và v1 vẫn khớp được chúng trên cùng bộ nhãn. Vì phép khớp không xét class, nhãn class sai không thể làm recall giảm; hình học hộp nhãn cũng ổn vì v1 khớp được. Cần xác nhận ở bước phân loại: kiểm vài episode `miss` class 5 gần xe, đủ điểm, xa khoảng đứt.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **< 8 điểm LiDAR**: 8,2% (73/888) ở v1 và 8,0% (71/888) ở v2. Hầu như không bản nào phát hiện được, gợi ý giới hạn cảm biến (SNS) hoặc hộp nhãn ít/không có điểm (cần kiểm LBL với hộp 0 điểm).
- **≥ 50 m**: 74,5% (1085/1456) và 74,4% (1083/1456), không đổi giữa hai bản; vật ở xa, nghiêng về SNS.
- **Cuối sequence**: 76,9% và 74,6%, thấp ở cả hai bản.

Ba lát này kéo recall chung xuống nhưng không góp vào phần suy giảm từ v1 sang v2, nên khi báo cáo cần tách chúng khỏi kết luận về v2.
