# Ảnh sinh bằng AI

## Công cụ và số lượng

- Công cụ sinh ảnh là ImageGen tích hợp trong ChatGPT. Giao diện không cung cấp mã phiên bản mô hình.
- Gửi 22 yêu cầu, có 20 ảnh được trả về và giữ cả 20. Hai lượt ban đầu ở G1 không có ảnh đầu ra và đã được tạo lại. Không loại tệp nào sau khi kiểm tra.
- Giữ nguyên ảnh PNG đã tạo. Dùng YOLOX-Nano để gợi ý vị trí, sau đó xem từng ảnh, sửa hoặc vẽ lại box và xuất CVAT XML 1.1.

## Prompt đã dùng

Phần chung của 18 ảnh `g1_03.png` đến `g5_04.png` như sau. Mỗi dòng trong bảng được nối sau `Scene:`. Hai ảnh đầu của G1 dùng prompt riêng bên dưới.

```text
Use case: photorealistic-natural. Create one landscape synthetic dashcam frame for vehicle and person detection. Front windshield camera from a car at driver eye height, natural approximately 90 degree road perspective, documentary realism, 16:9 composition. Depict a fictional Vietnamese street. Keep anatomically sound people and vehicles with plausible geometry, distinct visible object edges, and believable sizes and lane positions. No collision, no overlay, no bounding boxes, no captions or timestamps, no prominent brand logos.
```

| Tệp | Phần kịch bản của prompt |
|---|---|
| g1_03.png | A tree-lined Vietnamese residential side street on an overcast afternoon, a green local bus stopped directly ahead and to the right, a child with a blue school backpack half visible as they emerge from behind the bus, a silver hatchback opposite. |
| g1_04.png | A narrow Vietnamese residential street beside low shophouses at dawn, a cream yellow minibus at the right curb, a child wearing a green backpack newly visible by its rear corner, a dark sedan beyond in the opposing lane. |
| g2_01.png | A Hanoi city street at night in heavy rain with streaks and wet reflections, one adult holding a red umbrella crosses left to right at a zebra crossing, one blue bus on the opposite side and a silver sedan waiting ahead. |
| g2_02.png | A Ho Chi Minh City boulevard at night in heavy rain, one raincoated pedestrian crossing right to left and a second pedestrian farther back by the curb, a white city bus and a dark car with low beams, realistic standing water. |
| g2_03.png | A Vietnamese city crossroads at night in heavy rain, one pedestrian under a yellow umbrella crosses in front of the camera, a red hatchback stopped to the left, a green bus ahead, wet road reflecting warm street lighting. |
| g2_04.png | A Vietnamese neighborhood road at blue-black night in strong rain, one pedestrian in a dark raincoat walks from right to left across a marked crosswalk, a silver sedan yields, a city bus is visible at the curb, rain and real wet road glare. |
| g3_01.png | A narrow Hanoi alley in overcast daylight between local homes, low shops and balconies, two parked compact cars staggered on opposite sides, three pedestrians at different distances walking naturally. |
| g3_02.png | A sunny narrow Da Nang residential alley, a parked white van and a blue hatchback, three pedestrians walking near walls and past the parked cars, typical Vietnamese plants and tightly spaced townhouses. |
| g3_03.png | A narrow Vietnamese daytime market alley in diffuse sun, two parked cars along one edge, three pedestrians including a shopper and a street vendor, Vietnamese shophouses, realistic spacing. |
| g3_04.png | A Vietnamese residential alley in bright midday light from a car entering slowly, three parked cars including a small van, several people walking on both sides, warm walls and potted plants. |
| g4_01.png | A northern Vietnam roadside in dense morning fog, a white city bus ahead on the right, one gray car farther down the road, one adult in a red jacket on the shoulder, visible subjects fading naturally with distance. |
| g4_02.png | A foggy road in Da Lat with damp gray pavement, one blue minibus and two cars at different distances, one pedestrian on the left shoulder, soft diffused fog and no harsh glare. |
| g4_03.png | A low rising sun backlighting a Vietnamese city avenue, a green bus and two cars ahead with realistic dark silhouettes, one pedestrian on the right sidewalk, sun glare with still discernible edges. |
| g4_04.png | A Vietnamese urban road with warm late-afternoon sun directly ahead and mild windscreen glare, a red and cream bus, a gray sedan and an adult walking near the roadside, deep shadows and recognizable silhouettes. |
| g5_01.png | A busy Hanoi avenue in afternoon rush hour, one red city bus, three cars in a slow queue, two visible helmeted motorbike riders and two pedestrians near the curb, controlled traffic at an intersection. |
| g5_02.png | A Ho Chi Minh City arterial at evening rush hour, one blue bus and a white minibus, two passenger cars and a small group of visible helmeted motorbike riders plus two people standing by a zebra crossing. |
| g5_03.png | A busy Da Nang city street at 5 p.m., one green line bus, three cars slowed by a red light, three helmeted riders and two distinct pedestrians at the edge of the crosswalk, believable separations. |
| g5_04.png | A Hanoi urban intersection at dusk rush hour, two buses at different distances, three passenger cars and several helmeted motorbike riders queued, two pedestrians waiting on the corner by the shops. |

### Prompt riêng của G1

**g1_01.png**

```text
Create one ordinary photorealistic wide dashboard-camera still for a school-zone street-safety dataset. A calm residential lane in Hanoi on a bright afternoon; the camera car is stationary with a distant unobstructed view. A red and cream city bus is parked in a marked curbside bay with its engine off. On the sidewalk, a fully clothed school pupil with a yellow backpack walks beside a parent and becomes visible just past the rear corner of the parked bus. Their feet stay on the sidewalk. An unrelated parked gray sedan sits farther up the opposite curb. Realistic scale and geometry, wide landscape 16:9 composition. An uneventful daily-life scene with generous space, documentary dashcam look, no text overlays or bounding boxes.
```

**g1_02.png**

```text
Generate one fictional, peaceful school commute scene as a realistic wide dashcam-style training image. Morning in Da Nang, photographed from a car at a standstill. A blue and white city bus is parked at the left curb beyond the camera. A school pupil in a red jacket and long trousers with a backpack is on the protected left sidewalk and partially visible just beyond the rear corner of the parked bus, taking an ordinary step along the curb. Other traffic is stationary: one white compact car farther away. Wide 16:9 street view, distant non-identifiable faces, natural light, realistic vehicle and pedestrian outlines. No overlays, labels, or logos.
```

<details>
<summary>Hai lượt ban đầu không có ảnh đầu ra</summary>

**g1_01.png**

```text
Use case: photorealistic-natural. Create one landscape synthetic dashcam frame for vehicle and person detection. Front windshield camera from a car at driver eye height, natural approximately 90 degree road perspective, documentary realism, 16:9 composition. Depict a fictional Vietnamese street. Keep anatomically sound people and vehicles with plausible geometry, distinct visible object edges, and believable sizes and lane positions. No collision, no overlay, no bounding boxes, no captions or timestamps, no prominent brand logos.
Scene: A residential lane in Hanoi in the late afternoon, a red and cream city bus stopped at the right curb, a school-age child wearing a yellow backpack just stepping into view from behind the rear, one gray sedan in the middle distance.
```

**g1_02.png**

```text
Use case: photorealistic-natural. Create one landscape synthetic dashcam frame for vehicle and person detection. Front windshield camera from a car at driver eye height, natural approximately 90 degree road perspective, documentary realism, 16:9 composition. Depict a fictional Vietnamese street. Keep anatomically sound people and vehicles with plausible geometry, distinct visible object edges, and believable sizes and lane positions. No collision, no overlay, no bounding boxes, no captions or timestamps, no prominent brand logos.
Scene: A Da Nang neighborhood in morning light, a blue and white city bus stopped on the left side of a two-way street, a child in a red school jacket taking a first step into the road from behind it, one white compact car farther ahead.
```

</details>

## Phân bố ảnh và nhãn

| Nhóm | Kịch bản | Số ảnh | person | car | bus |
|---|---|---:|---:|---:|---:|
| G1 | Trẻ xuất hiện từ sau xe buýt đỗ | 4 | 9 | 6 | 4 |
| G2 | Người qua đường trong đêm mưa | 4 | 16 | 12 | 4 |
| G3 | Ngõ hẹp ban ngày có người và xe đỗ | 4 | 20 | 10 | 0 |
| G4 | Sương mù hoặc ngược sáng | 4 | 10 | 9 | 4 |
| G5 | Giao thông giờ tan tầm | 4 | 32 | 14 | 6 |
| **Tổng** |  | **20** | **87** | **51** | **18** |

## Nhận xét ảnh AI

- **G1:** Xe buýt và ba lô giúp nhận ra tình huống gần đuôi xe. `g1_01.png` có trẻ đi cạnh người lớn. Trong `g1_01.png`, `g1_02.png` và `g1_04.png`, trẻ ở trên vỉa hè gần đuôi xe, minh họa vị trí trước khi bước xuống đường. `g1_03.png` thể hiện rõ hơn khoảnh khắc trẻ bước ra và bị thân xe che một phần.
- **G2:** Vệt mưa trên kính và đèn phản trên mặt đường đọc được rõ hơn trong phần lớn ảnh CARLA. Ở `g2_04.png`, áo mưa tối và vùng bị chói làm biên của người đi bộ và người lái xe xa khó tách. Ô và phản xạ bên dưới vật được để ngoài box.
- **G3:** Các ngõ có mật độ và cách đỗ xe khác nhau. Quầy rau ở `g3_03.png` và chậu cây ở `g3_04.png` tạo che khuất tự nhiên. Ảnh có ô tô đỗ rất sát nhau, nên một phần thân xe hoặc chân người cần đánh dấu bị che.
- **G4:** `g4_01.png` và `g4_02.png` làm giảm tương phản theo khoảng cách bằng sương. `g4_03.png` và `g4_04.png` có nắng thấp chiếu về phía camera, làm nền sáng còn vật ở giữa đường sẫm hơn. Những vùng sáng này ảnh hưởng tới việc nhận ra xe xa.
- **G5:** Có nhiều người lái xe hai bánh cạnh xe buýt và ô tô con. Xe máy tạo che khuất nhưng được để ngoài nhãn theo quy tắc của bài. Box `person` chỉ bao phần nhìn thấy của cơ thể, gồm cả mũ bảo hiểm đang đội.

Các hạn chế gặp trong lô là chữ trên bảng hiệu hoặc biển số khó đọc, chi tiết người và xe ở xa bị nhòe hoặc lẫn với đèn, và biên vật có thể nhập vào nền trong mưa, sương hay ngược sáng. Một số ảnh thể hiện chủ thể đã ở cạnh xe buýt thay vì đúng khoảnh khắc vừa xuất hiện. Các chủ thể chính vẫn có hình dáng đủ rõ để gán nhãn. Kích thước tối thiểu đã áp dụng là 20 px ở cả hai chiều trong ảnh gốc.

## So sánh với CARLA

Ảnh AI tăng số tình huống nhìn thấy, đặc biệt là mưa nặng hạt, sương hoặc ngược sáng, người và xe ở ngõ hẹp, và giao thông giờ tan tầm. Cảnh có nhà ống, quầy hàng và xe máy cũng sát ngữ cảnh Việt Nam của đề hơn lô S-01. Mỗi ảnh được sinh độc lập nên góc nhìn, thời tiết và hình dạng vật có thể thay đổi theo cách khó kiểm soát. Khung hình AI chưa cung cấp mask hoặc visibility chuẩn từ trình mô phỏng.

CARLA cho phép đặt tham số và xuất box, mask, visibility từ cùng cảnh mô phỏng. Trong lô này, hình dáng xe buýt và người chính nhất quán, hữu ích khi so độ che theo điều kiện cảnh. Tuy nhiên, lô 30 ảnh ít người thật sự bị che, ít ô tô nhìn được, và tín hiệu mưa thường chỉ thấy qua ánh sáng hoặc mặt đường. Có thể dùng các ảnh AI để bổ sung bối cảnh, sau khi rà chất lượng ảnh và nhãn cho từng khung.
