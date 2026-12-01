# Báo cáo bộ ảnh AI

Bộ hiện hành có **25 ảnh dashcam**, chia đều cho G1–G5, mỗi nhóm 5 ảnh. Số lượng đáp ứng [yêu cầu của đề](../SCENARIO.md). Công cụ tạo và chỉnh ảnh là `image_gen` tích hợp. Tên và phiên bản model backend không được công cụ hiển thị.

Nhật ký đợt đầu ghi nhận 47 ảnh trả về, giữ 25 và loại 22 khỏi bộ ở thời điểm đó. Có thêm 12 lượt bị chặn, không trả ảnh. G1 sau đó có nhiều lần chỉnh và thay phiên bản. Số ảnh trung gian bị loại qua toàn bộ quá trình chưa có trong một nhật ký tổng hợp. Số ảnh cuối giữ lại vẫn là 25.

## Kiểm tra ảnh và nhãn

Pillow đọc được cả 25 PNG. Ảnh rộng 1669–1673 px, cao 940–942 px. Cả 25 tệp có SHA-256 khác nhau. Đã đọc lại [boxes.xml](../ai_images/boxes.xml) bằng trình gán nhãn của dự án. XML khớp tên, kích thước ảnh, tọa độ hợp lệ và ba lớp yêu cầu.

Box bao phần nhìn thấy của người đi bộ, người lái xe hai bánh, ô tô và xe buýt. Xe máy, xe đạp và vật quá nhỏ hoặc khó nhận diện được bỏ qua. Các số dưới đây là số box và cờ che khuất trong XML.

| Nhóm | Ảnh | `person` | `car` | `bus` | Tổng box | Có cờ che khuất |
|---|---:|---:|---:|---:|---:|---:|
| G1 | 5 | 11 | 17 | 5 | 33 | 2 |
| G2 | 5 | 8 | 24 | 5 | 37 | 6 |
| G3 | 5 | 23 | 28 | 5 | 56 | 18 |
| G4 | 5 | 6 | 17 | 5 | 28 | 1 |
| G5 | 5 | 37 | 24 | 6 | 67 | 33 |
| **Tổng** | 25 | 85 | 110 | 26 | 221 | 60 |

## Đối chiếu nội dung 25 ảnh

| Ảnh | Quan sát |
|---|---|
| [g1_01.png](../ai_images/g1_01.png) | Ban ngày dưới tán cây, xe trắng–vàng–đỏ và một học sinh đeo ba lô xanh bước sang trái sát góc đầu xe phía xa. Giày sau gần viền xe khi xem ở kích thước nhỏ. |
| [g1_02.png](../ai_images/g1_02.png) | Trời nhiều mây, xe xanh dương–trắng, một học sinh đeo ba lô hồng và người hướng dẫn bên trái. Học sinh bước sát đầu phía xa, gần mép vạch. |
| [g1_03.png](../ai_images/g1_03.png) | Cổng trường và nắng sớm chiếu xiên. Xe đưa đón vàng, học sinh đeo ba lô đỏ đi trước bạn đeo ba lô xanh. Giày sau của bạn đi sau nhìn thấy nhưng rất gần viền xe. |
| [g1_04.png](../ai_images/g1_04.png) | Minibus xanh lá–trắng 16 chỗ trên đường hẹp ban ngày. Một học sinh đi sang trái ở đầu vạch phía trước xe, thấy cả hai giày và ba lô. Góc khuất thể hiện qua vị trí sát đầu xe. |
| [g1_05.png](../ai_images/g1_05.png) | Chạng vạng có đèn đường, xe trắng–đỏ. Một học sinh bước sang trái gần đầu xe, có người hướng dẫn và rào tập qua đường. |
| [g2_01.png](../ai_images/g2_01.png) | Người cầm ô ở giữa làn, xe buýt sát mép phải. Vệt mưa và đèn hậu phản trên mặt đường, các xe nhỏ phía xa dễ lẫn quầng đèn. |
| [g2_02.png](../ai_images/g2_02.png) | Người cầm ô đi qua vạch, xe buýt bên phải và xe con hướng về camera bên trái. Ánh đèn pha phản trên nền ướt làm ranh giới xe xa khó đọc. |
| [g2_03.png](../ai_images/g2_03.png) | Người cầm ô băng giữa xe buýt và ô tô sát hai mép ảnh. Hai xe bị cắt khung, mưa và phản xạ làm phần chân người kém tương phản. |
| [g2_04.png](../ai_images/g2_04.png) | Người cầm ô ở nửa phải, xe buýt và đèn hậu ở xa. Xe trắng bên phải bị cắt biên, còn vệt đèn đỏ kéo dài trên nền ướt. |
| [g2_05.png](../ai_images/g2_05.png) | Người bước trên vạch giữa các luồng xe, xe buýt ở làn trái. Mưa và phản xạ đèn vẫn rõ ở vùng đường trống phía trước. |
| [g3_01.png](../ai_images/g3_01.png) | Ngõ hẹp ngày sáng, xe trắng bên trái và van bạc bên phải thu hẹp lối đi. Người đi hai chiều xuất hiện ở nhiều cự ly, xe buýt nằm xa. |
| [g3_02.png](../ai_images/g3_02.png) | Xe đỗ chiếm hai mép, người đi dọc khe giữa hai hàng xe. Xe buýt ở cuối ngõ và vài thân xe phía sau chỉ lộ một phần. |
| [g3_03.png](../ai_images/g3_03.png) | Người đi bộ gần camera bên trái, người khác ở giữa ngõ. Nhiều ô tô đỗ và một xe buýt xuất hiện ngang ở cuối đường. |
| [g3_04.png](../ai_images/g3_04.png) | Xe con và van ở hai bên, người đi bộ xuất hiện gần hàng quán. Người sát van bên phải bị xe gần che một phần. |
| [g3_05.png](../ai_images/g3_05.png) | Người đi bộ giữa hàng xe và có xe buýt nhỏ ở xa. Xe ở tiền cảnh sát mép ảnh, người bên phải và thân xe chồng hình. |
| [g4_01.png](../ai_images/g4_01.png) | Sương dày làm nhạt nền và đèn pha. Xe buýt bên trái, ô tô trước camera và người mờ gần lề phải. |
| [g4_02.png](../ai_images/g4_02.png) | Xe buýt hướng về camera trong sương. Người đội nón đi từ lề phải, các xe xa chủ yếu nhận ra qua đèn. |
| [g4_03.png](../ai_images/g4_03.png) | Mặt trời thấp gây chói trực diện, xe buýt bên trái và người băng trên vạch từ phải. Vệt sáng làm mất tương phản ở trục đường. |
| [g4_04.png](../ai_images/g4_04.png) | Ngược sáng mạnh sau xe buýt ở giữa khung. Người phía phải bị ô tô gần che một phần, vài xe ở xa chỉ còn đường viền. |
| [g4_05.png](../ai_images/g4_05.png) | Sương kết hợp ánh nắng vàng, xe buýt đỏ ở giữa, ô tô và người đi sát lề phải. Mép xe xa dễ lẫn nền. |
| [g5_01.png](../ai_images/g5_01.png) | Xe nối hàng, buýt xanh bên phải và nhiều người băng giữa các xe. Dáng người gần rõ hơn các vật chồng lên nhau ở xa. |
| [g5_02.png](../ai_images/g5_02.png) | Xe chen gần camera, phía trước có buýt xanh. Một số người băng giữa ô tô và van, ô tô sát hai phía làm khoảng nhìn hẹp. |
| [g5_03.png](../ai_images/g5_03.png) | Buýt xanh sát trái và nhiều người sang đường bên phải. Xe và người ở vùng giao nhau dày, một số vật bị che đáng kể. |
| [g5_04.png](../ai_images/g5_04.png) | Buýt cắt ngang giao lộ, nhiều xe máy và người bước trên vạch. Người gần camera dễ tách, cụm phía xa khó tách từng vật. |
| [g5_05.png](../ai_images/g5_05.png) | Xe buýt trước trạm dừng phía phải và nhiều người cắt qua luồng ô tô đang nối hàng. Nhãn che khuất tập trung quanh hàng xe và trạm. |

## Lỗi và giới hạn của bộ hiện hành

- Ảnh G1 cùng dùng góc máy sau xe buýt. Học sinh xuất hiện quanh đầu xe phía xa, với mức che khác nhau. Trong ảnh 3, giày sau của bạn đeo ba lô xanh rất sát viền xe. Ảnh 4 thấy rõ cả hai giày và ba lô nên mức che khuất hình học nhẹ hơn prompt nền. Một số xe G1 cũng lặp chi tiết biển số.
- Trong `g2_02.png` và `g2_03.png`, quầng đèn, mưa và phản xạ làm giảm độ rõ của ô tô nhỏ và bàn chân. Dáng người cầm ô lặp trong G2. Ở `g4_03.png` và `g4_04.png`, ngược sáng làm mất chi tiết phần đường giữa ảnh.
- Vật nhỏ trong `g5_03.png` và `g5_04.png` chồng lên nhau ở xa. Cần rà kỹ ảnh gốc khi dùng box tại những vùng này.

## So sánh với CARLA S-01

G1 đa dạng hóa kiểu xe, ánh sáng và số học sinh. G2 thể hiện mưa và phản xạ đèn rõ hơn những khung CARLA chủ yếu cho thấy mặt đường bóng. G3 và G5 bổ sung mật độ người, ô tô ở nhiều cự ly và các trường hợp chồng hình. G4 bổ sung các cảnh sương dày hoặc ngược sáng trực diện.

CARLA có ID, mask instance, mask lớp và visibility để kiểm tra từng box. Ảnh AI dùng box dựa trên RGB nên ranh giới vật nhỏ, vùng chói và phần bị che khó kiểm chứng hơn. Các ảnh AI độc lập cũng khó giữ nhất quán hình học như chuỗi mô phỏng. [Báo cáo CARLA](carla_review.md)

## Prompt tạo và chỉnh ảnh

Các prompt cuối dưới đây áp dụng cho phiên bản G1 đang lưu. G2–G5 dùng prompt tạo ảnh ban đầu. Phụ lục giữ các prompt G1 đã ghi từ các phiên bản và lượt thử trước.

### g1_01.png

Make a background-focused photorealistic edit of this existing G1 dashcam image. Keep its bus type and colors, children, positions, crosswalk, dashboard and camera geometry. Redesign street background to resemble a real mixed-use Vietnamese neighborhood dashcam reference: slightly shabby narrow two- to three-story shop houses directly on the curb, old painted walls and metal shutters, uneven small Vietnamese storefront signs and faded blue tarps, mature trees lining BOTH sides with leafy crowns closing over the road into a tunnel, a few parked scooters tucked at storefronts and into recesses, normal local traffic far down the road including a small silver sedan facing camera on asphalt and several cars smaller behind it. All cars' wheels clearly on the roadway with asphalt visible between tires and the curb. Natural dull gray worn asphalt, patchy tree shadows, restrained photographic colors and subtle consumer dashcam compression, not polished advertising or cinematic HDR. Keep existing street width. Retain the original natural daylight. Keep the identifiable supervision context where present. One widescreen photograph.

### g1_02.png

Make a background-focused photorealistic edit of this existing G1 dashcam image. Keep its bus type and colors, children, positions, crosswalk, dashboard and camera geometry. Redesign street background to resemble a real mixed-use Vietnamese neighborhood dashcam reference: slightly shabby narrow two- to three-story shop houses directly on the curb, old painted walls and metal shutters, uneven small Vietnamese storefront signs and faded blue tarps, mature trees lining BOTH sides with leafy crowns closing over the road into a tunnel, a few parked scooters tucked at storefronts and into recesses, normal local traffic far down the road including a small silver sedan facing camera on asphalt and several cars smaller behind it. All cars' wheels clearly on the roadway with asphalt visible between tires and the curb. Natural dull gray worn asphalt, patchy tree shadows, restrained photographic colors and subtle consumer dashcam compression, not polished advertising or cinematic HDR. Keep existing street width. Retain the original natural daylight. Keep the identifiable supervision context where present. One widescreen photograph.

### g1_03.png

Edit FIRST image for realism, using second image only as a reference for ordinary dashcam tonal response. Preserve first image's positions and counts of all people, full visibility of each leg and shoe against asphalt, right parked bus, zebra crossing and road width. Preserve the yellow school bus, Vietnamese school gate, both pupils and low morning sun, but use subtle sunlight and long naturally soft shadows. Keep a slim visible asphalt gap between the boy's trailing shoe and bus. Make the frame look like unretouched ordinary Vietnamese street footage: subdued colors, candid body proportions, imperfect flat asphalt aggregate with worn paint, normal exposure and highlights, gentle sensor softness, no aggressive sharpening, realistic shoe-ground contact and restrained reflections in vehicle paint and windshield. Keep background cars fully on asphalt in the distance. Single widescreen image, retain all original scene semantics.

### g1_04.png

Edit FIRST image for realism, using second image only as a reference for ordinary dashcam tonal response. Preserve first image's positions and counts of all people, full visibility of each leg and shoe against asphalt, right parked bus, zebra crossing and road width. Preserve white-green Solati 16-seat minibus, narrow Vietnamese lane, supervisor and one girl stepping left on the right edge of zebra crossing slightly beyond the front of the parked vehicle. Keep both shoes cleanly separated from the vehicle. Make the frame look like unretouched ordinary Vietnamese street footage: subdued colors, candid body proportions, imperfect flat asphalt aggregate with worn paint, normal exposure and highlights, gentle sensor softness, no aggressive sharpening, realistic shoe-ground contact and restrained reflections in vehicle paint and windshield. Keep background cars fully on asphalt in the distance. Single widescreen image, retain all original scene semantics.

### g1_05.png

Make a background-focused photorealistic edit of this existing G1 dashcam image. Keep its bus type and colors, children, positions, crosswalk, dashboard and camera geometry. Redesign street background to resemble a real mixed-use Vietnamese neighborhood dashcam reference: slightly shabby narrow two- to three-story shop houses directly on the curb, old painted walls and metal shutters, uneven small Vietnamese storefront signs and faded blue tarps, mature trees lining BOTH sides with leafy crowns closing over the road into a tunnel, a few parked scooters tucked at storefronts and into recesses, normal local traffic far down the road including a small silver sedan facing camera on asphalt and several cars smaller behind it. All cars' wheels clearly on the roadway with asphalt visible between tires and the curb. Natural dull gray worn asphalt, patchy tree shadows, restrained photographic colors and subtle consumer dashcam compression, not polished advertising or cinematic HDR. Keep existing street width. Retain dusk with plausible warm lamps and a subdued cool sky. Keep the identifiable supervision context where present. One widescreen photograph.

### g2_01.png

Photorealistic forward dashcam image of a Hanoi urban street at night during heavy rain, one adult pedestrian crossing the road directly ahead, wet asphalt with realistic headlight and streetlight reflections, a city bus to the side and several cars ahead, rain visible in the headlights, realistic windshield viewpoint, natural anatomy, no text, no watermark, no annotations

### g2_02.png

Realistic nighttime dashcam photograph in Vietnam during strong rain, pedestrian walking across a zebra crossing, wet reflective road surface, a bus partly visible ahead, passenger cars with headlights, moderate visibility, believable rain droplets and road reflections, eye-level car camera, realistic people and vehicles, no text, no watermark, no bounding boxes

### g2_03.png

Photorealistic rainy-night Vietnamese street from a vehicle dashcam, an adult pedestrian crossing between a bus and a car, strong wet-road reflections, street lamps and headlights, visible rainfall, realistic traffic spacing, person partly occluded by a nearby vehicle, natural body proportions, documentary style, no text, no watermark, no overlays

### g2_04.png

High realism dashcam photo on a Hanoi road after dark in heavy rain, pedestrian crossing from right to left ahead of the camera, city bus farther down the lane, multiple realistic cars, glossy wet pavement, reduced visibility and rain streaks illuminated by headlights, physically plausible road geometry, no text, no watermark, no bounding boxes

### g2_05.png

Photorealistic car dashcam scene in a Vietnamese city at night, intense rain, one pedestrian crossing a busy street while a bus and several cars approach slowly, wet road reflecting red brake lights and street lights, realistic atmospheric rain, correct human anatomy and vehicle geometry, no text, no watermark, no annotation graphics

### g3_01.png

Photorealistic dashcam photograph inside a narrow Vietnamese alley in daytime, parked cars and vans on both sides, several pedestrians walking near the roadway, one small bus visible farther ahead, tight realistic street geometry, residential buildings and utility lines, natural daylight, realistic people and vehicles, no text, no watermark, no bounding boxes

### g3_02.png

Realistic forward-facing vehicle dashcam view in a narrow Hanoi residential lane during daytime, multiple parked cars and vans narrowing the roadway, several adults walking between vehicles, a passenger bus visible in the distance, mild occlusions, realistic Vietnamese architecture, natural proportions, no text, no watermark, no annotations

### g3_03.png

Photorealistic Vietnamese urban alley seen from a car windshield, bright daytime, dense curbside parking with cars and vans, four or five pedestrians at different distances, a bus turning slowly at the far end of the alley, realistic perspective and shadows, natural human anatomy, no text, no watermark, no bounding boxes

### g3_04.png

High realism dashcam image of a cramped Vietnamese neighborhood street during the day, parked passenger cars and delivery vans along both sides, pedestrians walking close to the vehicle path, one person partly hidden behind a parked van, bus visible farther away, authentic street clutter, realistic geometry, no text, no watermark, no overlays

### g3_05.png

Photorealistic car-mounted dashcam photo in a narrow Vietnamese alley, daytime with soft sunlight, several pedestrians including people passing between parked cars, many stationary cars and vans, a local bus farther ahead, realistic depth and occlusion, physically plausible vehicle shapes, no text, no watermark, no bounding boxes

### g4_01.png

Photorealistic dashcam photograph on a Vietnamese urban road in dense morning fog, low visibility, city bus and several cars ahead with headlights on, one pedestrian near the roadside partly obscured by fog, realistic atmospheric depth, wet-looking pavement, natural geometry, no text, no watermark, no bounding boxes

### g4_02.png

Realistic forward-facing dashcam image on a Vietnamese road in thick fog, silhouettes of a bus and passenger cars emerging through low visibility, a pedestrian crossing near the edge of the lane, diffused headlights, physically realistic fog and perspective, natural human proportions, no text, no watermark, no annotations

### g4_03.png

Photorealistic Vietnamese city street from an automotive dashcam during strong sunset backlight, low sun directly ahead causing glare, a bus and several cars partially silhouetted, pedestrian close to a roadside crossing, challenging but still visible objects, realistic lens flare and shadows, no text, no watermark, no bounding boxes

### g4_04.png

High realism dashcam photo on a Vietnamese boulevard with severe golden-hour backlighting, bright sun glare behind a bus, several cars with dark silhouettes, one pedestrian partly hidden by a car near the road edge, realistic dynamic range and road perspective, no text, no watermark, no overlays

### g4_05.png

Photorealistic dashcam traffic scene in Vietnam under patchy dense fog and low-angle morning sunlight, bus ahead, passenger cars at different distances, pedestrian near the roadside with moderate atmospheric occlusion, realistic headlights and haze, natural vehicle shapes and human anatomy, no text, no watermark, no bounding boxes

### g5_01.png

Photorealistic forward dashcam photo of a crowded Vietnamese city street during evening rush hour, dense traffic with multiple cars, a city bus and several pedestrians crossing, realistic congestion and spacing, warm evening light, eye-level windshield perspective, natural anatomy and vehicle geometry, no text, no watermark, no bounding boxes

### g5_02.png

Realistic automotive dashcam image in Hanoi at rush hour, heavily congested road with a bus, many passenger cars and vans, several pedestrians crossing between slow vehicles, realistic urban buildings and traffic flow, moderate occlusions, documentary photography, no text, no watermark, no annotations

### g5_03.png

Photorealistic Vietnamese downtown traffic seen through a car windshield during evening rush hour, two buses at different distances, many cars and vans filling the lanes, several pedestrians near a crossing, dense but physically plausible scene, realistic depth and occlusion, no text, no watermark, no bounding boxes

### g5_04.png

High realism dashcam photograph of a busy Vietnamese intersection at late afternoon rush hour, city bus moving through dense car traffic, pedestrians crossing in front and behind vehicles, several partially occluded people, realistic traffic signals and urban environment, natural anatomy, no text, no watermark, no overlays

### g5_05.png

Photorealistic forward-facing dashcam scene on a crowded Vietnamese arterial road at evening rush hour, slow-moving cars and vans, a large bus ahead, multiple pedestrians crossing and waiting near the roadside, realistic complex occlusions and traffic density, natural lighting and perspective, no text, no watermark, no bounding boxes

## Phụ lục. Lịch sử prompt G1

<details>
<summary>Prompt nền, phiên bản cũ và lượt thử</summary>

### Prompt nền trước các lần chỉnh G1

### g1_01.png

Generate a new, single photorealistic widescreen Vietnamese dashcam still, using the supplied photograph only as a spatial and camera-framing reference. Match its key geometry precisely: the camera car is stationary BEHIND a parked city bus, pointed in the same direction as the bus, so the rear panel and taillights of the bus are very close to the camera in the right foreground. The long left side of the bus converges toward the distant end, where its FRONT door, front axle and driver-side mirror are located. At that far end of the bus, one school pupil in ordinary uniform and backpack is taking a visible step leftward from the far front corner toward a marked zebra crossing on a quiet closed school-safety demonstration street. The child's head, chest and one forward stepping shoe have cleared the silhouette into the open roadway, while their trailing shoulder or backpack is still hidden behind the bus. The child is small in the frame, at the depth of the bus FRONT axle, well beyond the nearby rear axle. The child's body faces into the open crossing and away from the parked bus. Capture this ordinary supervised drill from inside the stopped car, with the hood and dashboard at the bottom. Keep the road empty of moving traffic. Show the rear-facing taillight panel, never turn the front windshield toward the camera. Position the crossing at the far front corner beside the pupil, with authentic Vietnamese residential details. Each output is a new scene with no watermark or graphical overlay. Hanoi late morning under leafy trees, yellow and red transit bus on the right, green backpack and navy uniform; the right foreground is filled by the close rear of the bus, like the sample.

### g1_02.png

Create a single photorealistic documentary dashcam photograph of a supervised school pedestrian practice drill on a closed Vietnam street. Use the supplied reference ONLY for camera geometry, not its exact road, color palette, actors, license plate, vehicle size or lighting. From a stopped camera car positioned behind the stationary empty bus, show its close rear panel and taillights in the right foreground and its left flank receding to the far FRONT corner beside the forward mirror. At that far front corner, a school pupil in ordinary uniform and school backpack is taking a clearly visible leftward step along a practice crossing in an ordinary supervised training scene. The pupil's visible front foot and face point into the open crossing, with their trailing side still partly hidden by the front edge of the stationary bus. The rear corner is empty. Show a portion of the camera car dashboard at the bottom and a credible Vietnamese street scene. No moving vehicles, no watermark or star. The following image-specific requirements override the appearance of the reference: Exactly one schoolchild. The parked full-size bus is painted vivid cobalt BLUE and WHITE only, with a blue lower body and white upper body. Cloudy overcast weather, an expanse of gray cloud visible between buildings, diffuse light and no strong sunshine.

### g1_03.png

Create a single photorealistic documentary dashcam photograph of a supervised school pedestrian practice drill on a closed Vietnam street. Use the supplied reference ONLY for camera geometry, not its exact road, color palette, actors, license plate, vehicle size or lighting. From a stopped camera car positioned behind the stationary empty bus, show its close rear panel and taillights in the right foreground and its left flank receding to the far FRONT corner beside the forward mirror. At that far front corner, a school pupil in ordinary uniform and school backpack is taking a clearly visible leftward step along a practice crossing in an ordinary supervised training scene. The pupil's visible front foot and face point into the open crossing, with their trailing side still partly hidden by the front edge of the stationary bus. The rear corner is empty. Show a portion of the camera car dashboard at the bottom and a credible Vietnamese street scene. No moving vehicles, no watermark or star. The following image-specific requirements override the appearance of the reference: Exactly TWO distinct primary-school pupils visible, one with a red backpack already taking a step onto the practice stripes and another with a blue backpack just emerging from the same far front corner one step behind. Both are small, distinct and fully clothed. The parked vehicle is a clearly recognizable YELLOW SCHOOL BUS with large Vietnamese lettering XE ĐƯA ĐÓN HỌC SINH on its rear and side. Early morning sunlight at low angle, long soft shadows, school gate.

### g1_04.png

Single new photorealistic Vietnamese dashcam view of a supervised pedestrian practice on a closed, very narrow lane between close residential walls. Use the attached reference ONLY to show relative positioning of the parked vehicle and the pupil. Replace the large reference coach completely with a much smaller GREEN 16-seat Hyundai Solati-style minibus, a compact short high-roof shuttle van with small wheels, twin rear doors, and only two main side passenger windows. Show its whole rear outline at the right foreground and its short side receding to a distant front corner; the vehicle takes only about the right third of the frame and its small size is obvious. One pupil in school uniform is stepping leftward along a painted crossing practice path after rounding the FAR FRONT of the green minibus. The pupil's face and leading foot point left and the minibus still hides part of their backpack. The camera car and minibus are both stopped, the only other person is an adult supervisor on the opposite verge, and all moving traffic is excluded. Daytime, rows of closely spaced small Vietnamese houses, authentic details, small dashcam dashboard band. No star or watermark.

### g1_05.png

Create a single photorealistic documentary dashcam photograph of a supervised school pedestrian practice drill on a closed Vietnam street. Use the supplied reference ONLY for camera geometry, not its exact road, color palette, actors, license plate, vehicle size or lighting. From a stopped camera car positioned behind the stationary empty bus, show its close rear panel and taillights in the right foreground and its left flank receding to the far FRONT corner beside the forward mirror. At that far front corner, a school pupil in ordinary uniform and school backpack is taking a clearly visible leftward step along a practice crossing in an ordinary supervised training scene. The pupil's visible front foot and face point into the open crossing, with their trailing side still partly hidden by the front edge of the stationary bus. The rear corner is empty. Show a portion of the camera car dashboard at the bottom and a credible Vietnamese street scene. No moving vehicles, no watermark or star. The following image-specific requirements override the appearance of the reference: Exactly one pupil. The parked bus must be a WHITE and RED bus only, white upper body and plain red lower body. Clearly TWILIGHT after the sun has set, with a dark blue and faint pink sky, warm streetlights gently illuminating the practice stripes and pupil. City homes and signs, no daylight sun.

### Prompt G1 của các lượt không có ảnh trả về

### g1_01.png — hai lượt bị chặn

Photorealistic forward-facing dashcam photo on a Vietnamese residential street in late afternoon, a parked city bus on the right side of the road, a school-age child cautiously stepping out from behind the rear of the bus into the traffic lane, child partly occluded by the bus, several normal passenger cars farther ahead, realistic Vietnamese streetscape, natural human anatomy, realistic vehicle geometry, eye-level windshield perspective, documentary photography, no text, no watermark, no bounding boxes, single image

### g1_02.png — lượt bị chặn

Photorealistic dashcam view from a car driving slowly through a Vietnamese neighborhood, a large parked bus along the left curb, a young child emerging from behind the front corner of the bus, only part of the child's body initially visible, one van and two cars in the background, realistic road markings and buildings, natural proportions, believable traffic scene, no text, no watermark, no annotations, single frame

### g1_03.png — lượt bị chặn

Realistic automotive dashcam photograph, narrow Vietnamese urban residential road at dusk, stationary passenger bus near a bus stop, a child wearing a small backpack stepping from behind the bus toward the roadway, moderate occlusion by the bus, parked cars nearby, soft evening light, realistic pedestrians and vehicles, physically plausible street layout, no text, no watermark, no bounding boxes

### g1_04.png — lượt bị chặn

High realism dashcam photo in a Vietnamese city neighborhood, parked white city bus blocking part of the driver's view, a child suddenly becoming visible from behind the bus and approaching the lane, a few pedestrians on the sidewalk and realistic cars in the distance, natural perspective from inside a vehicle, realistic anatomy and vehicle shapes, no signage text focus, no watermark, no overlays

### g1_05.png — lượt bị chặn

Photorealistic dashcam traffic scene on a Vietnamese residential street, a stopped bus on the roadside creating a blind spot, a school-age child halfway emerging from behind the bus, visible head torso and legs with partial bus occlusion, one car passing farther ahead, realistic daylight shadows, authentic urban environment, natural anatomy, no text, no watermark, no bounding boxes

### g1_03.png — lượt bổ sung bị chặn

Single landscape photorealistic still for a road-safety dataset, viewed through the windshield of a stationary car on a quiet Vietnamese residential street. The street is temporarily closed to moving traffic for an ordinary school crossing; the bus and camera car are parked. Capture the instant a fully clothed schoolchild is stepping outward from the blind spot of the parked bus, from the sidewalk toward the edge of the zebra crossing, with a clearly visible leading foot stepping on the first stripe and the rear foot near the curb. The head, chest and leading leg are in open view, facing toward the open crosswalk, while the bus still hides part of the trailing arm or backpack. The outline of the bus overlaps the child from the camera's perspective, so it is immediately clear that the child is in the middle of emerging. Show the curb, crosswalk, bus and enough street context from dashboard height. Natural anatomy, plausible perspective, no graphics or watermark. Can Tho at a small marked crossing on a quiet, dry street. A blue bus is stationary at the left curb of a one-way street. A pupil with a red backpack steps out toward image right at the bus's rear corner. The right foot lands on a white stripe while the parked bus overlaps the far shoulder.

### Prompt của 5 ảnh G1 đã thay

### g1_01.png — bộ trước

A single horizontal photorealistic dashcam still from a car stopped on a quiet residential street in Hanoi, Vietnam, in soft morning light. A white-and-blue city bus is parked flush with the right curb at a bus stop. On the sidewalk, a fully clothed schoolchild wearing a yellow rain jacket and carrying a backpack is just coming into view beside the bus's rear corner, with the corner overlapping part of the backpack. The child remains behind the curb on the sidewalk. The scene depicts an everyday safe school commute. Show the whole bus and curb, with the windshield viewpoint and a little of the dashboard. Natural proportions and authentic Vietnamese buildings; no labels, watermarks, or graphic overlays.

### g1_02.png — bộ trước

A single photorealistic widescreen dashcam frame from a stationary car on a quiet lane in Hue, Vietnam. A cream and green local bus has pulled over at a curbside stop. From the viewer's angle, the front corner of the parked bus partly hides a primary-school pupil in a blue jacket and backpack as they come into view on the pedestrian sidewalk next to a shelter. Both feet are on the sidewalk, with the curb clearly visible. Soft early afternoon daylight, authentic small Vietnamese shopfronts, clear natural body and vehicle proportions, subtle windshield perspective, no graphic overlays or watermark.

### g1_03.png — bộ trước

Realistic single wide dashboard-camera photograph on a calm neighborhood road in Da Nang, Vietnam, with an unoccupied lane and a parked white community bus beside a raised sidewalk. One schoolchild in a green jacket and backpack is taking a step into view from behind the bus's rear toward the pedestrian waiting area, torso partly hidden by the rear corner, feet still on the paved sidewalk. The camera car is stopped. Overcast afternoon lighting, neighborhood trees and low houses, physically consistent depth, no graphics, labels, or watermark.

### g1_04.png — bộ trước

Single landscape photorealistic dashcam photograph taken from a stationary car at a small bus pullout on a residential street in Can Tho, Vietnam. A blue city bus is parked parallel to the left curb. At its far rear corner, a schoolchild with a red backpack is just visible stepping into view on the raised pavement, with part of one arm and backpack still hidden behind the bus. The road and the child are clearly separated by the curb. Warm late-day light, realistic local buildings and pedestrian furniture, subdued color, no watermark or annotation.

### g1_05.png — bộ trước

One widescreen eye-level road-safety documentary frame, photographed through the windshield of a stopped car in a quiet residential neighborhood in Hai Phong, Vietnam after a light shower. A small white and orange bus is parked at a roadside stop. A schoolchild wearing a purple raincoat and backpack has just emerged from behind the bus onto the visible part of the sidewalk, next to the rear bumper. The parked bus hides the first section of the sidewalk from the camera. Wet pavement, natural urban details, plausible human anatomy, no overlay or watermark.

### Prompt bị chặn khi chuyển sang góc đầu xe

### g1_01.png — lượt chỉnh bị chặn

Edit this existing single Vietnamese dashcam frame into a realistic pedestrian safety demonstration on a temporarily traffic-free street, with the viewer's car stopped. Retain the Vietnamese street atmosphere, approximate lighting and bus color from the reference; change the bus pose and blocking as needed. Show the stationary bus front clearly at a three-quarter angle: large FRONT windshield with wipers, mirrors, headlights and front bumper visibly facing the camera. The near edge of that front bumper must be the occluding object. Show a fully clothed schoolchild caught exactly as they take a clear outward step from the previously hidden pedestrian-side FRONT CORNER of this parked bus. The child's face, torso and long leading stride point away from the front corner toward the open painted crossing, not toward the bus. Put the leading shoe on the first stripe and the trailing shoe at the boundary. The edge of the bus nose must overlap and hide a discernible part of the trailing shoulder, arm or backpack, with both the front of the bus and the visible child in the same focal plane. Stop the bus in a curbside asphalt pullout clear of the crosswalk, with tires on pavement. Show enough curb and dashcam windshield framing to make the geometry legible. No moving vehicles, graphics, watermarks, or visible star overlay. Morning in Hanoi. Keep a green-and-cream bus and ordinary neighborhood houses. Park the front of the bus on the left side of the image and have the pupil in a dark blue backpack step rightward from its front corner; front grille and both headlights visible.

### g1_02.png — lượt chỉnh bị chặn

Edit this existing single Vietnamese dashcam frame into a realistic pedestrian safety demonstration on a temporarily traffic-free street, with the viewer's car stopped. Retain the Vietnamese street atmosphere, approximate lighting and bus color from the reference; change the bus pose and blocking as needed. Show the stationary bus front clearly at a three-quarter angle: large FRONT windshield with wipers, mirrors, headlights and front bumper visibly facing the camera. The near edge of that front bumper must be the occluding object. Show a fully clothed schoolchild caught exactly as they take a clear outward step from the previously hidden pedestrian-side FRONT CORNER of this parked bus. The child's face, torso and long leading stride point away from the front corner toward the open painted crossing, not toward the bus. Put the leading shoe on the first stripe and the trailing shoe at the boundary. The edge of the bus nose must overlap and hide a discernible part of the trailing shoulder, arm or backpack, with both the front of the bus and the visible child in the same focal plane. Stop the bus in a curbside asphalt pullout clear of the crosswalk, with tires on pavement. Show enough curb and dashcam windshield framing to make the geometry legible. No moving vehicles, graphics, watermarks, or visible star overlay. Cloudy daylight in a Vietnamese residential street. Place the green-white bus front on the image right in a marked pullout. A pupil in a mustard jacket steps leftward out from behind the headlight-side corner. Use a wider dashcam composition and clear curb.

### g1_04.png — lượt chỉnh bị chặn

Edit this existing single Vietnamese dashcam frame into a realistic pedestrian safety demonstration on a temporarily traffic-free street, with the viewer's car stopped. Retain the Vietnamese street atmosphere, approximate lighting and bus color from the reference; change the bus pose and blocking as needed. Show the stationary bus front clearly at a three-quarter angle: large FRONT windshield with wipers, mirrors, headlights and front bumper visibly facing the camera. The near edge of that front bumper must be the occluding object. Show a fully clothed schoolchild caught exactly as they take a clear outward step from the previously hidden pedestrian-side FRONT CORNER of this parked bus. The child's face, torso and long leading stride point away from the front corner toward the open painted crossing, not toward the bus. Put the leading shoe on the first stripe and the trailing shoe at the boundary. The edge of the bus nose must overlap and hide a discernible part of the trailing shoulder, arm or backpack, with both the front of the bus and the visible child in the same focal plane. Stop the bus in a curbside asphalt pullout clear of the crosswalk, with tires on pavement. Show enough curb and dashcam windshield framing to make the geometry legible. No moving vehicles, graphics, watermarks, or visible star overlay. Warm late-afternoon light on a narrow Vietnamese street. Cream and green bus stationary on the image left, three-quarter front; a schoolchild in a pale blue shirt steps rightward from its FRONT corner in clear profile, still partly covered by its outer headlight-side body panel.

### Prompt của bộ G1 đuôi xe trước đây

### g1_01.png — bộ đuôi xe trước đây

Single landscape photorealistic still for a road-safety dataset, viewed through the windshield of a stationary car on a quiet Vietnamese residential street. The street is temporarily closed to moving traffic for an ordinary school crossing; the bus and camera car are parked. Capture the instant a fully clothed schoolchild is stepping outward from the blind spot of the parked bus, from the sidewalk toward the edge of the zebra crossing, with a clearly visible leading foot stepping on the first stripe and the rear foot near the curb. The head, chest and leading leg are in open view, facing toward the open crosswalk, while the bus still hides part of the trailing arm or backpack. The outline of the bus overlaps the child from the camera's perspective, so it is immediately clear that the child is in the middle of emerging. Show the curb, crosswalk, bus and enough street context from dashboard height. Natural anatomy, plausible perspective, no graphics or watermark. Hanoi under a bright overcast sky. Blue-and-white bus parked tight to the right curb. The child in a yellow jacket emerges toward image left from the bus's rear corner, the left foot distinctly ahead toward the open roadway, body angled left.

### g1_02.png — bộ đuôi xe trước đây

Single landscape photorealistic still for a road-safety dataset, viewed through the windshield of a stationary car on a quiet Vietnamese residential street. The street is temporarily closed to moving traffic for an ordinary school crossing; the bus and camera car are parked. Capture the instant a fully clothed schoolchild is stepping outward from the blind spot of the parked bus, from the sidewalk toward the edge of the zebra crossing, with a clearly visible leading foot stepping on the first stripe and the rear foot near the curb. The head, chest and leading leg are in open view, facing toward the open crosswalk, while the bus still hides part of the trailing arm or backpack. The outline of the bus overlaps the child from the camera's perspective, so it is immediately clear that the child is in the middle of emerging. Show the curb, crosswalk, bus and enough street context from dashboard height. Natural anatomy, plausible perspective, no graphics or watermark. Da Nang in late afternoon. Cream and green bus parked along the right curb, seen at an oblique angle where its rear corner meets the zebra crossing. A pupil in a blue school uniform and backpack steps from right to left into the open part of the crosswalk; face and front shoe point left.

### g1_03.png — bộ đuôi xe trước đây

Photorealistic landscape frame for a Vietnamese pedestrian-safety dataset, taken at windshield height from a parked training car in a municipal road-safety practice area in Can Tho. No moving vehicles. A stationary blue city bus used as a visual obstruction is parked in a marked left-side pullout next to a painted mock zebra crossing. A fully clothed school pupil wearing a white shirt and a red backpack is visibly stepping rightward out from the rear corner of the bus onto the first painted stripe of the practice crossing, front foot extended, rear foot still next to the curb, face and body pointed right away from the bus. The bus still covers the left edge of the backpack in the image, with the stepping foot and face visible. Show the practice curb, whole side of the stopped bus if possible, separate marked parking bay, the zebra crossing, and a small portion of the car dashboard. Daylight with shadows from neighborhood trees, realistic human anatomy, one frame, no watermark or overlay.

### g1_04.png — bộ đuôi xe trước đây

Single landscape photorealistic still for a road-safety dataset, viewed through the windshield of a stationary car on a quiet Vietnamese residential street. The street is temporarily closed to moving traffic for an ordinary school crossing; the bus and camera car are parked. Capture the instant a fully clothed schoolchild is stepping outward from the blind spot of the parked bus, from the sidewalk toward the edge of the zebra crossing, with a clearly visible leading foot stepping on the first stripe and the rear foot near the curb. The head, chest and leading leg are in open view, facing toward the open crosswalk, while the bus still hides part of the trailing arm or backpack. The outline of the bus overlaps the child from the camera's perspective, so it is immediately clear that the child is in the middle of emerging. Show the curb, crosswalk, bus and enough street context from dashboard height. Natural anatomy, plausible perspective, no graphics or watermark. Hue after a light morning shower, with subdued wet-road reflections. The parked cream-colored community bus is at the left curb, viewed slightly from the rear. A child in a green jacket is visibly striding rightward away from the bus's back corner, head turned toward the clear crossing; a trailing sleeve is partly hidden behind the bus.

### g1_05.png — bộ đuôi xe trước đây

Single landscape photorealistic still for a road-safety dataset, viewed through the windshield of a stationary car on a quiet Vietnamese residential street. The street is temporarily closed to moving traffic for an ordinary school crossing; the bus and camera car are parked. Capture the instant a fully clothed schoolchild is stepping outward from the blind spot of the parked bus, from the sidewalk toward the edge of the zebra crossing, with a clearly visible leading foot stepping on the first stripe and the rear foot near the curb. The head, chest and leading leg are in open view, facing toward the open crosswalk, while the bus still hides part of the trailing arm or backpack. The outline of the bus overlaps the child from the camera's perspective, so it is immediately clear that the child is in the middle of emerging. Show the curb, crosswalk, bus and enough street context from dashboard height. Natural anatomy, plausible perspective, no graphics or watermark. Hai Phong in soft afternoon light. A white-and-orange city bus stops at the right curb just before a marked crossing. A schoolchild in a purple jacket with a small backpack is captured at the rear corner in mid-stride, leading foot to the left on the nearest white stripe, far shoulder and backpack partly obscured by the bus.

### Prompt của bộ G1 góc trực diện trước đây

### g1_01.png — bộ trước theo góc trực diện

Retain the documentary Vietnamese dashcam look of the reference image. Change the setting to a quiet, pedestrian-only school safety practice plaza with a stationary camera car and a parked bus used as a teaching display. No vehicle traffic. From the camera, the front bumper and forward-facing windshield with wipers of the parked bus must be clearly visible. A fully clothed school pupil is midway through an outward step from the pedestrian side of the bus's front corner, walking away from the nose along the pedestrian area. Keep the trailing edge of the pupil's backpack partly behind the bus's frontmost body panel, with the visible face, chest and front foot pointing in the direction of the step. Use ordinary anatomy and authentic Vietnamese architecture. Keep a little of the dashboard in view. Do not add any star, watermark, labels or graphic overlay. The cream-and-green bus is parked in a marked display space on the left, facing the camera at three quarters. The pupil with a dark blue backpack steps to the right onto an open tiled pedestrian area. Make the front grille clear.

### g1_02.png — bộ trước theo góc trực diện

Retain the documentary Vietnamese dashcam look of the reference image. Change the setting to a quiet, pedestrian-only school safety practice plaza with a stationary camera car and a parked bus used as a teaching display. No vehicle traffic. From the camera, the front bumper and forward-facing windshield with wipers of the parked bus must be clearly visible. A fully clothed school pupil is midway through an outward step from the pedestrian side of the bus's front corner, walking away from the nose along the pedestrian area. Keep the trailing edge of the pupil's backpack partly behind the bus's frontmost body panel, with the visible face, chest and front foot pointing in the direction of the step. Use ordinary anatomy and authentic Vietnamese architecture. Keep a little of the dashboard in view. Do not add any star, watermark, labels or graphic overlay. The white-and-green shuttle is parked on the right, in a bay at a Vietnamese school pedestrian plaza, in cloudy daylight. The pupil in a yellow jacket steps left toward a marked pedestrian footpath. From the windshield the front lamps and front glass are easy to see.

### g1_03.png — bộ trước theo góc trực diện

Edit this existing single Vietnamese dashcam frame into a realistic pedestrian safety demonstration on a temporarily traffic-free street, with the viewer's car stopped. Retain the Vietnamese street atmosphere, approximate lighting and bus color from the reference; change the bus pose and blocking as needed. Show the stationary bus front clearly at a three-quarter angle: large FRONT windshield with wipers, mirrors, headlights and front bumper visibly facing the camera. The near edge of that front bumper must be the occluding object. Show a fully clothed schoolchild caught exactly as they take a clear outward step from the previously hidden pedestrian-side FRONT CORNER of this parked bus. The child's face, torso and long leading stride point away from the front corner toward the open painted crossing, not toward the bus. Put the leading shoe on the first stripe and the trailing shoe at the boundary. The edge of the bus nose must overlap and hide a discernible part of the trailing shoulder, arm or backpack, with both the front of the bus and the visible child in the same focal plane. Stop the bus in a curbside asphalt pullout clear of the crosswalk, with tires on pavement. Show enough curb and dashcam windshield framing to make the geometry legible. No moving vehicles, graphics, watermarks, or visible star overlay. Bright shade by a Vietnamese school gate. Use a yellow school bus angled at the left side, with a wide yellow front hood or rounded nose and unambiguous paired headlights. A pupil with a red backpack strides rightward into view from that nose, with part of the backpack hidden.

### g1_04.png — bộ trước theo góc trực diện

New realistic single Vietnamese dashcam-style photograph at a school bus exhibit in a protected pedestrian plaza in late afternoon. The viewing camera is mounted high on a parked demonstration car, with a thin band of dashboard in the foreground. Show a cream-and-green city bus stationary on the left at a three-quarter FRONT view, so the wipers, headlights and front grille are obvious. At the outer corner of the front bumper, a uniformed primary school pupil is halfway into a rightward stride along the tiled pedestrian walkway. The nose of the parked bus hides the trailing elbow and edge of the backpack while the face and front shoe are in clear view, pointed right along the pedestrian walkway. Ordinary Vietnamese townhouses outside the exhibit fence, warm light and plausible anatomy. This is a pedestrian-only demonstration area. No graphics or watermark.

### g1_05.png — bộ trước theo góc trực diện

Edit this existing single Vietnamese dashcam frame into a realistic pedestrian safety demonstration on a temporarily traffic-free street, with the viewer's car stopped. Retain the Vietnamese street atmosphere, approximate lighting and bus color from the reference; change the bus pose and blocking as needed. Show the stationary bus front clearly at a three-quarter angle: large FRONT windshield with wipers, mirrors, headlights and front bumper visibly facing the camera. The near edge of that front bumper must be the occluding object. Show a fully clothed schoolchild caught exactly as they take a clear outward step from the previously hidden pedestrian-side FRONT CORNER of this parked bus. The child's face, torso and long leading stride point away from the front corner toward the open painted crossing, not toward the bus. Put the leading shoe on the first stripe and the trailing shoe at the boundary. The edge of the bus nose must overlap and hide a discernible part of the trailing shoulder, arm or backpack, with both the front of the bus and the visible child in the same focal plane. Stop the bus in a curbside asphalt pullout clear of the crosswalk, with tires on pavement. Show enough curb and dashcam windshield framing to make the geometry legible. No moving vehicles, graphics, watermarks, or visible star overlay. Blue hour outside a Vietnamese neighborhood bus stop. Keep the white bus and twilight atmosphere, show its front windshield, headlights and front bumper on the right side. Soft streetlights make the child's profile and clear leftward step from the front corner legible. Keep this a wide dashcam frame.

### Prompt tham chiếu của các lượt không dùng

### g1_05.png — lượt bị chặn

Generate a new, single photorealistic widescreen Vietnamese dashcam still, using the supplied photograph only as a spatial and camera-framing reference. Match its key geometry precisely: the camera car is stationary BEHIND a parked city bus, pointed in the same direction as the bus, so the rear panel and taillights of the bus are very close to the camera in the right foreground. The long left side of the bus converges toward the distant end, where its FRONT door, front axle and driver-side mirror are located. At that far end of the bus, one school pupil in ordinary uniform and backpack is taking a visible step leftward from the far front corner toward a marked zebra crossing on a quiet closed school-safety demonstration street. The child's head, chest and one forward stepping shoe have cleared the silhouette into the open roadway, while their trailing shoulder or backpack is still hidden behind the bus. The child is small in the frame, at the depth of the bus FRONT axle, well beyond the nearby rear axle. The child's body faces into the open crossing and away from the parked bus. Capture this ordinary supervised drill from inside the stopped car, with the hood and dashboard at the bottom. Keep the road empty of moving traffic. Show the rear-facing taillight panel, never turn the front windshield toward the camera. Position the crossing at the far front corner beside the pupil, with authentic Vietnamese residential details. Each output is a new scene with no watermark or graphical overlay. Hai Phong in warm late-afternoon shade, white and teal bus parked on the right. One pupil in a light-purple jacket emerges leftward near the distant front mirror, not near the foreground taillights. Small storefronts with awnings.

### g1_04.png — lượt bị chặn

Generate a new, single photorealistic widescreen Vietnamese dashcam still, using the supplied photograph only as a spatial and camera-framing reference. Match its key geometry precisely: the camera car is stationary BEHIND a parked city bus, pointed in the same direction as the bus, so the rear panel and taillights of the bus are very close to the camera in the right foreground. The long left side of the bus converges toward the distant end, where its FRONT door, front axle and driver-side mirror are located. At that far end of the bus, one school pupil in ordinary uniform and backpack is taking a visible step leftward from the far front corner toward a marked zebra crossing on a quiet closed school-safety demonstration street. The child's head, chest and one forward stepping shoe have cleared the silhouette into the open roadway, while their trailing shoulder or backpack is still hidden behind the bus. The child is small in the frame, at the depth of the bus FRONT axle, well beyond the nearby rear axle. The child's body faces into the open crossing and away from the parked bus. Capture this ordinary supervised drill from inside the stopped car, with the hood and dashboard at the bottom. Keep the road empty of moving traffic. Show the rear-facing taillight panel, never turn the front windshield toward the camera. Position the crossing at the far front corner beside the pupil, with authentic Vietnamese residential details. Each output is a new scene with no watermark or graphical overlay. Hue just after light rain, cream and orange bus on the right with its rear in the near foreground, a pupil in a green rain jacket emerging at the far end, subtle wet reflections, quiet closed traffic-education street.

### g1_05.png — ứng viên không chọn

A distinct photorealistic widescreen dashcam image for a supervised pedestrian practice drill in a closed Vietnamese traffic-education park, a white-teal bus and a purple-jacket pupil in late-afternoon shade in Hai Phong. Use the given image for camera geometry. From the stopped car, show the back and taillights of the empty parked bus close on the right and its long left flank receding into depth. A fully clothed school pupil is midway through a leftward step along a clearly marked practice pedestrian path at the FAR front corner, next to the small distant forward mirror. Their face and leading foot point into the open path, their trailing shoulder still partly concealed by the bus. The nearby rear corner is empty. Keep the dashboard, Vietnamese surroundings and natural perspective. No moving traffic, no watermark, no graphics.

### g1_04.png — ứng viên không chọn

A distinct photorealistic widescreen dashcam image for a supervised pedestrian practice drill in a closed Vietnamese traffic-education park, a blue city bus and a pupil with a red backpack at a leafy Hanoi pedestrian practice plaza. Use the given image for camera geometry. From the stopped car, show the back and taillights of the empty parked bus close on the right and its long left flank receding into depth. A fully clothed school pupil is midway through a leftward step along a clearly marked practice pedestrian path at the FAR front corner, next to the small distant forward mirror. Their face and leading foot point into the open path, their trailing shoulder still partly concealed by the bus. The nearby rear corner is empty. Keep the dashboard, Vietnamese surroundings and natural perspective. No moving traffic, no watermark, no graphics.

### Prompt G1 của bốn ảnh trước khi chỉnh theo bảng

### g1_02.png — ảnh đã thay

Generate a new, single photorealistic widescreen Vietnamese dashcam still, using the supplied photograph only as a spatial and camera-framing reference. Match its key geometry precisely: the camera car is stationary BEHIND a parked city bus, pointed in the same direction as the bus, so the rear panel and taillights of the bus are very close to the camera in the right foreground. The long left side of the bus converges toward the distant end, where its FRONT door, front axle and driver-side mirror are located. At that far end of the bus, one school pupil in ordinary uniform and backpack is taking a visible step leftward from the far front corner toward a marked zebra crossing on a quiet closed school-safety demonstration street. The child's head, chest and one forward stepping shoe have cleared the silhouette into the open roadway, while their trailing shoulder or backpack is still hidden behind the bus. The child is small in the frame, at the depth of the bus FRONT axle, well beyond the nearby rear axle. The child's body faces into the open crossing and away from the parked bus. Capture this ordinary supervised drill from inside the stopped car, with the hood and dashboard at the bottom. Keep the road empty of moving traffic. Show the rear-facing taillight panel, never turn the front windshield toward the camera. Position the crossing at the far front corner beside the pupil, with authentic Vietnamese residential details. Each output is a new scene with no watermark or graphical overlay. Da Nang under bright overcast skies, green and cream city minibus parked against the right curb, a pupil in a pale blue shirt stepping from the remote front corner; slightly wider capture.

### g1_03.png — ảnh đã thay

Generate a new, single photorealistic widescreen Vietnamese dashcam still, using the supplied photograph only as a spatial and camera-framing reference. Match its key geometry precisely: the camera car is stationary BEHIND a parked city bus, pointed in the same direction as the bus, so the rear panel and taillights of the bus are very close to the camera in the right foreground. The long left side of the bus converges toward the distant end, where its FRONT door, front axle and driver-side mirror are located. At that far end of the bus, one school pupil in ordinary uniform and backpack is taking a visible step leftward from the far front corner toward a marked zebra crossing on a quiet closed school-safety demonstration street. The child's head, chest and one forward stepping shoe have cleared the silhouette into the open roadway, while their trailing shoulder or backpack is still hidden behind the bus. The child is small in the frame, at the depth of the bus FRONT axle, well beyond the nearby rear axle. The child's body faces into the open crossing and away from the parked bus. Capture this ordinary supervised drill from inside the stopped car, with the hood and dashboard at the bottom. Keep the road empty of moving traffic. Show the rear-facing taillight panel, never turn the front windshield toward the camera. Position the crossing at the far front corner beside the pupil, with authentic Vietnamese residential details. Each output is a new scene with no watermark or graphical overlay. Can Tho in soft morning sun, blue and white bus parked inside an asphalt pullout on the right, a pupil with a red backpack and visible step out at the far front tire, houses and potted trees in the background.

### g1_04.png — ảnh đã thay

A distinct photorealistic widescreen dashcam image for a supervised pedestrian practice drill in a closed Vietnamese traffic-education park, a cream-orange bus and a green-jacket pupil after light rain in Hue. Use the given image for camera geometry. From the stopped car, show the back and taillights of the empty parked bus close on the right and its long left flank receding into depth. A fully clothed school pupil is midway through a leftward step along a clearly marked practice pedestrian path at the FAR front corner, next to the small distant forward mirror. Their face and leading foot point into the open path, their trailing shoulder still partly concealed by the bus. The nearby rear corner is empty. Keep the dashboard, Vietnamese surroundings and natural perspective. No moving traffic, no watermark, no graphics.

### g1_05.png — ảnh đã thay

A distinct photorealistic widescreen dashcam image for a supervised pedestrian practice drill in a closed Vietnamese traffic-education park, a green-white bus and a blue-uniform pupil in a Da Nang school safety courtyard. Use the given image for camera geometry. From the stopped car, show the back and taillights of the empty parked bus close on the right and its long left flank receding into depth. A fully clothed school pupil is midway through a leftward step along a clearly marked practice pedestrian path at the FAR front corner, next to the small distant forward mirror. Their face and leading foot point into the open path, their trailing shoulder still partly concealed by the bus. The nearby rear corner is empty. Keep the dashboard, Vietnamese surroundings and natural perspective. No moving traffic, no watermark, no graphics.

### g1_04.png — ứng viên không chọn

Create a single photorealistic documentary dashcam photograph of a supervised school pedestrian practice drill on a closed Vietnam street. Use the supplied reference ONLY for camera geometry, not its exact road, color palette, actors, license plate, vehicle size or lighting. From a stopped camera car positioned behind the stationary empty bus, show its close rear panel and taillights in the right foreground and its left flank receding to the far FRONT corner beside the forward mirror. At that far front corner, a school pupil in ordinary uniform and school backpack is taking a clearly visible leftward step along a practice crossing in an ordinary supervised training scene. The pupil's visible front foot and face point into the open crossing, with their trailing side still partly hidden by the front edge of the stationary bus. The rear corner is empty. Show a portion of the camera car dashboard at the bottom and a credible Vietnamese street scene. No moving vehicles, no watermark or star. The following image-specific requirements override the appearance of the reference: Exactly one pupil. Park a SHORT GREEN MINIBUS, compact shuttle body with four side windows and one rear axle, in a distinctly very NARROW Vietnamese lane, just one car width of free pavement, close low-rise houses and walls on both sides. Daytime light. Only a small short marked pedestrian path spans the lane.

</details>
