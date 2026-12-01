# Ảnh sinh bằng AI

## 1. Model và công cụ

- Công cụ sinh ảnh: OpenAI built-in ImageGen. Tên model nội bộ cụ thể không được công cụ hiển thị.
- Kiểu ảnh: photorealistic-natural, ảnh ngang 16:9, độ phân giải 1672×941 px, góc nhìn dashcam từ trong ô tô.
- Công cụ hỗ trợ gán nhãn: YOLO11n pretrained trên COCO để tạo pre-label; sau đó lọc box nhỏ dưới 20×20 px, xóa box sai ở phần capo/dashboard và rà lại bằng trình gán nhãn của repo.
- Lớp sử dụng: `person`, `car`, `bus`. Nhãn truck/van của detector được quy về `car` theo quy ước của bài.

## 2. Số lượng và phân bố

- Tổng số lần yêu cầu sinh: 26. Prompt G1 đầu tiên bị hệ thống an toàn từ chối trước khi tạo ảnh vì mô tả trẻ bước ra lòng đường.
- Số ảnh được tạo thành công: 25.
- Số ảnh giữ lại: 25; số ảnh đã tạo nhưng bị loại: 0.
- G1: 5 ảnh (`g1_01.png`–`g1_05.png`).
- G2: 5 ảnh (`g2_01.png`–`g2_05.png`).
- G3: 5 ảnh (`g3_01.png`–`g3_05.png`).
- G4: 5 ảnh (`g4_01.png`–`g4_05.png`).
- G5: 5 ảnh (`g5_01.png`–`g5_05.png`).

## 3. Prompt đã dùng

Phần chung cho tất cả prompt:

> Realistic unedited dashcam photograph, horizontal 16:9, camera inside a car, level road horizon, Vietnamese road, realistic human anatomy and vehicle geometry, clearly separable person/car/bus silhouettes useful for bounding boxes. No text, watermark, logo, malformed vehicles, duplicate people, extra limbs, fused objects or excessive cinematic grading.

### G1 · Trẻ em xuất hiện cạnh xe buýt đang đỗ

> Quiet Vietnamese residential street in natural daytime light. A parked city bus is near the curb. A school-age child accompanied closely by an adult guardian is becoming visible beside the rear or front edge of the bus at a marked pedestrian crossing. The dashcam car is stationary far away; include one or two parked passenger cars; calm and safe scene.

Năm biến thể thay đổi màu/vị trí bus, thời tiết nắng–râm–sau mưa, khu phố và vị trí trẻ ở đầu hoặc đuôi bus. Việc thêm người giám hộ và xe camera đang dừng giúp giữ đúng nội dung G1 nhưng tránh mô tả trẻ trong tình huống nguy hiểm.

### G2 · Đêm mưa, người băng qua đường

> Vietnamese urban street at night during heavy rain. One or two adult pedestrians cross safely at a marked crossing; a city bus and several passenger cars are stopped or moving slowly. Visible rain streaks, windshield droplets, road spray and natural streetlight reflections on wet asphalt.

Các biến thể gồm phố Hà Nội, đại lộ TP.HCM, đường khu dân cư, ngã tư và thời điểm blue hour; người mặc áo mưa hoặc cầm ô.

### G3 · Ngõ hẹp ban ngày

> Narrow Vietnamese residential alley in daytime. Several adult pedestrians walk safely along the road edge; passenger cars and a van are parked on both sides; a small bus or minibus may appear farther ahead. Dense neighborhood houses, shops and plants; stationary or slow dashcam viewpoint.

Các biến thể thay đổi ánh sáng sáng–trưa–chiều, mặt đường khô hoặc sau mưa, số người từ hai đến bốn và cách sắp xếp xe đỗ.

### G4 · Sương mù hoặc ngược sáng

> Vietnamese road with reduced visibility from dense fog, mist or strong low-angle backlight. A bus and two or three cars travel slowly ahead; one or two adult pedestrians stay on the roadside or curb. Natural exposure, damp asphalt and identifiable silhouettes at useful detection scale.

Các biến thể gồm đường ngoại ô có sương, đường núi miền Bắc, quốc lộ trong mưa bụi, đại lộ bình minh ngược sáng và phố hoàng hôn có haze.

### G5 · Giờ tan tầm đông đúc

> Crowded Vietnamese city street at rush hour. One or two public buses, many passenger cars and several adult pedestrians at a marked crossing; traffic is stopped or moving slowly. Realistic lane layout, natural daylight, blue hour or sunset, all main objects distinguishable.

Các biến thể gồm đại lộ Hà Nội, trung tâm TP.HCM, ngã tư sau mưa, buổi sáng nhiều người đi làm và hoàng hôn tắc đường.

## 4. Kiểm tra và lỗi thường gặp

- 25 ảnh đều được kiểm tra bằng contact sheet trước khi gán nhãn; không có ảnh sai góc nhìn hoặc biến dạng người/xe ở mức phải loại.
- Prompt ban đầu của G1 bị từ chối vì có thể diễn giải thành trẻ em ở tình huống giao thông nguy hiểm; prompt cuối dùng xe đang dừng, vạch qua đường và người giám hộ.
- Detector tự động từng nhận nhầm phần nắp capo/dashboard của xe camera thành `car`; 16 box dạng này đã được xóa.
- Một xe van ở G1 từng bị detector nhận thành `bus` và đã được sửa thành `car`.
- Ảnh giờ cao điểm có nhiều vật thể nhỏ và che khuất lẫn nhau, nên cần kiểm tra kỹ box person trong cửa kính bus và các xe ở xa; vật dưới khoảng 20×20 px được bỏ qua.
- Ảnh AI vẫn có thể tạo biển số/chữ không có nghĩa và chi tiết nhỏ thiếu nhất quán, dù hình học tổng thể của 25 ảnh được giữ lại là hợp lý.

## 5. So sánh với ảnh CARLA

- Ảnh AI đa dạng hơn về bối cảnh Việt Nam, loại đường, thời tiết, mật độ giao thông, trang phục và điều kiện sương/ngược sáng. Các nhóm G1–G5 bù được nhiều tình huống còn thiếu trong lô CARLA.
- Ảnh AI có chất liệu, cây cối, nhà cửa, phản chiếu mưa và mật độ giao thông tự nhiên hơn; việc tạo tình huống hiếm cũng nhanh hơn thay đổi mô phỏng thủ công.
- Nhược điểm của AI là không có ground truth hình học sẵn, có thể sinh chữ/biển số vô nghĩa, chi tiết nhỏ không nhất quán và cần gán box hoặc kiểm tra box thủ công.
- CARLA kiểm soát chính xác camera, seed, vị trí vật thể và sinh nhãn/mask tự động đáng tin cậy. Tuy nhiên lô CARLA hiện tại lặp lại nhiều bố cục, mưa chưa rõ, mật độ thấp và người chính thường lộ hoàn toàn thay vì bị bus che.
