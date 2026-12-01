# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh đúng góc nhìn dashcam ban đêm, xe buýt chắn ngang làn đường và người đi bộ ở ngay phía trước. Mặt đường có phản sáng nhưng hạt mưa không hiện rõ; người đang lộ hoàn toàn nên mức che khuất chưa thể hiện đúng ca hiếm của S-01.
- Nhận xét nhãn: Box và mask của bus và person đúng lớp, ôm sát phần nhìn thấy; person có visibility 1.0 và không có vật thể thuộc ba lớp bị bỏ sót.
- Cần cải thiện kịch bản: Tăng hiệu ứng mưa và wetness để thấy mưa/phản chiếu rõ hơn; dịch người về sát mép xe buýt để tạo thêm các mức che khuất 30%, 50% và 70%.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt nằm ngang ở khoảng cách gần, người đi bộ xuất hiện cạnh đầu xe và nền tường tạo cảm giác đường hẹp. Ánh đèn và mặt đường ướt phù hợp cảnh đêm mưa, nhưng người vẫn nhìn thấy gần như toàn thân và mật độ giao thông thấp.
- Nhận xét nhãn: Nhãn person sát cơ thể và đúng lớp. Nhãn bus có visibility 0.938 do tán cây che một phần góc trên bên trái; box bao phần xe nhìn thấy hợp lý.
- Cần cải thiện kịch bản: Sinh thêm xe chạy phía sau và đặt người ló ra từ đầu xe buýt thay vì đứng tách hẳn; thay đổi khoảng cách bus trong dải 8–15 m để tăng đa dạng.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư ban đêm khá sáng, xe buýt chắn ngang đường và người ở giữa làn. Mặt đường có phản sáng nhẹ nhưng không thấy mưa đang rơi; bố cục vẫn giống nhiều ảnh khác và người không bị bus che.
- Nhận xét nhãn: Box/mask bus và person đúng lớp, sát vật; cả hai có visibility gần 1.0 và không thấy nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Tăng lượng mưa từ 42 lên khoảng 65–75 và thêm giọt mưa trên camera; cho người bắt đầu bước ra từ phía sau bus để đúng trọng tâm che khuất của S-01.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây ở tiền cảnh che một phần bus, một xe con chạy phía sau giúp cảnh có thêm giao thông. Người đi bộ đứng gần bánh sau bus nhưng vẫn lộ rõ; ánh sáng đêm và nền đường ướt đạt yêu cầu cơ bản.
- Nhận xét nhãn: Bus được gán visibility 0.926 phù hợp phần bị cây che; box person sát vật và box car phía phải đúng lớp, còn đủ hình dạng để nhận biết.
- Cần cải thiện kịch bản: Giữ biến thể có vật cản tiền cảnh nhưng đổi vị trí cây để không che camera quá nhiều; bổ sung người bị bus che một phần và thêm xe ở các khoảng cách khác nhau.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất gần camera và chiếm phần lớn khung hình; người đi bộ lộ toàn thân ở giữa đường. Cảnh đô thị sáng và mặt đường phản chiếu khá rõ, nhưng không thấy hạt mưa và tình huống che khuất người chưa đạt.
- Nhận xét nhãn: Box bus và person đúng, sát vật. Car #4 chỉ lộ một dải 77×5 px dưới bus, visibility 0.012, không đủ đặc trưng nhận dạng nên annotation này cần được lọc.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc box tối thiểu khoảng 20×20 px hoặc visibility quá thấp; lùi bus một chút và đặt người đang ló ra khỏi mép bus.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Cảnh đường cong ban đêm có bus chắn ngang và người đi phía trước, nhưng nền khá trống và không có xe con nhìn thấy. Mưa không thể hiện rõ dù mặt đường có độ bóng nhẹ.
- Nhận xét nhãn: Box/mask của bus và person chính xác, sát phần nhìn thấy; person visibility 1.0 nên đây là mẫu dễ hơn ca che khuất mục tiêu.
- Cần cải thiện kịch bản: Tăng mật độ xe và hiệu ứng mưa, đồng thời tạo chuỗi vị trí người từ bị che gần hết đến lộ hoàn toàn để cân bằng độ khó.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bus chắn ngang đường, người đi bộ ở phía trước và xe con bên trái làm cảnh có thêm giao thông. Mặt đường có phản chiếu nhưng mưa chưa rõ; person vẫn lộ hoàn toàn nên ca che khuất chưa đạt trọng tâm S-01.
- Nhận xét nhãn: Box bus, person và xe con bên trái đúng lớp, tương đối sát vật. Tuy nhiên car #7 chỉ lộ một dải dưới gầm bus, box 82×18 px, visibility 0.183 và không đủ đặc trưng nhận dạng; nên lọc annotation này.
- Cần cải thiện kịch bản: Lọc vật thể có phần nhìn thấy quá mỏng, đồng thời thay đổi vị trí người để tạo các frame đang ló ra từ sau bus thay vì luôn đứng trọn vẹn trước xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh dưới hầm có ánh sáng mạnh và mặt đường ướt phản chiếu rõ; bus chắn ngang gần camera, người đứng sát bánh sau. Bối cảnh này khác các đường ngoài trời nhưng không thể hiện mưa trực tiếp và người không bị che.
- Nhận xét nhãn: Box bus và person hợp lý. Car #2 gần như bị bus che hoàn toàn, chỉ còn box 38×9 px với visibility 0.031; mắt thường không thể xác định chắc chắn nên cần loại annotation.
- Cần cải thiện kịch bản: Bổ sung quy tắc lọc theo visibility/kích thước và tạo thêm frame trong đó người bị cột hoặc bus che một phần nhưng vẫn còn đủ hình dạng để học.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bus nằm ngang trên đường đô thị, người đi qua phía trước và ánh sáng đêm khá đồng đều. Đường có phản sáng nhẹ nhưng không thấy mưa rơi; cảnh thiếu xe con và người phụ nên mật độ thấp hơn cấu hình tối đa.
- Nhận xét nhãn: Nhãn bus và person đúng lớp, mask bám sát vật và visibility gần 1.0; không thấy nhãn thừa hay thiếu trong ba lớp yêu cầu.
- Cần cải thiện kịch bản: Tăng số xe/người thực sự xuất hiện trong trường nhìn, làm rõ mưa và thay đổi hướng di chuyển của người thay vì cùng một dáng đi ngang.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư tạo nền khác biệt; bus chắn ngang và người đứng sát bánh sau. Người lộ rõ toàn thân, mặt đường chỉ hơi bóng và không thấy mưa đang rơi.
- Nhận xét nhãn: Box/mask bus và person đúng lớp và sát vật; bus visibility 0.980, person 1.0, không có box nhỏ bất hợp lý.
- Cần cải thiện kịch bản: Đặt người phía sau mép bus để tăng che khuất, thêm một xe con phía trước và tăng wetness/phản xạ đèn trên mặt đường.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Cảnh đường thẳng có đèn đường, bus và người đều ở khoảng cách vừa phải, bố cục dễ quan sát. Mặt đường ướt khá rõ nhưng mưa không nhìn thấy; giao thông xung quanh gần như trống.
- Nhận xét nhãn: Box bus và person sát vật, đúng lớp, visibility gần 1.0; nhãn sạch nhưng đây là mẫu tương đối dễ vì không có che khuất.
- Cần cải thiện kịch bản: Thêm xe nền và người phụ, tăng hiệu ứng mưa; đưa người chính vào sát mép bus để có trường hợp chỉ lộ đầu/thân hoặc nửa người.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus ở rất gần và chiếm phần lớn chiều ngang; người đi bộ phía trước bánh sau, nhìn thấy đầy đủ. Cảnh phố có ánh đèn và mặt đường phản sáng, nhưng thiếu xe khác và hiệu ứng mưa trực tiếp.
- Nhận xét nhãn: Nhãn bus và person đúng lớp, mask sát vật; bus visibility 0.978 do mép trái gần biên ảnh, person visibility 1.0.
- Cần cải thiện kịch bản: Lùi bus về khoảng 10–12 m ổn định hơn, bổ sung xe con trong khung hình và tăng biến thể mức che khuất của người.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bus chắn ngang, người đứng phía trước và có một xe ló ở mép trái; ánh đèn phản trên mặt đường tạo cảm giác ẩm ướt. Tuy vậy người vẫn lộ toàn thân và một phần cảnh bị lặp với các ảnh tường đá khác.
- Nhận xét nhãn: Box bus và person đúng lớp. Car #2 dưới bus chỉ có box 80×6 px, visibility 0.028 nên cần lọc; car #17 ở mép trái còn nhận ra phần đầu xe, visibility 0.265 nên có thể giữ như ca che khuất/sát biên.
- Cần cải thiện kịch bản: Lọc box quá mỏng, thay đổi địa điểm hoặc seed để giảm nền lặp và sinh thêm nhiều mức người ló ra sau bus.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cảnh có thêm xe con màu đỏ phía phải và người đi bộ lộ rõ trước bus. Ánh sáng đêm tương đối tốt, mặt đường ướt nhưng mưa không hiện rõ; mật độ vẫn thấp.
- Nhận xét nhãn: Cả ba lớp bus, person và car đều được gán đúng; box/mask sát vật, car phía phải visibility 0.968 và đủ lớn để giữ.
- Cần cải thiện kịch bản: Tăng số phương tiện trong trường nhìn và thêm giọt mưa/độ mờ do mưa; đưa người gần đầu bus để tạo che khuất có ý nghĩa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Bus nằm ngang gần tường, người đứng sát đầu xe và được chiếu sáng khá rõ. Mặt đường có phản xạ nhưng bối cảnh trống, không có xe khác và người không bị che đáng kể.
- Nhận xét nhãn: Box bus và person đúng lớp, sát vật; person visibility 0.999, không có nhãn lỗi đáng chú ý.
- Cần cải thiện kịch bản: Bổ sung giao thông nền và thay đổi thời điểm người bước ra để có frame bị che một phần; tăng độ rõ của mưa thay vì chỉ có mặt đường bóng.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ảnh có hai người, trong đó người chính đi trước bus và một người phụ đứng gần lề phải; đây là biến thể mật độ người tốt hơn phần lớn lô. Ánh sáng đèn pha khá mạnh nhưng mưa không thấy rõ.
- Nhận xét nhãn: Hai person và bus đều được gán box/mask đầy đủ, sát vật và visibility gần 1.0; không có nhãn thừa.
- Cần cải thiện kịch bản: Tăng số ảnh có nhiều người với tư thế/độ tuổi khác nhau, đồng thời giảm vùng cháy sáng và thêm mưa để đúng S-01 hơn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bus ở khoảng cách gần, người đi bộ sát bánh sau và nền khu dân cư khá tối. Mặt đường có phản sáng nhẹ nhưng không thấy mưa; người vẫn hiện đầy đủ nên tình huống chưa khó.
- Nhận xét nhãn: Box/mask bus và person chính xác, đúng lớp; visibility đều gần 1.0 và không có box quá nhỏ.
- Cần cải thiện kịch bản: Cho người xuất hiện từng phần từ sau bus và bổ sung xe nền; tăng lượng mưa hoặc giọt nước trên kính để tăng tính chân thực.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rất gần camera, người đi bộ ở giữa làn và được chiếu sáng rõ; cây xanh và hàng rào tạo nền khác các cảnh tường/hầm. Mặt đường bóng nhưng mưa đang rơi không quan sát được.
- Nhận xét nhãn: Box bus và person sát vật, đúng lớp; kích thước đối tượng lớn và visibility gần 1.0 nên phù hợp làm mẫu dễ.
- Cần cải thiện kịch bản: Cân bằng mẫu dễ này bằng các ảnh người bị che 30–70%, đồng thời tăng hiệu ứng mưa và thêm phương tiện phía sau bus.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Bối cảnh ngã tư đô thị, bus chắn ngang và người ở phía trước; ánh sáng môi trường đủ nhìn nhưng người mặc đồ tối nên tương phản chưa cao. Đường có phản xạ, mưa không hiện trực tiếp và không có xe khác trong khung hình.
- Nhận xét nhãn: Box/mask bus và person đúng, sát vật; person có box hẹp nhưng phù hợp tư thế nhìn nghiêng và visibility 1.0.
- Cần cải thiện kịch bản: Thêm xe ở ngã tư, đa dạng trang phục/độ tương phản của người và làm rõ mưa; tạo frame người vừa bước ra từ mép bus.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới kết cấu cầu có ánh sáng vàng, bus chắn ngang và người lộ toàn thân gần bánh trước. Bề mặt đường phản sáng tốt nhưng địa điểm không có giao thông nền và mưa không nhìn thấy.
- Nhận xét nhãn: Bus và person được gán đúng lớp, box/mask sát vật, visibility gần 1.0; không có nhãn bất hợp lý.
- Cần cải thiện kịch bản: Thêm xe con/người phụ và hiệu ứng mưa, đồng thời thay đổi vị trí người để bus che một phần thay vì luôn nhìn rõ toàn thân.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Có xe con bên trái và người đi trước bus nên cảnh phong phú hơn; ánh sáng đêm đủ nhìn, mặt đường có phản chiếu. Tuy nhiên người không bị che và bố cục bus-người vẫn tương tự phần lớn lô.
- Nhận xét nhãn: Box bus, person và car bên trái đúng lớp. Car #4 còn đủ phần đầu xe để nhận biết dù visibility 0.580; car #2 chỉ 6×2 px, visibility 0.001 nên cần loại.
- Cần cải thiện kịch bản: Áp dụng ngưỡng kích thước tối thiểu và sinh thêm vị trí/hướng bus khác nhau; đặt người ở sau bus để tạo che khuất thực sự.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bus và người nằm trong khu vực hầm, cột lớn che một phần đầu sau bus; mặt đường phản sáng rõ. Người lộ toàn thân và cảnh được chiếu khá sáng, nên độ khó thấp hơn ca đêm mưa mong muốn.
- Nhận xét nhãn: Box person sát vật. Bus có visibility 0.862 do cột che phần bên trái; box vẫn bao đúng phần xe nhìn thấy và nhãn hợp lý.
- Cần cải thiện kịch bản: Giữ biến thể cột che bus nhưng thêm frame cột/bus che một phần người; giảm ánh sáng nhẹ và bổ sung hiệu ứng mưa ở các cảnh ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Bus chiếm phần lớn khung hình, người đi bộ ở trung tâm và bối cảnh công trường tạo thêm đa dạng nền. Ánh sáng đủ rõ, mặt đường có độ bóng nhưng không thấy mưa hoặc xe khác.
- Nhận xét nhãn: Box/mask bus và person đúng lớp, sát vật, visibility gần 1.0; không có nhãn nhỏ hoặc thiếu đối tượng.
- Cần cải thiện kịch bản: Bổ sung xe nền, làm rõ mưa và sinh người ở nhiều giai đoạn băng qua thay vì chỉ một vị trí lộ hoàn toàn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột cầu che đáng kể bus và che gần toàn bộ người trong ảnh RGB; người rất tối, khó nhận ra nếu không xem overlay. Đây là ca che khuất/thiếu sáng hữu ích nhưng chất lượng thị giác thấp.
- Nhận xét nhãn: Bus visibility 0.660 phù hợp mức bị cột che. Box person bao đúng phần cơ thể nhưng nhãn khó kiểm chứng bằng mắt thường do độ tối và tương phản thấp; vẫn có thể giữ như ground truth ca khó.
- Cần cải thiện kịch bản: Giữ một tỷ lệ nhỏ ảnh tối như vậy nhưng bổ sung frame có đèn đường/đèn pha chiếu người rõ hơn và các mức che khuất trung gian để tránh toàn bộ tín hiệu quá yếu.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh ngã tư ban đêm rất tối, bus chắn ngang và người đi trên vạch qua đường; một xe con ở phía phải bị bus che một phần. Người khó nhìn rõ khi không tăng sáng màn hình, còn mưa không hiện thành hạt.
- Nhận xét nhãn: Box bus, person và car bên phải hợp lý. Car #2 dưới bus chỉ 3×3 px, 7 pixel nhìn thấy và visibility 0.002 nên annotation hoàn toàn không có giá trị thị giác, cần loại.
- Cần cải thiện kịch bản: Lọc box quá nhỏ/visibility cực thấp, tăng exposure hoặc ánh sáng đường quanh người và làm rõ mưa nhưng vẫn giữ một số ảnh low-light làm ca khó.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh dưới cầu sáng, bus chắn ngang và người lộ toàn thân; một xe ở rất xa bên trái gần như không thể nhìn thấy. Mặt đường phản sáng nhưng mưa trực tiếp không rõ, mật độ giao thông thấp.
- Nhận xét nhãn: Box bus và person đúng lớp, sát vật. Car #4 ở xa chỉ có box 9×4 px; dù visibility 1.0 vì không bị che, kích thước thấp hơn nhiều ngưỡng 20×20 px nên cần lọc.
- Cần cải thiện kịch bản: Lọc theo kích thước box chứ không chỉ visibility; đưa các xe nền đến khoảng cách có thể nhận dạng và tạo thêm người bị bus che một phần.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tiền cảnh tối che phần lớn bên trái, bus và người cũng thiếu sáng nên người khó nhận biết bằng mắt thường. Mặt đường có phản xạ đèn nhưng bố cục bị cản nhiều và không thấy mưa đang rơi.
- Nhận xét nhãn: Bus visibility 0.797 phù hợp phần bị tiền cảnh che; box person sát phần nhìn thấy và visibility 1.0, nhưng độ tương phản ảnh quá thấp làm việc kiểm tra nhãn khó.
- Cần cải thiện kịch bản: Điều chỉnh exposure/gamma hoặc bố trí đèn pha chiếu vào người, giảm vật cản tiền cảnh và tạo thêm mức sáng trung gian thay vì cảnh quá tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có hai người trong ảnh: người chính trước bus và một người phụ ở vỉa hè phải, giúp tăng đa dạng mật độ. Cảnh đô thị ban đêm được chiếu sáng khá rõ nhưng không thấy mưa rơi và không có xe con trong khung hình.
- Nhận xét nhãn: Bus và cả hai person đều được gán đủ, đúng lớp, box/mask sát vật và visibility gần 1.0; không thấy nhãn thừa.
- Cần cải thiện kịch bản: Sinh thêm ảnh có nhiều người với mức che khuất khác nhau, thêm xe con và làm rõ mưa/phản chiếu để sát S-01 hơn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bus chắn ngang ở khoảng cách vừa, người chính đi sát bánh sau; ánh sáng đêm đủ để nhận biết nhưng nền trống và không có xe khác. Mặt đường phản sáng nhẹ, mưa không quan sát được.
- Nhận xét nhãn: Box/mask bus và person đúng lớp, sát vật, visibility gần 1.0; không có lỗi nhãn đáng chú ý.
- Cần cải thiện kịch bản: Tăng giao thông nền, hiệu ứng mưa và đa dạng vị trí người; bổ sung các frame người mới ló khỏi bus để tạo che khuất.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Cảnh tường đá có bus gần camera và người đi bộ ở phía trước; một phần xe khác chỉ ló thành dải nhỏ dưới bus. Ánh đèn phản mạnh trên tường và đường, nhưng mưa không thấy rõ, nền lặp với ảnh 13 và 15.
- Nhận xét nhãn: Bus và person được gán đúng, sát vật. Car #2 chỉ có box 81×11 px và visibility 0.094, phần nhìn thấy quá mỏng để nhận dạng đáng tin cậy nên cần lọc.
- Cần cải thiện kịch bản: Lọc box có cạnh ngắn dưới khoảng 20 px, tăng seed/vị trí để giảm cảnh lặp và sinh thêm mức che khuất người thay vì xe nền vô nghĩa.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Hiệu ứng mưa chưa rõ: đa số chỉ có mặt đường bóng/phản sáng mà không thấy hạt mưa hoặc nước trên kính; (2) bố cục bus-người và nền cảnh lặp lại, người chính thường lộ toàn thân với visibility xấp xỉ 1.0 nên chưa thể hiện tốt ca bị bus che; (3) một số car gần như bị che hoàn toàn hoặc quá xa vẫn có box rất nhỏ, không còn đủ đặc trưng thị giác để huấn luyện. Ngoài ra, vài ảnh quá tối khiến người khó nhận biết bằng mắt thường.
- Tình huống còn thiếu: Người chỉ ló đầu/nửa thân từ sau bus ở nhiều mức visibility; trẻ em hoặc người cầm ô/chạy qua đường; bus đỗ sát lề thay vì luôn chắn ngang giống nhau; mưa lớn có giọt nước trên kính; nhiều xe/người trong giờ đông; đèn pha ngược sáng, sương mù và các khoảng cách camera-bus khác nhau.
- Đề xuất kịch bản cho lần chạy sau: Chạy nhiều seed và địa điểm, thay đổi khoảng cách bus 8–15 m cùng góc đặt bus; chia vị trí người thành các mức che khuất khoảng 10–30%, 30–60% và trên 60%; tăng rain/wetness lên khoảng 65–75 và bổ sung hiệu ứng nước trên camera; điều chỉnh exposure/đèn đường để có cả ảnh low-light lẫn ảnh đủ sáng; tăng số xe/người thực sự nằm trong FOV. Ở bước hậu xử lý, loại box nhỏ hơn khoảng 20×20 px hoặc phần nhìn thấy quá mỏng/không thể nhận dạng, thay vì chỉ dựa vào visibility của mô phỏng.
