# Báo cáo Day 21 · DMS — nhóm g01

> Review và phân xử được thực hiện với trợ giúp của AI (Claude) trên dữ liệu tổng hợp. Ảnh thật LaPa không gửi cho AI;
> A7 của 3 ảnh này được kiểm bằng script hình học chạy cục bộ.

## 1. Phạm vi

3 clip tổng hợp (c1 fatigue, c2 distraction, c3 occlusion; 480 frame, CFR 30 fps) và 12 ảnh landmark
(9 ảnh tổng hợp + 3 ảnh LaPa). Mỗi annotator gán trên CVAT của mình; c1 được gán độc lập lần hai (D, `-r2`).

## 2. Số liệu trước / sau (mẫu số riêng từng tầng)

`check` (luật nền):

| Lượt | Flag | Error | Review |
|---|---:|---:|---:|
| before | 29 | 18 | 11 |
| after | 2 | 0 | 2 |

Lỗi đã xác nhận (theo `qc/review_log.csv`, `qc/qc_summary.json`):

| Tầng | n | Before | Rate | After | Rate |
|---|---:|---:|---:|---:|---:|
| A_state_frames | 1440 frame | 40 | 2,8 % | 0 | 0 % |
| A_track_metadata (driver_id) | 3 track | 1 | 33 % | 0 | 0 % |
| A_landmark_points | 600 điểm | 400 | 66,7 % (hệ thống: thiếu group) | 0 | 0 % |
| A_face_boxes | 12 box | 8 | 66,7 % | 0 | 0 % |
| B_events | 9 đơn vị event | 7 | 77,8 % | 0 | 0 % |

Lỗi lượt before theo clip: c1 9 error (BAD_GROUP 4, EVENT_STATE_CONFLICT 3, EVENT_DURATION 1, EYE_AGGREGATE 1);
c2 9 error + 10 review (BAD_GROUP 4, EVENT_DURATION 3, EVENT_STATE_CONFLICT 1, MISSING_DRIVER 1, UNKNOWN_NO_REASON 10);
c3 0 error, 1 review.

Lỗi landmark lượt before là lỗi **hệ thống**: cả c1 và c2 không gom face box + 7 cụm vào một group và c1 thiếu box face.
Nguyên nhân: thao tác Group (phím G) trên CVAT chưa được luyện (bài E2).

## 3. Ca khó và cách xử lý

| Ca | Clip | Xử lý theo guideline |
|---|---|---|
| Mắt nhắm đúng 16 frame (18–33, 278–293) | c1 | đủ ngưỡng > 0,5 s → `eyes_closed` true@start, false@end+1 |
| Mắt nhắm chạm frame cuối, 12 frame (468–479) | c1 | true + `review_reason=partial_event` → `pending`, không tính positive |
| Ngáp 29 frame (331–359) | c1 | < 30 frame → không có `yawn` event, vẫn `mouth=yawn` |
| Một mắt nhắm, một mắt mở (140–147) | c1 | `eye=unknown` + `asymmetric` |
| Nhìn điện thoại 29 frame (267–295) | c2 | < 30 frame → `phone_event=false`, giữ `gaze=phone` |
| Chớp mắt 4 frame (334–337) | c2 | event false |
| Mặt ra khỏi khung (118–125) | c2 | track `outside`, không kéo nhãn qua |
| Khẩu trang, kính râm, tay che | c3 | điểm `outside`/`occluded` + `visibility_reason` (mask, sunglasses, hand); event `unknown` khi không quan sát được |
| Mắt trái bị tay che toàn bộ (f00170) | c3 | 8 điểm `occluded`/hand; flag VISIBILITY_MIN → false_positive |
| Ảnh LaPa mặt nghiêng | c1r | điểm phía khuất `outside` + `pose`/`glasses` |

## 4. Đồng thuận A–D trên c1 (`qc/agreement.json`)

* eye_left, eye_right, eye, mouth, head: agreement 1,0; sự kiện 3/3 khớp đúng biên (F1 = 1,0).
* Landmark: 147/150 điểm trong dung sai 5 px, NME ≈ 0,006; 3 điểm lệch đều là `songmui` 12/13 (chóp mũi), lệch trục y 5,4–6,3 px.
* **gaze: agreement 0** — A gán `road`, D gán `mirror` trên cả 480 frame. `frame_error_rate = 1,0` hoàn toàn do trường này.
* `review_reason` 468–479: A `partial_event`, D `none`.

Đồng thuận cao ở mắt/miệng/event là do media tổng hợp rõ nét; tọa độ landmark hai bản không trùng nhau (lệch trung vị ≈ 1,1 px),
cho thấy gán độc lập.

**Phân xử** (reviewer: AI-assist (Claude), nhóm kiểm lại; reference = bản after của A, không phải sửa nhãn):

| Bất đồng | Quyết định | Căn cứ |
|---|---|---|
| gaze c1, frame 0–479: A `road`, D `mirror` | **road** (A đúng) | frame 0, 200, 420: đồng tử ở giữa, đầu `front` → nhìn thẳng phía trước; gương cần mắt/đầu lệch hướng |
| `review_reason` 468–479: A `partial_event`, D `none` | **partial_event** (A đúng) | §4.2: event chạm biên clip, ngắn hơn ngưỡng → `partial_event` |
| `songmui` 12/13 (3 ảnh): D cao hơn A 4–6 px | **theo A** | overlay: điểm 13 của A nằm ở đáy nét chữ U (chóp mũi), 10→13 chia đều; D dừng ở cuối sọc dọc |

`agreement.json` giữ nguyên vì đo bản gốc của hai người; sau phân xử, cả 3 bất đồng đều nghiêng về bản A đã nộp.

## 5. Quyết định QC

* **Before: Rework (batch)** — lỗi hệ thống ở A_landmark_points (thiếu group), nhiều tầng > 10 %.
* **After: Release** — mọi tầng 0 % lỗi xác nhận (≤ 5 %), reference đã phân xử, review xong.

`qc_form.csv`: 54/54 mục đã điền (pass hoặc n/a kèm bằng chứng). A2 của c2/c3 là `n/a` vì không có bản gán độc lập để
đối chiếu ngưỡng mắt. A7 của 3 ảnh LaPa được kiểm bằng script hình học chạy cục bộ (đủ điểm, thứ tự trái/phải và trên/dưới,
môi trong nằm trong môi ngoài, box đúng mặt được chỉ định), không xem ảnh; c2r chỉ kiểm được 24/50 điểm vì 26 điểm `outside`.

## 6. Hạn chế

* Media tổng hợp (hoạt hình) không đại diện cho camera NIR trong xe; ảnh LaPa không có trạng thái visible/occluded gốc.
* `check` chỉ đưa flag, không đo độ chính xác; `face_uid` rỗng không bị bắt (c2: phát hiện thủ công, ghi trong review_log
  `MANUAL-c2-face_uid`; sửa bằng cách import nhãn after của B vào task 54 trên CVAT của A, điền `face_uid` qua API, export lại —
  200 điểm c2 không đổi).
* Mẫu số tầng event nhỏ (9) nên tỉ lệ biến động mạnh theo từng lỗi.
* c3 không có lỗi xác nhận nên ZIP after của c3 là bản before giữ nguyên (không có thao tác sửa).
* Group, `face_uid` ảnh LaPa và `visibility_reason=pose` của c1 được sửa qua CVAT API (không qua giao diện);
  4 ZIP c2 được xóa `<owner>` bằng script trước khi chạy pipeline.
* CVAT 2.83.0 khác bản toolkit đã thử (2.75); không thấy khác biệt ở định dạng export.
