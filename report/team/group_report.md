# Báo cáo gửi đội mô hình — Nhóm ABCXYZ

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

…

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683 / 6816), v2 = 79,8% (5438 / 6816). Chênh lệch = −3,6 điểm phần trăm, khớp số đội mô hình công bố (BEV IoU ≥ 0,3, khớp tham lam, không xét class, cộng tử/mẫu số). Kết luận không đổi khi nâng ngưỡng lên IoU 0,5 (82,1% → 78,6%, −3,5 điểm %).

So cùng hộp nhãn giữa hai bản: 245 hộp v1 khớp mà v2 không khớp, 0 hộp theo chiều ngược lại. Class 5 chiếm 210/245 hộp mất (recall class 5: 84,5% (441/522) → 44,3% (231/522)); bỏ class 5 thì recall chỉ chênh 0,6 điểm % (83,3% → 82,7%, mẫu số 6294). Hộp class 5 bị mất phần lớn ở gần xe và đủ điểm LiDAR (0–20 m: 91,7% → 26,5%; từ 8 điểm: 94,5% → 49,1%). Chi tiết trong `ket-qua/metrics_repro.md` và `ket-qua/slices.md`.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | | |
| LBL | | |
| SNS | | |
| PRC | | |

Nếu ước lượng phần chênh lệch recall theo nguyên nhân, ghi cách so cùng hộp và frame giữa hai bản, cách xử lý mẫu ưu tiên loại lỗi và giả định còn lại. Ghi “chưa đủ chứng cứ để quy phần chênh lệch” khi dữ liệu chỉ hỗ trợ mô tả mẫu v2.

## Căn cứ sửa nhãn

Ghi số thứ tự thao tác trong `fixes.csv`, lý do và phép đo LiDAR đã kiểm. Ghi phần chất lượng nhãn khôi phục khi coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

## Recall có trọng số theo class

Trọng số chính: class 1–3 = 1, class 4–5 = 2, theo gợi ý của đề cho chỉ số có trọng số mức độ nghiêm trọng (bỏ sót class 4–5 được coi là nghiêm trọng hơn). <!-- P4: ghi tên class 4–5 theo định nghĩa của gói nếu có --> Dùng cùng bộ trọng số và cùng cách khớp cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% |
| v2 | 6762 | 8658 | 78,1% |

Cách tính: tử số = số hộp khớp class 1–3 × 1 + số hộp khớp class 4–5 × 2; mẫu số tính tương tự trên mọi hộp nhãn (6816 hộp, trong đó 1842 hộp class 4–5).

So với recall thường, mức giảm v1 → v2 tăng từ 3,6 lên 5,4 điểm %, vì phần lớn hộp bị mất thuộc class 5. Kiểm độ nhạy với trọng số chỉ nhấn class 5 (class 5 = 2, còn lại = 1): 83,5% (6124/7338) → 77,3% (5669/7338), giảm 6,2 điểm %. Với cả hai bộ trọng số, v2 kém hơn v1 rõ hơn so với recall thường.

**IDSW (báo riêng, số lần đổi ID):** v1 49, v2 94 (gấp 1,92 lần). Nếu chỉ đếm đổi ID giữa hai frame liền kề: v1 27, v2 51 (gấp 1,89 lần). Như vậy khoảng 45% lần đổi ID (22/49 ở v1, 43/94 ở v2) xảy ra sau một quãng mất khớp, tức một phần tăng IDSW có thể là hệ quả của bỏ sót chứ không chỉ do tracker. Frag: 207 → 225.

## Quyết định: Release / Hold / Rework — điều kiện: …

Chi tiết trong `ket-qua/decision.md`.
