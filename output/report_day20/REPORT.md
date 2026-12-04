# Báo cáo kết quả gán nhãn phần tử đường

Lab Day20 | Nhóm Day20 | Ngày 04/12/2026 | CVAT 2.74.1 | Cập nhật Job 46-47

Bộ dữ liệu có **200/200 frame được gán ít nhất một nhãn**, tổ chức thành 10 clip và 5 job. Kết quả lưu tại Task 45 gồm **67 track** và **0 nhãn ảnh rời**, thuộc 6 lớp có nhãn thực tế. Số liệu lấy từ bản chụp CVAT sau lượt rà soát Job 46 của Toàn và Job 47 của Lượng. [S1, S6, S7]

| Clip | Frame có nhãn | Track | Nhãn ảnh rời |
| --- | --- | --- | --- |
| 10 | 200 / 200 | 67 | 0 |

## 1 Dữ liệu đầu vào

Mỗi clip có đúng **20 ảnh JPG**, tên theo mẫu **teamA_cXX_001.jpg** đến **020.jpg**. Có 180 ảnh kích thước 1280 x 720 px và 20 ảnh của c10 kích thước 1280 x 724 px; toàn bộ ảnh đều rộng 1280 px. Không phát hiện nhóm tệp JPG trùng hoàn toàn theo SHA-256. [S1]

Thư mục raw có 10 tệp MP4, thời lượng thực tế từ 6 đến 7,007 giây. Nhãn được gán trên 200 ảnh đã xuất, không phải trên mọi frame của 10 video raw. Đề bài quy định đoạn 4 giây ở 5 fps; metadata ảnh hiện tại không lưu mốc lấy mẫu nên báo cáo không xác nhận lại thời lượng lấy mẫu này. [S3, S5]

## 2 Tổ chức và phân công trên CVAT

| Job | Clip | Người phụ trách |Mã học viên| Track | Ảnh rời | Độ phủ |
| --- | --- | --- | --- | --- | --- |---|
| 45 | c01 - c02 | Nguyễn Đăng Khoa |2A202603168| 12 | 0 | 40/40 |
| 46 | c03 - c04 | Trịnh Xuân Toàn |2A202603121| 15 | 0 | 40/40 |
| 47 | c05 - c06 | Lê Đức Lượng | 2A202603137 | 15 | 0 | 40/40 |
| 48 | c07 - c08 | Bùi Văn Thắng | 2A202603150 | 13 | 0 | 40/40 |
| 49 | c09 - c10 | Phạm Văn Hùng | 2A202603161 | 12 | 0 | 40/40 |

Project: **Day20** (ID 17). Task: **Day20-b20_cs-200frames-5jobs** (ID 45). Mỗi job có 40 frame, không chồng lấn giữa các job. [S1]

Trạng thái giao diện tại thời điểm chụp dữ liệu: Job 49 là completed; các job 45-48 là in progress, đều ở stage annotation. Báo cáo không thay đổi trạng thái các job. Độ phủ 200/200 chỉ xác nhận frame có nhãn, không đồng nghĩa mọi đối tượng đều đã được gán đúng hoặc đầy đủ. [S1]

## 3 Phạm vi nhãn và kết quả theo lớp

Bốn lớp chính trong guideline là **lane, road_curb, drivable, traffic_sign**. Dữ liệu cuối còn có traffic_light và crosswalk. Ba lớp stop_line, road_arrow, road_text đã được cấu hình nhưng đang có 0 nhãn lưu. Không suy ra rằng ba loại đối tượng này chắc chắn không xuất hiện chỉ từ số đếm nhãn. [S1, S4]

| Lớp | Track | Ảnh rời | Đối tượng theo frame | Frame có lớp |
| --- | --- | --- | --- | --- |
| lane | 14 | 0 | 274 | 134 |
| road_curb | 16 | 0 | 288 | 160 |
| drivable | 15 | 0 | 295 | 199 |
| traffic_sign | 19 | 0 | 234 | 129 |
| traffic_light | 2 | 0 | 29 | 29 |
| crosswalk | 1 | 0 | 8 | 8 |
| stop_line | 0 | 0 | 0 | 0 |
| road_arrow | 0 | 0 | 0 | 0 |
| road_text | 0 | 0 | 0 | 0 |

Tổng cộng **1.128 lượt đối tượng theo frame**. Một track hiện diện trên 20 frame đóng góp 20 lượt; một nhãn ảnh rời đóng góp 1 lượt. Cột này khác số vật thể duy nhất và không được cộng với số track. [S1]

## Hình học và thuộc tính

**lane, road_curb:** polyline bám vạch hoặc mép đường. **drivable, crosswalk:** polygon mô tả vùng. **traffic_sign, traffic_light:** rectangle; biển có nhóm biển và hướng nhìn, đèn có màu. stop_line, road_arrow và road_text được cấu hình any, hiện không có bản ghi. [S1]

## 4 Quy trình thực hiện

**Chuẩn hóa:** gom ảnh theo c01-c10, giữ thứ tự 001-020 và chia 5 job theo từng cặp clip. **Pre-label:** SAM 3.1 image detector tạo đề xuất trên 200 ảnh với 9 prompt tương ứng các lớp. **Hiệu chỉnh:** bổ sung hình học, thuộc tính, keyframe và track; loại đề xuất sai hoặc chuyển sang dạng track. [S1, S2]

**Theo dõi theo thời gian:** cùng đối tượng trong một clip giữ ID; track kết thúc khi đối tượng rời cảnh hoặc khi sang clip khác. Đánh dấu occluded khi bị xe hoặc vật khác che. Đầu xe, gương và ảnh phản chiếu không được coi là phần tử đường để gán. [S4]

**Cả 5 job hiện dùng track, không còn nhãn ảnh rời.** Job 46 đã được thay 362 đề xuất ảnh rời bằng 15 track trên 40 frame c03-c04; chỉnh vùng đường, gộp vạch đứt đoạn và tách các biển thành đối tượng riêng. Giữ bản sao nhãn gốc; không nối track qua ranh giới clip. [S1, S7]

**Job 47:** đã rà 40 frame c05-c06; thêm 1 track biển cấm ở frame 80-99, outside tại 100; sửa occluded của lane ID 154 tại 110-119. Job có 15 track, giữ 14 ID và tọa độ cũ. **Job 46:** có 2 drivable, 3 lane, 4 road_curb và 6 traffic_sign. [S6, S7]

### Trách nhiệm và kết quả của Trịnh Xuân Toàn

**Trách nhiệm:** Trịnh Xuân Toàn phụ trách Job 46, gồm 40 frame của clip c03-c04 (frame CVAT 40-79). Hai clip đều xuất ở 1280 px chiều rộng; c03 có 20 ảnh 1280 x 720 px, c04 cũng có 20 ảnh 1280 x 720 px. [S5, S7]

**Công việc đã thực hiện:** rà toàn bộ 40 frame; thay 362 đề xuất ảnh rời của mốc pre-label bằng 15 track thủ công; sửa vùng đường để tránh lề, mặt storefront và các biển quảng cáo; theo dõi lane và road_curb, đồng thời tách các traffic_sign thành đối tượng riêng; giữ track không chồng clip và kiểm thuộc tính facing, occluded, outside. Kết quả Job 46 gồm 2 track drivable, 3 lane, 4 road_curb và 6 traffic_sign. [S1, S7]

**Ca khó đã ghi:** phân biệt bảng quảng cáo/bảng cửa hàng với biển báo giao thông ở c03; tách hoặc nối track vạch lane ở c04 khi hình bị che hoặc đứt đoạn; không gán xe, người, phản chiếu, mặt kính hoặc chữ quảng cáo. Chi tiết theo [bản ghi ca khó của 2A202603121](2A202603121_cakho.md). [S8]

**Hạn chế:** Job 46 chưa có lần gán độc lập thứ hai trên overlap, nên không suy ra F1, độ đồng thuận, ID switch hoặc flicker cho phần việc của cá nhân. Hai biển quay lưng trong dữ liệu dùng facing=back và group=other do taxonomy chưa có giá trị unknown; chưa coi other là kết luận chắc chắn về loại biển. [S1, S7]

### Trách nhiệm và kết quả của Lê Đức Lượng

**Trách nhiệm:** Lê Đức Lượng (2A202603137, tài khoản `luonglab20`) phụ trách Job 47, gồm 40 frame của clip c05-c06 (frame CVAT 80-119). Cả hai clip đều xuất đủ 20 ảnh kích thước 1280 x 720 px (`teamA_c05_001.jpg`–`020.jpg` và `teamA_c06_001.jpg`–`020.jpg`). [S1, S5, S6]

**Công việc đã thực hiện:** rà toàn bộ 40 frame của hai clip (c05 đường phố ban đêm quay từ xe máy; c06 đường đô thị nhiều làn ban ngày có ô đỗ xe chéo); chuyển 567 đề xuất ảnh rời từ mốc pre-label SAM 3.1 (trong đó có 408 mảnh `lane`) sang 15 track liên tục theo thời gian và 0 ảnh rời; bổ sung 1 track biển báo cấm ở xa tại c05 (Track 156, frame 80-99, `outside` tại 100); cập nhật cờ `occluded=true` cho vạch làn phải Track 154 tại frame 110-119 của c06; giữ nguyên 14 ID và tọa độ đã kiểm ở lượt trước và kết thúc đầy đủ các track c05 tại ranh giới frame 100. Kết quả Job 47 gồm 3 track `drivable`, 4 `lane`, 4 `road_curb`, 2 `traffic_sign`, 1 `traffic_light` và 1 `crosswalk` (271 lượt đối tượng theo frame). [S1, S2, S6]

**Ca khó đã ghi:** đầu xe máy, đồng hồ và gương chiếu hậu (có phản chiếu mặt người) che lớn nửa dưới khung hình ở c05; biển cấm ở xa kích thước 9-15 px khó đọc trong cảnh đêm; sự xuất hiện của hai lớp phụ `crosswalk` và `traffic_light` ngoài 4 lớp chính của guideline v0; biển bị cắt mép trên ảnh (`edge_zone=false`) và bó vỉa trái bị ô tô che kín ở 4 frame đầu c05; phân tách `drivable` giữa `direct`, dải ô đỗ xe chéo `alternative` và làn ngược chiều ở c06; vạch làn bị đuôi xe phía trước và cần gạt mưa che khuất. Chi tiết theo [bản ghi ca khó của 2A202603137](2A202603137_cakho.md). [S9]

**Hạn chế:** Job 47 là phần clip riêng, chưa có lần gán độc lập thứ hai trên overlap, nên chưa đo được F1, Cohen's kappa, ID switch hay flicker riêng cho phần việc cá nhân. Hai track lớp phụ (`crosswalk` Track 147 và `traffic_light` Track 148) cùng quy ước phân tách `drivable` ở dải ô đỗ xe chéo cần nhóm và coach chốt thống nhất khi nâng cấp lên guideline v1. [S1, S4, S6, S9]

## 5 Kết quả sử dụng pre label

Lịch sử chạy ghi nhận mô hình **SAM 3.1 multiplex image detector** xử lý 200 ảnh và tạo **2.242 đề xuất**. Sau các bước lọc, còn **1.889 nhãn ảnh rời** trong mốc pre-label. Tổng trường thời gian suy luận của 200 bản dự đoán là **389,75 giây**; con số này không bao gồm toàn bộ thời gian chuẩn bị, tải dữ liệu, gán và kiểm tra. [S2]

| Bước | Số bản ghi | Ý nghĩa |
| --- | --- | --- |
| Đề xuất ban đầu | 2.242 | Tổng hình học do model đề xuất trên 200 ảnh |
| Loại trước khi nạp | 136 | Lọc theo ngưỡng confidence ở các lượt nhập sau |
| Đã nạp trước lọc bổ sung | 2.106 | Tổng added trong 5 biên nhận import |
| Loại ở bước lọc bổ sung | 217 | 7 ở Job 45 và 210 ở Job 46 |
| Mốc pre-label sau lọc | 1.889 | 2.242 - 136 - 217; chưa phải nhãn chuẩn |

Ngưỡng lọc: traffic_light ≥ 0,65; crosswalk, stop_line, road_arrow, road_text ≥ 0,75; các lớp còn lại ≥ 0,50. Confidence là điểm model trả về, không phải mức đồng thuận hay độ chính xác đã được đo. [S2]

## So sánh mốc pre label và dữ liệu cuối

| Job | Ảnh rời sau lọc | Ảnh rời cuối | Track cuối |
| --- | --- | --- | --- |
| 45 | 281 | 0 | 12 |
| 46 | 362 | 0 | 15 |
| 47 | 567 | 0 | 15 |
| 48 | 400 | 0 | 13 |
| 49 | 279 | 0 | 12 |

Đối chiếu sau cập nhật cho thấy cả 5 job không còn nhãn ảnh rời từ mốc import; dữ liệu cuối dùng track. Riêng Job 46 đã thay 362 ảnh rời bằng 15 track có keyframe và thuộc tính được rà lại. Thay đổi số bản ghi phản ánh cả việc bỏ nhãn trùng, sửa hình và đổi cách biểu diễn; không phải tỷ lệ model sai. [S1, S2, S7]

Không có ánh xạ đối tượng tương ứng 1:1 từ các hình ảnh rời của model sang toàn bộ track cuối. Vì vậy báo cáo không gán các con số này thành tỷ lệ giữ/sửa/xóa/bỏ sót theo track. Hai track biển nhìn từ mặt sau ở Job 46 dùng facing=back và group=other do cấu hình chưa có nhóm unknown; nhóm ngữ nghĩa của chúng vẫn chưa xác định, không coi other là kết luận nhận dạng chắc chắn. [S1, S2, S7]

## 6 Kiểm tra cấu trúc và bài học

| Nội dung đã kiểm | Kết quả |
| --- | --- |
| Frame có ít nhất một nhãn | 200 / 200 |
| Bản ghi hình học được kiểm | 1.180 = 1.180 keyframe + 0 ảnh rời |
| Sai phạm vi frame, thiếu điểm, tọa độ không hữu hạn hoặc ngoài ảnh | 0 bản ghi |
| Track có phần hiện diện ở hai clip khác nhau | 0 track |
| Tệp JPG trùng hoàn toàn theo SHA-256 | 0 nhóm |

Các phép kiểm trên xác nhận cấu trúc dữ liệu. Chúng không chứng minh đường vẽ bám đúng vật thể, không thay thế kiểm tra ngữ nghĩa và không tương đương ID switch = 0. [S1]

| Tình huống | Cách xử lý thể hiện trong bài làm |
| --- | --- |
| Xe máy che vùng đường | Theo dõi vùng đường, đánh dấu occluded; không tạo nhãn xe/người. |
| Đầu xe và gương trong c05 | Polygon vùng đường tránh phần camera xe và ảnh phản chiếu. |
| Chuyển giữa hai clip trong cùng job | Kết thúc track tại ranh giới clip, tạo track cho cảnh mới. |
| Vạch đỗ xe chéo và đèn trang trí | Phân biệt với road_arrow/crosswalk và traffic_light; không ép thêm lớp khi thiếu bằng chứng. |

## Giới hạn của số liệu và kết luận

Chưa có hai bản gán độc lập trên cùng overlap clip hoặc team-gold trong bộ bằng chứng thu thập. Do đó **F1, Cohen's kappa, độ lệch lane theo cặp người gán, ID switch và flicker sai thực tế được ghi N/A**, không thay bằng số 0. Dữ liệu có nhãn trên mọi frame và cả 5 job đã có liên kết ID theo track. [S1, S3]

Thư mục dữ liệu hiện không có sources.csv để đối chiếu URL và giấy phép của từng video; báo cáo không xác nhận phần nguồn/giấy phép. Kết quả này là báo cáo gán nhãn và kiểm cấu trúc, **chưa phải kết luận Release theo Phiếu QC 2**. [S1, S3, S5]

Bài học chính là cần thống nhất cách biểu diễn theo thời gian ngay khi chia job: nhãn ảnh rời và track đều có thể phủ đủ frame, nhưng chỉ track mới lưu liên kết ID. Chất lượng pre-label cần được đánh giá bằng đối tượng tương ứng và mẫu kiểm, thay vì chỉ so số lượng bản ghi trước/sau.

## Tệp bàn giao và nguồn đối chiếu

[S1] data/cvat_snapshot.json và data/summary.json: Task 45, 5 job, nhãn và kết quả kiểm cấu trúc. [S2] data/prelabel_history.json: biên nhận import và dự đoán SAM 3.1. [S3] data/lab_day20.html, mục 3, 6, 7, 8 (bản trích: data/lab_requirements.txt). [S4] Annotation Guide của project Day20, lưu trong snapshot. [S5] data/media_inventory.json và .csv: metadata của 10 tệp raw. [S6] data/job47_review_log.json, nhãn trước/sau tại data/job47_before.json và data/job47_after.json. [S7] data/job46_review_log.json, nhãn trước/sau tại data/job46_before.json và data/job46_after.json.

Bộ bàn giao gồm báo cáo Markdown và các tệp bằng chứng trong `data/`. Đã bỏ bản PDF/HTML, ảnh kiểm tra, bản lưu trùng và công cụ trung gian. Bộ ảnh/video đầu vào được giữ riêng tại `../../b20_cs/`. Chi tiết đợt dọn cuối: [danh sách dọn dẹp](data/cleanup_manifest.json).

## Liên kết bằng chứng và tệp bàn giao

- **S1:** [Số liệu tổng hợp](data/summary.json), [bản chụp dữ liệu CVAT](data/cvat_snapshot.json).
- **S2:** [Lịch sử tiền gán nhãn SAM 3.1](data/prelabel_history.json).
- **S3:** [Đề bài gốc](data/lab_day20.html), [nội dung đề bài đã trích](data/lab_requirements.txt).
- **S4:** [Quy ước gán nhãn của nhóm](data/guideline_day20.json); Annotation Guide cũng được lưu trong trường `guide` của [bản chụp CVAT](data/cvat_snapshot.json).
- **S5:** [Thông tin video đầu vào](data/media_inventory.json), [bản CSV](data/media_inventory.csv).
- **S6:** [Nhật ký sửa Job 47 của Lượng](data/job47_review_log.json), [nhãn trước sửa](data/job47_before.json), [nhãn sau sửa](data/job47_after.json).
- **S7:** [Nhật ký sửa Job 46 của Toàn](data/job46_review_log.json), [nhãn trước sửa](data/job46_before.json), [nhãn sau sửa](data/job46_after.json).
- **S8:** [Ca khó cá nhân của Trịnh Xuân Toàn - 2A202603121](2A202603121_cakho.md).
- **S9:** [Ca khó cá nhân của Lê Đức Lượng - 2A202603137](2A202603137_cakho.md).
- [Danh sách dọn dẹp](data/cleanup_manifest.json).
