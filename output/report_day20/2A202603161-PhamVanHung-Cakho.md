# Edge-case log: Job 49 (clip c09, c10)

**Nhóm:** teamA · **Task CVAT:** 45 · **Job:** 49 (frame 160–199) · **Guideline:** v0 (04/12/2026)
**Người gán:** ann1 (hungpham10122004@gmail.com) · **Lớp chính:** lane, road_curb, drivable, traffic_sign

> Job 49 là phần clip riêng, chưa phải overlap clip, nên mỗi ca chỉ có cách gán của ann1 và cách gán của pre-label.
> Khi các annotator khác gán overlap clip, hãy bổ sung cột cách gán của từng người.
> Số frame ghi theo hai cách: số frame trong task CVAT (160–199) và số thứ tự frame trong clip (f01–f20).

**Phân loại:** A: gán sai · B: quy tắc mơ hồ · C: hình khó · D: lỗi dữ liệu

---

## Tóm tắt

| # | Clip | Frame (task / clip) | Lớp | Vấn đề | Loại | Cần form? |
|---|------|---------------------|-----|--------|------|-----------|
| EC-01 | c09 | 160–179 / f01–f20 | drivable | Có tính phần mặt đường bị xe che không | B | Có |
| EC-02 | c10 | 191–199 / f12–f20 | lane | Vạch trắng nằm ngang qua đường không thuộc 4 lớp | B | Có |
| EC-03 | c10 | 180–199 / f01–f20 | road_curb | Bó vỉa phải đổi hướng: giữ một ID hay tách thành hai track | B | Có |
| EC-04 | c09 | 160–179 / f01–f20 | lane | Không chắc có vạch sơn trắng dưới bó vỉa trái (ban đêm) | C | Không |
| EC-05 | c10 | 180–188 / f01–f09 | traffic_sign | Biển ở xa, nhỏ, chưa đọc được nhóm biển | C | Không |
| EC-06 | c09 | 160–179 / f01–f20 | lane | Vạch đứt bị pre-label cắt vụn, xe máy phía trước che liên tục | C | Không |
| EC-07 | c09, c10 | toàn clip | — | Watermark kênh in trên hình | D | Không (ghi vào note) |
| EC-08 | c09 / c10 | 167 / f08 · 198 / f19 | traffic_sign | Pre-label nhận nhầm đồ trên mũ người lái và băng rôn là biển báo | A | Không |
| EC-09 | c09 | 160–162 / f01–f03 | lane, road_curb | Xe máy bên trái che lane L2 và bó vỉa trái | C | Không |

---

## Chi tiết từng ca

### EC-01: Drivable có gồm phần mặt đường bị xe che không
- **Clip / frame:** c09, frame 160–179 (f01–f20). Áp dụng cho cả c10, frame 180–199.
- **Bằng chứng:** Một xe máy chạy ngay phía trước ego suốt c09. Nhiều xe máy và ô tô khác chiếm một phần mặt đường ở cả hai clip.
- **Pre-label:** Polygon drivable bị cắt lõm quanh xe nên bỏ sót cả nửa trái mặt đường ở c09. Ngoài ra có một mảnh drivable nằm trên dải vỉa hè trái, sai theo guideline vì guideline loại vỉa hè ra khỏi drivable.
- **Cách gán (ann1):** Drivable là toàn bộ mặt đường giữa hai mép (bó vỉa trái đến bó vỉa phải), gồm cả phần bị xe che, và đánh dấu `occluded`.
- **Vì sao mơ hồ:** Guideline v0 chỉ ghi "vùng xe chạy theo quy tắc nhóm chốt", chưa nói có trừ vùng xe đang chiếm hay không. Hai người có thể vẽ hai polygon rất khác nhau, làm F1 (IoU ≥ 0,5) giảm mạnh.
- **Loại:** B
- **Đề xuất cho v1:** "Drivable là mặt đường giữa hai mép đường; không cắt lõm quanh xe hoặc người; đánh dấu `occluded` khi có xe che một phần."
- **Ảnh hưởng:** 2 track drivable của job 49 (40 frame). Các clip khác cần kiểm lại.

### EC-02: Vạch trắng nằm ngang qua đường ở c10
- **Clip / frame:** c10, frame 191–199 (f12–f20), vùng y ≈ 645–670 px.
- **Bằng chứng:** Một hàng vạch trắng ngắn nằm ngang, vuông góc với hướng đi, nhiều khả năng là vạch qua đường hoặc vạch nhường đường.
- **Pre-label:** Gán thành nhiều mảnh `lane` ngắn và gán 2 polygon `crosswalk` (frame 193–194).
- **Cách gán (ann1):** Không gán, vì vạch ngang không phải vạch phân làn và `crosswalk`, `stop_line` nằm ngoài 4 lớp chính. Đã xoá các mảnh `lane` và `crosswalk` của pre-label.
- **Vì sao mơ hồ:** Guideline v0 không nói cách xử lý phần tử đường thuộc lớp ngoài phạm vi. Có người sẽ gán nhầm thành `lane`.
- **Loại:** B
- **Đề xuất cho v1:** "Vạch ngang (qua đường, dừng, nhường đường) không gán `lane`. Lớp ngoài 4 lớp chính thì không gán và xoá pre-label của lớp đó."
- **Ảnh hưởng:** Khoảng 20 mảnh lane và 4 crosswalk pre-label ở c10 bị xoá. Không ảnh hưởng track đã gán.

### EC-03: Bó vỉa phải c10 đổi hướng, giữ chung ID hay tách
- **Clip / frame:** c10, frame 180–199 (f01–f20).
- **Bằng chứng:** Ở frame 180–185, mép đường bên phải chạy gần nằm ngang (y ≈ 640–670), là mép phía bên kia một lối rẽ hoặc đường ngang. Từ frame 186, mép này chạy chéo xuống góc phải dưới thành bó vỉa phải của đoạn đường tiếp theo. Ở frame 180–185, một xe máy lớn bên phải che phần lớn vùng này.
- **Cách gán (ann1):** Giữ một track `road_curb`, đánh dấu `occluded` ở frame 180–185. Góc vỉa hè gần camera (frame 180–183) là một track riêng, kết thúc ở frame 184 khi ra khỏi hình.
- **Vì sao mơ hồ:** Quy tắc 2 nói "không chắc cùng vật thì mở track mới", nhưng chưa nói trường hợp mép đường đổi hướng ở góc giao lộ có tính là cùng vật không.
- **Loại:** B
- **Đề xuất cho v1:** "Bó vỉa bị ngắt bởi lối rẽ hoặc giao lộ thì mở track mới cho mỗi đoạn. Bó vỉa liên tục chỉ đổi hướng thì giữ ID."
- **Ảnh hưởng:** Nếu được duyệt, track bó vỉa phải c10 phải tách ở khoảng frame 185/186 (+1 track). Reviewer cần xem lại frame 185–186 để xác định đây có phải đúng một bó vỉa liên tục không.

### EC-04: Có vạch sơn trắng dưới bó vỉa trái c09 không
- **Clip / frame:** c09, frame 160–179 (f01–f20).
- **Bằng chứng:** Cảnh đêm, đèn đường vàng. Dưới bó vỉa đỏ trắng có một dải sáng mảnh chạy song song, có thể là vạch trắng liền mép đường hoặc chỉ là mép rãnh thoát nước phản sáng.
- **Pre-label:** Gán `lane` (L1/solid).
- **Cách gán (ann1):** Giữ thành track `lane` L2/solid/white. Dời `road_curb` trái từ mép trên xuống mép bó vỉa giáp mặt đường.
- **Loại:** C. Bằng chứng chưa đủ chắc; "không gán" cũng có thể đúng.
- **Hướng xử lý:** Reviewer xem frame gốc ở độ phân giải đầy đủ. Nếu không xác nhận được vạch sơn thì xoá track L2.

### EC-05: Biển ở xa chưa đọc được nhóm biển
- **Clip / frame:** c10, frame 180–188 (f01–f09), biển cao khoảng 30 px.
- **Bằng chứng:** Ở các frame đầu chỉ thấy viền đỏ tròn. Đến frame 195–199 mới đọc rõ là biển cấm ô tô.
- **Cách gán (ann1):** Một track từ frame 180 đến 199, `group = prohibitory`, chọn theo bằng chứng ở cuối clip. Không dùng `other` cho trường hợp "chưa đọc được", đúng theo guideline.
- **Loại:** C
- **Hướng xử lý:** Đề xuất thêm vào v1: "Thuộc tính bất biến của track được chốt theo frame rõ nhất của chính track đó; ghi ca khó nếu cả track đều không đọc được."

### EC-06: Vạch đứt c09 bị cắt vụn và bị che liên tục
- **Clip / frame:** c09, frame 160–179 (f01–f20).
- **Bằng chứng:** Vạch đứt giữa đường nằm ngay sau xe máy phía trước nên chỉ thấy vài đoạn vạch mỗi frame.
- **Pre-label:** Mỗi đoạn vạch là một polyline rời (1–3 mảnh mỗi frame) và cũng bị gán L1/solid.
- **Cách gán (ann1):** Gộp lại thành một track `lane` L1/dashed/white, kẻ theo tim vạch từ gần đường chân trời xuống đáy ảnh, đánh dấu `occluded`.
- **Loại:** C
- **Hướng xử lý:** Nên ghi rõ trong v1: "Vạch đứt vẽ một polyline liên tục qua các khoảng trống giữa các đoạn vạch, không vẽ từng đoạn."

### EC-07: Watermark kênh in trên hình
- **Clip / frame:** c09 có chữ "© Vietnam Silent Routes" ở góc trên trái. c10 có logo "Cuộc sống Hải Phòng" ở góc trên trái. Cả hai có mặt ở mọi frame.
- **Cách gán (ann1):** Không gán, vì guideline đã ghi watermark thuộc vùng không gán.
- **Loại:** D
- **Hướng xử lý:** Ghi vào cột `note` của `sources.csv` cho c09 và c10. Data lead kiểm lại giấy phép CC của 2 kênh này (QCD-25) và kiểm watermark có che quá 10% hình không (watermark hiện tại khá nhỏ).

### EC-08: Pre-label nhận nhầm vật khác là biển báo
- **Clip / frame:** c09 frame 167 (f08): hộp nhỏ ở (623, 527)–(639, 539) trên mũ người lái xe máy. c10 frame 198 (f19): hai băng rôn hoặc pano đỏ ở (373, 527)–(385, 562) và (741, 520)–(769, 567).
- **Pre-label:** `traffic_sign`.
- **Cách gán (ann1):** Xoá cả 3 nhãn.
- **Loại:** A (model gán sai; không phải lỗi quy tắc)
- **Hướng xử lý:** Đưa vào `prelabel_report.md` như một kiểu lỗi của model. Không cần form.

### EC-09: Xe máy bên trái che lane và bó vỉa đầu clip c09
- **Clip / frame:** c09, frame 160–162 (f01–f03).
- **Bằng chứng:** Một xe máy sát bên trái che đoạn gần camera của bó vỉa trái và lane L2. Pre-label ở frame 161 chỉ còn một mảnh bó vỉa ngắn ở mép trái ảnh.
- **Cách gán (ann1):** Giữ ID cũ vì chắc chắn là cùng bó vỉa và cùng vạch. Chỉ vẽ phần nhìn thấy và đánh dấu `occluded`, không vẽ đoán phần bị che (đúng quy tắc 2).
- **Loại:** C
- **Hướng xử lý:** Không cần sửa guideline. Dùng làm ví dụ minh hoạ cho quy tắc 2.

---

## Gợi ý 3 form đề xuất (Task 5)

| Form | Từ ca | Quy tắc đề xuất ngắn gọn |
|------|-------|--------------------------|
| CR-teamA-01 | EC-01 | Drivable không cắt lõm quanh xe; đánh dấu `occluded` |
| CR-teamA-02 | EC-02 | Vạch ngang không gán `lane`; lớp ngoài phạm vi thì không gán |
| CR-teamA-03 | EC-03 | Bó vỉa bị ngắt bởi lối rẽ hoặc giao lộ thì mở track mới |

*Mã form là gợi ý. Mã thật do Google Form của lớp tự sinh.*
