# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối, mặt đường ẩm ướt phản chiếu ánh đèn nhưng khó thấy hạt mưa rơi và sương mù rất nhẹ. Xe buýt Fuso Rosa chắn ngang làn đường, người đi bộ (`person #3`) mặc đồ nâu bước ngang ngay sát hông xe buýt; không có xe con nào khác trong khung hình (mật độ quan sát được trong khung hình khá thưa).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box ôm sát phần nhìn thấy, không bị thiếu nhãn vật thể nào; 14 object bị che hoàn toàn (`bbox_xywh: null`, gồm 11 `car` và 3 `person`) trong JSON không ảnh hưởng đến phần hiển thị.
- Cần cải thiện kịch bản: Tăng cường hiệu ứng hạt mưa rơi (`precipitation`) và độ dày sương mù (`fog_density`) để thể hiện rõ hơn trên ảnh; bổ sung thêm xe con ở làn đối diện hoặc phía sau xe buýt để khung hình có nhiều tương tác giao thông hơn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Trời chập tối, mặt đường ướt bóng nhưng thiếu hạt mưa rõ. Phần đuôi xe buýt bị thân cây và tán lá trên vỉa hè bên trái che khuất một phần (nghi vấn vị trí đặt xe rất sát hoặc có thể chạm cây/vỉa hè, cần thêm góc nhìn hoặc dữ liệu 3D để kết luận chắc chắn), đầu xe ép sát tường bê tông bên phải. Vẫn là cùng một nhân vật `person #3` đi sát phía trước xe buýt, không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.94`) được tạo mask loại trừ phần tán lá cây che ở góc trên bên trái khá chính xác, box hơi rộng theo phần đuôi xe nhưng hợp lệ; `person #3` (`vis=1.00`) box và mask rất sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Bổ sung kiểm tra va chạm/khoảng trống lề đường khi spawn xe buýt ngang đường để tránh xuyên cây và vỉa hè; đa dạng hóa ngoại hình người đi bộ thay vì dùng mãi một mẫu nhân vật.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư chập tối có đèn giao thông bật đỏ phía xa, mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa rơi. Xe buýt chắn ngang ngã tư, `person #3` đi ngang ngay giữa thân xe buýt; toàn bộ ngã tư trống vắng, không có xe con nào khác lưu thông.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask chính xác, sát viền đối tượng, không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Tăng mật độ xe chạy tự do (`vehicles_count`) tại khu vực ngã tư để tạo bối cảnh giao thông thật hơn và thêm người đi bộ bị che khuất một phần phía sau xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Trời chập tối, đường ẩm ướt, có 1 xe con màu đỏ chạy ở nhánh đường phía xa bên phải. Tuy nhiên bánh sau xe buýt trèo hẳn lên vỉa hè bên trái sát gốc cây, còn `person #3` đứng sát mép vỉa hè thay vì đang băng qua giữa lòng đường; hạt mưa vẫn không thấy rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`, `129x39 px`) đều có box và mask sát vật thể, rõ ràng, không thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc tọa độ spawn xe buýt nằm gọn trong lòng đường, tránh leo vỉa hè; đặt lộ trình người đi bộ băng ngang giữa làn đường và thêm người khuất sau xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Cảnh chập tối gần khu vực quảng trường lát gạch có chậu hoa bên phải, đầu xe buýt chồm lên gờ vỉa hè bên phải. `person #3` đi ngang giữa lòng đường trước hông xe buýt, góc dưới gầm xe có lấp ló một phần rất nhỏ của xe con khác; phía xa bên phải đầu xe buýt có một xe đỏ nhỏ ở nền.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) gán nhãn chuẩn. Tuy nhiên `car #4` (`77x5 px`, `vis=0.01`, `55 px`) dưới gầm xe buýt chỉ là dải mảnh không thể nhận diện -> nên lọc bỏ để tránh nhiễu; xe màu đỏ ở nền xa bên phải không có nhãn (quá xa/nhỏ).
- Cần cải thiện kịch bản: Lọc bỏ các nhãn có `visibility < 0.05` hoặc chiều cao dưới `15–20 px`; dịch xe buýt lùi khỏi vỉa hè phải và tăng hiệu ứng mưa rơi.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường chập tối có sương nhẹ, mặt đường ẩm nhưng thiếu hạt mưa. Đầu xe buýt chạm sát mép vỉa hè bên phải, `person #3` đi ngang trước cửa xe buýt; không có xe con hay người đi bộ nào khác trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box ôm sát vật, độ chính xác cao, không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe con phía trước hoặc sau xe buýt đúng mô tả kịch bản S-01, thay đổi trang phục/dáng đi của người đi bộ để tránh lặp lại.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Cảnh chập tối có đường nhánh bên trái, xuất hiện thêm một xe con màu xanh đen (`car #12`) đang chạy bên trái và một xe con bị xe buýt che gần hết chỉ lộ phần gầm (`car #7`). Đuôi xe buýt hơi chạm mép vỉa hè trái, `person #3` đi ngay trước xe buýt, hạt mưa vẫn mờ nhạt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`) rất sát vật. Riêng `car #7` (`82x18 px`, `vis=0.18`) bị che 82% dưới gầm xe buýt chỉ thấy gầm và ánh đèn đỏ -> nên lọc bỏ hoặc đánh dấu ca che khuất nặng tùy ngưỡng huấn luyện.
- Cần cải thiện kịch bản: Cho xe con phía sau ló ra rõ hơn (ví dụ visibility `0.3–0.6`) để làm mẫu che khuất hữu ích thay vì chỉ lộ mỗi gầm xe; tăng mật độ mưa và người đi bộ.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Sai hoàn toàn bối cảnh thời tiết/ánh sáng: cảnh nằm trong hầm đường bộ có đèn trần sáng rực, không có mưa hay sương mù. Đuôi xe buýt chạm sát/lẹm vào cột trụ hầm bên trái, đầu xe sát tường gạch trắng bên phải; `person #3` đứng trước đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. `car #2` (`38x9 px`, `vis=0.03`, `185 px`) dưới gầm đuôi xe buýt quá mảnh và bị che gần hết -> nên lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong đường hầm (`tunnel`) khi sinh kịch bản "đêm mưa ngoài trời"; bổ sung kiểm tra độ rộng làn đường trước khi đặt xe buýt ngang đường.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đoạn đường chập tối gần tòa nhà bên phải, mặt đường ướt nhẹ nhưng không thấy hạt mưa. Đầu xe buýt trèo lên vỉa hè bên phải, `person #3` đi ngay trước hông xe buýt; không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask sát vật thể, không thiếu nhãn.
- Cần cải thiện kịch bản: Thu hẹp khoảng cách hoặc chỉnh góc đặt xe buýt (ví dụ hơi chéo góc thay vì vuông góc 90°) để vừa lòng đường; thêm xe con và người đi bộ ở vỉa hè/phía sau xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư chập tối, không thấy hạt mưa. Đầu xe buýt chồm lên hẳn vỉa hè và bãi cỏ bên phải (lỗi vị trí đặt xe không thật), `person #3` đi ngang trước bánh sau xe buýt, không có xe khác xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) box và mask chuẩn xác, không bị sót nhãn.
- Cần cải thiện kịch bản: Tránh spawn kịch bản ở đoạn đường cong hẹp hoặc kiểm tra bounding box 3D của xe buýt với lề đường trước khi chụp frame; tăng mưa và thêm phương tiện xung quanh.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng chập tối có tường gạch bên phải, mặt đường hơi ẩm nhưng không thấy mưa rơi. Đầu xe buýt sát mép cỏ/vỉa hè bên phải, `person #3` bước ngang giữa đường trước xe buýt; không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) mask và box sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con và người đi bộ thứ hai bị che khuất một phần sau xe buýt; tăng thông số mưa (`precipitation`) và độ phản xạ vũng nước (`wetness`).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố chập tối có tòa nhà cao tầng bên phải, ánh sáng đèn đường rõ nhưng thiếu hạt mưa. Xe buýt đặt khá gần camera, `person #3` đi ngang trước bánh sau xe buýt, không có xe con hay người đi bộ khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box ôm sát phần nhìn thấy, không thiếu nhãn.
- Cần cải thiện kịch bản: Thay đổi khoảng cách camera–xe buýt (dao động `10–15 m` thay vì luôn quá gần) và vị trí người đi bộ (thêm ca vừa ló ra từ đầu/đuôi xe buýt).

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Trời chập tối có sương nhẹ, đầu xe buýt đâm sát vào tường bê tông bên phải (ánh đèn pha rọi thẳng vào tường rất sát). Phía sau đuôi xe buýt bên trái có một xe con bị che khuất một phần (`car #17`) và một phần nhỏ của `car #2` dưới gầm xe.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #17` (`23x29 px`, `vis=0.27`) là ca che khuất hợp lệ nên giữ để học nhận diện xe bị khuất; ngược lại `car #2` (`80x6 px`, `vis=0.03`, `144 px`) dưới gầm xe quá mảnh -> nên lọc bỏ.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn từ đầu xe buýt tới tường/vỉa hè (`>= 1 m`); lọc nhãn `visibility < 0.05` và tăng cường hiệu ứng mưa rơi.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Ngã ba chập tối có tường đá bên phải và xe con màu đỏ (`car #14`) đang di chuyển ở nhánh đường bên phải. Đuôi xe buýt hơi chạm mép vỉa hè trái, `person #3` đi ngang trước thân xe; hạt mưa vẫn chưa rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`) có box và mask rất sát vật thể, chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Điều chỉnh vị trí xe buýt không chạm vỉa hè trái; tăng hiệu ứng mưa và bổ sung thêm người đi bộ ở phía bên kia xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường chập tối, mặt đường ướt bóng nhưng thiếu hạt mưa. Bánh sau xe buýt trèo lên dải phân cách/vỉa hè bên trái, đầu xe sát tường bê tông phải; `person #3` đi sát phía trước đầu xe buýt, không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) gán nhãn sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc xe buýt không đè lên dải phân cách/vỉa hè; tăng mật độ xe lưu thông và đa dạng hóa người đi bộ.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu phố chập tối, mặt đường ẩm nhưng không thấy mưa rơi. Điểm tốt là có thêm người đi bộ thứ hai (`person #7`, nữ mặc áo xanh) đứng trên vỉa hè bên phải ngoài `person #3` đang băng qua trước đầu xe buýt; tuy nhiên chưa có người khuất sau xe buýt và thiếu xe con khác. Đầu xe buýt chạm sát mép vỉa hè phải.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) có box và mask rất chuẩn, tách biệt rõ ràng, không thiếu nhãn.
- Cần cải thiện kịch bản: Cho người đi bộ phụ di chuyển ở phía sau xe buýt để tạo ca che khuất một phần đúng kịch bản S-01; chỉnh xe buýt lùi khỏi mép vỉa hè phải và thêm xe con.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng chập tối có cầu vượt sắt ở phía xa bên trái, mặt đường ướt nhẹ nhưng thiếu hạt mưa. Xe buýt nằm giữa đường, `person #3` đi ngang trước bánh sau xe buýt; không có xe con hay người nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask ôm sát đối tượng, không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe con và người đi bộ bị che khuất một phần phía sau xe buýt; tăng thông số mưa và thay đổi mẫu nhân vật người đi bộ.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố hai bên có nhà và hàng rào gỗ trắng, trời chập tối nhưng không thấy mưa rơi. Đuôi xe buýt trèo lên vỉa hè bên trái, đầu xe sát vỉa hè phải; `person #3` đi ngang trước cửa xe buýt, không có xe con khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt hơi chéo hoặc chọn đoạn đường đủ rộng để đuôi xe không leo lên vỉa hè; tăng mật độ xe và hiệu ứng mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư chập tối có đèn tín hiệu đỏ, mặt đường ướt phản chiếu nhẹ nhưng thiếu hạt mưa. Xe buýt chắn ngang vạch dừng, `person #3` đi ngang ở giữa thân xe; ngã tư trống trải, không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) gán nhãn sát vật, chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số lượng xe con dừng đèn đỏ hoặc di chuyển ở các làn vuông góc để khung cảnh ngã tư tự nhiên hơn; thêm người đi bộ băng qua từ vỉa hè.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới gầm cầu đường sắt trên cao, trời tối nhưng không thấy mưa. Phần đầu bên phải của xe buýt bị trụ cầu bê tông lớn che khuất một đoạn (nghi vấn vị trí đặt xe sát hoặc có thể va chạm trụ cầu), `person #3` đi ngang gần đầu xe, không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) mask loại trừ phần trụ cầu khá tốt, nhưng box bao luôn phần gương chiếu hậu ló ra bên phải trụ cầu nên hơi rộng ở góc phải; `person #3` (`vis=1.00`) chuẩn.
- Cần cải thiện kịch bản: Bổ sung kiểm tra va chạm với trụ cầu/công trình ven đường trước khi spawn xe buýt; tăng mật độ xe và hiệu ứng mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư chập tối dưới cầu vượt, mặt đường ướt bóng nhưng thiếu hạt mưa. Có một xe con xanh đen (`car #4`) bị che một phần phía sau đuôi xe buýt bên trái (tạo tình huống che khuất tốt), `person #3` đi trước đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`) đều rất tốt, nên giữ làm mẫu che khuất. Tuy nhiên `car #2` (`6x2 px`, `vis=0.001`, `9 px`) gần bánh sau xe buýt là điểm nhiễu siêu nhỏ -> bắt buộc lọc bỏ.
- Cần cải thiện kịch bản: Lọc tự động các nhãn có kích thước `< 15 px` hoặc `visibility < 0.05`; giữ cấu hình có xe con ló sau xe buýt như frame này nhưng tăng thêm hiệu ứng mưa và đa dạng hóa người đi bộ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Sai bối cảnh ngoài trời đêm mưa: cảnh nằm trong đường hầm có đèn trần sáng, không có mưa. Đuôi xe buýt chạm sát/lẹm vào cột hầm lớn bên trái, đầu xe sát tường gạch trắng phải; `person #3` đi trước đầu xe buýt, không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.86`) và `person #3` (`vis=1.00`) mask loại trừ cột hầm bên trái chính xác, box sát phần nhìn thấy, không thiếu nhãn.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm khỏi danh sách waypoint spawn kịch bản S-01 để đảm bảo đúng điều kiện thời tiết mưa đêm ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường chập tối dưới cầu vượt sắt, đầu xe buýt trèo nhẹ lên vỉa hè bên phải, không thấy hạt mưa rơi. `person #3` đi ngang trước thân xe buýt, không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Điều chỉnh vị trí xe buýt không leo vỉa hè; bổ sung xe con và người đi bộ phía sau xe buýt, đồng thời tăng hạt mưa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh nằm trong đường hầm sáng đèn (khác bối cảnh ngoài trời đêm mưa); trụ bê tông lớn của hầm che khuất toàn bộ phần giữa thân xe buýt, chia phần nhìn thấy của xe thành hai nửa (nghi vấn xe đặt quá sát hoặc có thể giao cắt trụ cầu, nhưng chưa đủ dữ liệu 3D để khẳng định va chạm vật lý). `person #3` đứng ngay sát cột tối rất khó nhận diện bằng mắt thường, không có xe nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.66`) mask tách thành hai vùng hai bên cột và box gộp chung bao cả hai phần nhìn thấy là đúng theo quy ước nhãn (`bbox_xywh` bao phần nhìn thấy); `person #3` (`vis=1.00`) mask chuẩn nhưng vùng ảnh rất tối. Có thể giữ làm ca che khuất nặng hoặc lọc tùy mục đích vì bối cảnh trong hầm sai kịch bản.
- Cần cải thiện kịch bản: Tránh spawn trong đường hầm để giữ đúng bối cảnh đêm mưa ngoài trời và tránh vật cản lớn che chắn giữa khung hình.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư chập tối có vạch qua đường rõ ràng (rất phù hợp kịch bản), mặt đường ướt tối, có xe con đỏ (`car #6`) bị che một nửa phía trước đầu xe buýt. `person #3` đi trên vạch qua đường trước đầu xe buýt; hạt mưa vẫn mờ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`) chuẩn, đáng giữ làm mẫu tốt. Riêng `car #2` (`3x3 px`, `vis=0.002`, `7 px`) ngay cạnh bánh sau xe buýt là nhiễu cực nhỏ -> cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ nhãn `visibility < 0.05` / kích thước `< 15 px`; ưu tiên chọn các vị trí có vạch qua đường như frame này và tăng hiệu ứng mưa rơi.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường chập tối dưới cầu vượt sắt, đầu xe buýt trèo lên vỉa hè bên phải sát cột đèn, không thấy hạt mưa. `person #3` đi trước thân xe buýt; ở rất xa phía bên trái dưới gầm cầu có một chấm xe con nhỏ xíu.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #4` (`9x4 px`, `vis=1.00`, `27 px`) ở quá xa chỉ là vài pixel không nhận diện được hình dáng xe -> nên lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các object có diện tích `< 20x20 px`; chỉnh xe buýt không leo vỉa hè và đưa xe con lại gần hơn để tạo tương tác giao thông thực tế.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh ngay cửa hầm tối, phần đuôi xe buýt bên trái bị vách tường hầm che khuất (nghi vấn đặt xe sát hoặc chạm vách hầm), đầu xe sát tường bê tông bên phải. `person #3` đứng ở vùng tối sát vách hầm bên trái rất khó nhìn, không có xe con khác và không thấy mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) bị vách tường che mất phần đuôi trái nên box và mask chỉ bao phần nhìn thấy, `person #3` (`vis=1.00`) mask và box sát người nhưng vùng ảnh quá tối.
- Cần cải thiện kịch bản: Tránh spawn gần cửa hầm/đường hẹp hai bên có tường cao; đảm bảo khoảng hở an toàn với tường bên.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố chập tối gần tòa nhà cao tầng, mặt đường ướt nhẹ nhưng thiếu hạt mưa. Có thêm người đi bộ thứ hai (`person #29`, nam mặc áo sơ mi caro) đứng trên vỉa hè bên phải ngoài `person #3` ở đầu xe buýt; đầu xe buýt chạm sát vỉa hè phải, không có xe con khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) có box và mask sát vật, tách bạch rõ ràng, không thiếu nhãn.
- Cần cải thiện kịch bản: Cho người đi bộ phụ di chuyển ở phía sau xe buýt để tạo ca che khuất một phần; bổ sung xe con và tăng hạt mưa rơi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư chập tối có đèn tín hiệu, đầu xe buýt chạm vỉa hè phải sát cột đèn giao thông. `person #3` đi ngang trước hông sau xe buýt, không có xe con nào khác và không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con tại ngã tư và người đi bộ bị che một phần sau xe buýt; tăng thông số mưa và sương mù.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường chập tối có sương nhẹ, đầu xe buýt sát tường đá bên phải (đèn pha rọi sáng tường), không thấy hạt mưa. `person #3` đi ngang trước đầu xe buýt, dưới gầm đuôi xe buýt lấp ló gầm một xe con (`car #2`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chuẩn. `car #2` (`81x11 px`, `vis=0.09`, `428 px`) bị che 91% dưới gầm xe buýt chỉ thấy một dải mảnh -> nên lọc bỏ để tránh gây nhiễu cho detector.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có `visibility < 0.1` hoặc chiều cao `< 15 px`; giữ khoảng cách giữa đầu xe buýt và tường đá bên phải, tăng cường hiệu ứng mưa.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Vị trí đặt xe buýt bất hợp lý và sai bối cảnh đường hầm:** Xe buýt thường xuyên bị đặt vuông góc 90° trên đường hẹp dẫn đến trèo lên vỉa hè (`1ec8b76a`, `2b359456`, `4cdef839`, `506e3c94`, `72f550e0`, `96ed17c4`, `d5f2d73a`) hoặc bị cây, tường, trụ cầu che khuất sát thân xe (nghi vấn va chạm ở `097fbf54`, `a126bc19`, `ba18d40f`, `dc597ecd`), thậm chí spawn trong đường hầm sáng đèn khác với bối cảnh đêm mưa ngoài trời (`40394169`, `aa16401a`, `ba18d40f`).
  2. **Khung hình thiếu đa dạng và mật độ quan sát được khá thưa:** 28/30 ảnh chỉ có duy nhất một người đi bộ áo nâu (`person #3`) đi trước thân xe buýt ở trạng thái lộ 100% (`vis=1.00`); 20/30 ảnh không có `car` nào nhìn thấy được trong khung hình (dù giới hạn kịch bản cho phép tối đa 40 xe, 20 người trên toàn bản đồ, nhưng cảnh camera thu được rất vắng) và thiếu hẳn người đi bộ bị che khuất một phần sau xe buýt.
  3. **Khó thấy hạt mưa và còn nhãn siêu nhỏ:** Mặt đường có độ bóng ẩm nhưng hầu như không thấy hạt mưa rơi rõ trên ảnh; đồng thời JSON giữ lại nhiều nhãn `car` quá nhỏ để nhận diện, gồm nhóm bị che gần hết dưới gầm xe buýt (`vis = 0.001–0.09` ở `2b359456`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`) và nhóm ở quá xa dù không bị che (`d5f2d73a` với `car #4` kích thước `9x4 px`, `27 px`, `vis=1.00`).
- Tình huống còn thiếu:
  - Người đi bộ (nhiều độ tuổi/trang phục khác nhau, kể cả trẻ em hoặc người cầm ô/mặc áo mưa) **bị che khuất một phần** (`vis = 0.3–0.7`) khi bước ra từ đầu hoặc đuôi xe buýt.
  - Bối cảnh giao thông đông đúc hơn trong vùng nhìn camera (nhiều xe con, xe chạy cùng/ngược chiều, người đi bộ trên vỉa hè) và các góc nhìn xe buýt đỗ chéo góc tự nhiên hơn thay vì luôn chắn ngang 90°.
  - Hiệu ứng mưa rơi rõ nét, vệt nước bắn, lóa đèn pha/đèn hậu trong đêm mưa thực tế.
- Đề xuất kịch bản cho lần chạy sau:
  - **Ràng buộc hình học & bản đồ:** Loại bỏ waypoint trong đường hầm (`tunnel`), kiểm tra `collision/overlap` giữa bounding box xe buýt với vỉa hè/cây/tường trước khi chụp; cho phép xe buýt đỗ/chắn ở góc chéo `45°–75°` trên đường đủ rộng.
  - **Thời tiết & ánh sáng:** Tăng `precipitation` lên `70–85`, `precipitation_deposits` lên `70`, giảm ánh sáng môi trường (`sun_altitude_angle = -12°`) để hạt mưa và phản xạ đèn đêm rõ nét hơn trên ảnh.
  - **Tác nhân & lọc nhãn tự động:** Spawn 2–5 người đi bộ đa dạng skin/trang phục (trong đó ít nhất 1 người đi sát phía sau/đầu xe buýt ở trạng thái che khuất một phần), tăng mật độ xe chạy xung quanh khu vực camera; tự động lọc bỏ các nhãn có `visibility < 0.15` hoặc `bbox` nhỏ hơn `20x20 px` trước khi xuất tập dữ liệu.
