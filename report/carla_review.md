# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đường phố chập tối, mặt đường hơi bóng nhưng không thấy hạt mưa rơi hay sương rõ như S-01. Có xe buýt chắn ngang và 1 người đi bộ bước phía trước, xung quanh trống không có xe con nào.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không sót đối tượng nào nhìn thấy.
- Cần cải thiện kịch bản: Bật rõ hiệu ứng mưa rơi hơn, thêm xe con chạy gần và thêm người đi bộ khuất một phần sau xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đuôi xe buýt trèo lên vỉa hè trái và xuyên thẳng qua thân cây xanh ven đường, đầu xe hướng về tường đá bên phải. Người đi bộ mặc đồ nâu vàng bước gần đầu xe, không thấy mưa rơi và không có xe con khác.
- Nhận xét nhãn: `person #3` (`vis=1.00`) sát người; `bus #1` (`vis=0.94`) mask tách được phần thân cây cắt ngang qua xe nhưng box vẫn bao luôn cả phần đuôi bị cây chia cắt.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi đặt xe buýt để không xuyên cây hay leo lề, chọn đoạn đường rộng hơn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng có đèn tín hiệu phía sau, xe buýt đặt ngang đường khá gọn, người đi bộ bước ở giữa phía trước. Đèn pha chiếu vào hông xe buýt hơi loá phẳng, không thấy hạt mưa và chưa có xe con nào khác ở ngã tư.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) box và mask đều sát, kể cả gương chiếu hậu bên phải xe buýt.
- Cần cải thiện kịch bản: Thêm vài xe con dừng đèn đỏ hoặc chạy cắt ngang ngã tư và đổi trang phục người đi bộ cho đỡ lặp.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đuôi xe buýt đè lên vỉa hè trái ngay sát gốc cây. Người đi bộ lại đứng trên vỉa hè sát thân sau xe buýt chứ chưa băng qua trước xe như S-01; phía xa bên phải có 1 xe con đỏ đang chạy bật đèn.
- Nhận xét nhãn: `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều bám sát vật, không sót nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt gọn trong lòng đường và cho người đi bộ bước xuống đường băng ngang trước xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt hơi gần camera, đầu xe chạm sát vỉa hè và chậu hoa bên phải. Qua khe gầm xe buýt thấy lờ mờ đèn và gầm một xe con ẩn phía sau; không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. Riêng `car #4` dưới gầm xe buýt chỉ lộ một dải dẹt 5 px (`vis=0.01`) nên lọc bỏ; ngoài ra góc xa bên phải có xe đỏ nhỏ không có nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt tầm 10–12 m để đỡ chiếm hết khung hình và tránh đâm sát mép vỉa hè chậu hoa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong ban đêm, mặt đường phản chiếu nhẹ nhưng không thấy mưa rơi hay sương mù. Xe buýt chắn ngang tương đối gọn, đầu xe sát lề phải, chỉ có 1 người đi bộ bước phía trước, vắng hẳn xe con xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, đủ nhãn.
- Cần cải thiện kịch bản: Thêm xe con ở làn đối diện hoặc phía sau xe buýt để đúng mật độ S-01 và tăng cường độ mưa.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Mặt đường hơi ướt nhưng thiếu hạt mưa rơi. Xe buýt đặt ngang đường, có thêm xe con xanh đậm chạy tới từ nhánh bên trái (hơi lấn lề) và ánh đèn gầm của một xe con khác nấp sau xe buýt — sát kịch bản S-01 hơn các ảnh trước.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`) đều ổn. `car #7` chỉ lộ phần gầm dưới xe buýt (`vis=0.18`, bị box người đè lên một góc), khá khó nhìn nên cân nhắc lọc nếu đặt ngưỡng visibility 0.2.
- Cần cải thiện kịch bản: Cho `car #7` ló thêm phần đầu hoặc đuôi ra khỏi xe buýt thay vì chỉ lộ gầm, đồng thời bật mưa rõ hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe buýt và người đi bộ bị đặt hẳn vào trong đường hầm tường gạch trắng, có cột bê tông to bên trái làm mất hoàn toàn bối cảnh trời đêm mưa ngoài đường của S-01. Đèn xe dội lên tường hầm rất loá.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. `car #2` sau xe buýt chỉ ló 9 px gầm (`vis=0.03`) lại bị người che chồng lên nên cần lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn nằm trong đường hầm khỏi kịch bản S-01.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đoạn phố trước tòa nhà trắng có cục nóng điều hòa, mặt đường ẩm nhưng không thấy mưa. Xe buýt chắn ngang đường và bánh trước leo hẳn lên vỉa hè phải; xung quanh không có xe con hay người đi bộ khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không sót đối tượng.
- Cần cải thiện kịch bản: Chọn đoạn đường đủ rộng hoặc đặt xe buýt hơi chéo để bánh trước không trèo lên vỉa hè, thêm xe khác lưu thông.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong vùng nhà vườn khá tối, mặt đường lộ rõ các ô vuông ghép texture trông giả, không thấy mưa. Đầu xe buýt đâm thẳng lên bãi cỏ bên phải, bánh trước lún vào nền cỏ; không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) mask và box sát phần nhìn thấy, đủ nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt ngang ở đoạn đường hẹp sát lề cỏ và sửa vật liệu mặt đường để bớt lộ ô vuông lặp.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường ngoại ô tường gạch tối, mặt đường phía trước tiếp tục lộ mảng ô vuông ghép texture và không thấy hạt mưa rơi. Xe buýt đặt hơi chếch sát lề phải, chỉ có 1 người đi bộ bước ngang ở giữa, không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe con trên làn đối diện, đổi trang phục người đi bộ và tăng hạt mưa rơi.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố trước khu chung cư ban đêm, mặt đường vẫn lộ ô vuông texture, thiếu mưa. Xe buýt đứng hơi gần camera, người đi bộ bước gần bánh sau; cảnh trống dù metadata báo tới 36 đối tượng trên bản đồ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật; 34 vật thể còn lại `visibility=0.0` (bị che hoặc ngoài khung) nên cần lọc bỏ.
- Cần cải thiện kịch bản: Gom các xe và người đi bộ phụ vào trong góc nhìn camera thay vì rải xa ngoài khung hình, lùi xe buýt ra đúng 10–12 m.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường tường đá cao bên phải như ảnh 02, đèn xe buýt chiếu gắt lên tường đá trông không thật. Đuôi xe buýt đè lên dải phân cách trái, phía sau đuôi có 1 xe con tối màu lấp ló đèn pha và 1 xe nữa ẩn sau gầm.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #17` (`vis=0.27`) ló đầu và đèn pha sau đuôi xe buýt nên giữ làm ca che khuất khó; `car #2` dưới gầm chỉ cao 6 px (`vis=0.03`) cần lọc bỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt sát tường chắn đá gây dội sáng gắt và tránh trùng lặp đoạn đường này.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Lặp lại khu vực giao lộ gần tường chắn đá giống ảnh 04, thiếu hạt mưa rơi. Xe buýt đặt ngang đường, đuôi chạm mép dải phân cách trái; phía bên phải trên đường ngang có 1 xe thể thao màu đỏ chạy tới bật đèn.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`, cắt nhẹ ở mép phải) đều sát vật, đủ nhãn.
- Cần cải thiện kịch bản: Đổi góc đường khác để đỡ lặp bối cảnh, thêm 1 người đi bộ khuất sau đầu/đuôi xe buýt và bật rõ mưa rơi.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục trùng đoạn đường tường đá phải và dải phân cách trái như ảnh 02, 13, 14. Bánh sau xe buýt cắt lún vào mép bó vỉa dải phân cách trái, người đi bộ đứng sát đầu xe buýt bên phải, không thấy mưa hay xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật; 41 đối tượng còn lại `visibility=0.0` nên loại bỏ khi export.
- Cần cải thiện kịch bản: Kiểm tra mép vỉa hè khi đặt xe buýt để bánh xe không lún vào dải phân cách và rải waypoint ra nhiều khu vực khác của bản đồ.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Phố dân cư ban đêm, thiếu mưa rơi. Ngoài người đi bộ chính bước trước bánh trước xe buýt, bên vỉa hè phải có thêm 1 người nữ áo xanh đang đứng cạnh ghế đá nhưng đứng yên trên lề chứ chưa khuất sau xe buýt hay qua đường; không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều bám sát vật, không sót nhãn.
- Cần cải thiện kịch bản: Cho người thứ hai di chuyển ra sau đầu hoặc đuôi xe buýt để tạo ca che khuất đúng kịch bản S-01, thêm xe con xung quanh.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Lặp lại đoạn tường gạch ngoại ô giống ảnh 11 nhưng góc gần hơn, mặt đường vẫn lộ vết ghép ô vuông và không thấy mưa. Xe buýt đứng hơi gần camera, đầu xe sát lề cỏ phải, chỉ có 1 người đi bộ bước gần bánh sau và không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, đầy đủ.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m, sửa tiling mặt đường và thêm xe con trong tầm nhìn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Phố đêm có hàng rào gỗ trắng bên phải, mặt đường phản chiếu đốm sáng nhưng thiếu hạt mưa. Đoạn đường khá hẹp nên đuôi xe buýt trèo hẳn qua vỉa hè trái, đầu xe chạm sát hàng rào phải; không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không sót đối tượng.
- Cần cải thiện kịch bản: Không đặt xe buýt vuông góc hoàn toàn ở đoạn đường hẹp gây leo lề, thêm xe con và người đi bộ khác.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn đỏ hai bên, xe buýt nằm ngay vạch dừng không bị leo lề hay đâm xuyên vật. Người đi bộ đi hướng hơi thẳng về phía camera nên dáng người hẹp; thiếu hạt mưa và chưa có xe con nào ở ngã tư.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, box hẹp ngang do góc đi thẳng) đều sát vật, đủ nhãn.
- Cần cải thiện kịch bản: Thêm xe con đang chờ đèn đỏ hoặc đi cắt ngang ngã tư, cho người đi bộ đi ngang rõ hướng qua đầu xe buýt và tăng hiệu ứng mưa.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt thép vào ban đêm, mặt đường lộ ô vuông texture và gầm cầu che nên không thấy mưa. Đầu xe buýt đâm sát vào trụ cầu bê tông bên phải ngay chỗ gương chiếu hậu; không có xe con khác.
- Nhận xét nhãn: `person #3` (`vis=1.00`) sát vật; `bus #1` (`vis=0.99`) mask cắt theo mép trụ cầu nhưng box vẫn nối qua cả phần gương ló ở bên phải trụ cầu.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách tới trụ cầu khi spawn xe buýt và hạn chế đặt cảnh dưới gầm cầu nếu muốn thể hiện trời mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư gần cầu vượt thép, mặt đường ẩm nhưng thiếu hạt mưa. Xe buýt chắn ngang đường gọn, phía sau đuôi bên trái có 1 xe con xanh đậm bật đèn pha bị đuôi xe buýt che gần nửa — rất sát kịch bản S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, nên giữ làm ca che khuất đẹp) đều sát vật. `car #2` dưới gầm xe buýt chỉ còn `6×2 px` (`vis=0.001`) cần lọc bỏ.
- Cần cải thiện kịch bản: Giữ bố cục ngã tư kiểu này, thêm 1 người đi bộ ló ra sau xe buýt và tăng hạt mưa rơi.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại spawn vào bên trong đường hầm tường gạch trắng như ảnh 08, cột bê tông bên trái che mất một góc đuôi xe buýt. Không có bối cảnh đêm mưa ngoài trời và không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.86`, mask và box cắt sát mép cột hầm che khuất) và `person #3` (`vis=1.00`) đều chuẩn xác.
- Cần cải thiện kịch bản: Loại bỏ toàn bộ đường hầm khỏi danh sách waypoint spawn của kịch bản S-01.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Gần cầu vượt thép có hàng rào cây bên trái và nhà gạch bên phải, không thấy mưa rơi. Bánh trước xe buýt trèo lên hẳn vỉa hè phải sát cửa kính tòa nhà; chỉ có 1 người đi bộ bước ngang ở giữa, không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn.
- Cần cải thiện kịch bản: Dịch xe buýt lùi vào trong lòng đường để bánh trước không leo vỉa hè và thêm xe con lưu thông.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi nặng nhất lô: nằm trong đường hầm cong và bị một cột bê tông lớn xuyên thẳng cắt đôi thân xe buýt. Người đi bộ đứng sát phần tối của cột bê tông nên rất khó thấy bằng mắt thường, sai hẳn bối cảnh đêm mưa ngoài trời.
- Nhận xét nhãn: `person #3` (`vis=1.00`) mask sát nhưng nền quá tối; `bus #1` (`vis=0.66`) bị cột cắt làm 2 khúc rời nhưng vẫn gộp thành 1 box nối qua cột, dễ gây nhiễu khi train detector 2D.
- Cần cải thiện kịch bản: Cấm spawn trong hầm và bắt buộc kiểm tra không có vật cản tĩnh nằm cắt ngang thân xe buýt.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư tối và có vạch kẻ cho người đi bộ qua đường, hợp lý nhất cả lô. Người đi bộ bước trên vạch kẻ trước xe buýt, còn đầu xe buýt che một nửa xe con màu đỏ bên phải (`car #6`), chỉ thiếu hạt mưa rơi chưa rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, ca che khuất nửa xe tốt nên giữ) đều sát vật. `car #2` cạnh bánh sau chỉ có `3×3 px` (`vis=0.002`) cần lọc bỏ.
- Cần cải thiện kịch bản: Ưu tiên các ngã tư có vạch qua đường như frame này, tăng cường độ mưa và thêm người đi bộ khuất sau xe buýt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại đoạn đường dưới cầu vượt thép như ảnh 20, mặt đường lộ ô vuông texture và thiếu mưa. Bánh trước xe buýt đâm lên mép vỉa hè phải; rất xa phía bên trái dưới gầm cầu có 1 xe con rất nhỏ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. `car #4` ở xa chỉ còn `9×4 px` (dù `vis=1.00` do không bị che) — quá nhỏ nên cần lọc bỏ.
- Cần cải thiện kịch bản: Tránh để đầu xe buýt leo lề phải, giảm lặp góc cầu vượt và đặt ngưỡng lọc diện tích tối thiểu cho xe ở quá xa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Phần đuôi bên trái xe buýt đâm xuyên vào một bức tường tối đen, mất khoảng 20% thân sau xe; đầu xe sát tường chắn đá bên phải. Người đi bộ đứng sát mảng tường tối nên thân bị chìm màu, không thấy mưa và không có xe con.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) mask và box cắt sát mép tường che bên trái; `person #3` (`vis=1.00`) sát người dù vùng ảnh tối.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn xe buýt để không đâm xuyên tường và bỏ các đoạn đường dốc kẹp tường kín này.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại góc phố trước tòa nhà cao tầng giống ảnh 12, không thấy hạt mưa. Có thêm người đi bộ thứ hai mặc áo caro quần jeans đứng trên vỉa hè phải nhưng tách rời hẳn, không tạo ca che khuất sau xe buýt; không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) đều bám sát vật, đủ nhãn.
- Cần cải thiện kịch bản: Đặt người đi bộ phụ di chuyển ở phía sau xe buýt thay vì đứng yên trên lề, thêm xe con và bật mưa rõ hơn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Lặp lại kiểu ngã tư đèn giao thông giống ảnh 03 và 19, thiếu hạt mưa. Đuôi xe buýt sát đảo phân cách trái còn bánh trước đè lên vỉa hè phải ngay sát chân cột đèn; không thấy xe con hay người phụ nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, không sót đối tượng.
- Cần cải thiện kịch bản: Lùi xe buýt vào giữa lòng đường để bánh trước không leo vỉa hè sát cột đèn và bổ sung xe con ở làn giao cắt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tiếp tục lặp lại đoạn tường chắn đá bên phải như nhiều ảnh trước, đèn xe dội loá trắng lên tường và thiếu hạt mưa rơi. Dưới gầm đuôi xe buýt bên trái có lộ gầm và ánh đèn đỏ của 1 xe con ẩn phía sau (`car #2`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. `car #2` chỉ lộ dải gầm cao 11 px dưới đuôi xe buýt (`vis=0.09`) — bị che hơn 90% nên lọc bỏ.
- Cần cải thiện kịch bản: Giảm trùng lặp góc tường đá, cho xe con phía sau ló đầu/đuôi ra rõ hơn thay vì chỉ hở gầm và tăng hiệu ứng mưa.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Đặt xe buýt thiếu kiểm tra va chạm và bề ngang đường: xuyên cây (`097fbf54.png`), xuyên trụ cầu/tường (`a126bc19.png`, `dc597ecd.png`), bị cột hầm cắt đôi (`ba18d40f.png`), leo vỉa hè/bãi cỏ ở gần chục ảnh hoặc spawn nhầm vào đường hầm (`40394169.png`, `aa16401a.png`, `ba18d40f.png`).
  2. Thời tiết mưa chưa đạt S-01 và mặt đường còn giả: cả 30 ảnh gần như không thấy hạt mưa rơi hay sương rõ, nhiều frame lộ rõ các ô vuông ghép texture trên mặt đường.
  3. Cảnh và đối tượng đơn điệu, mật độ thưa: toàn bộ 30 ảnh dùng đúng 1 model người đi bộ chính áo nâu vàng; phần lớn chỉ có 1 xe buýt + 1 người, thiếu xe con quanh xe buýt; nhiều góc map lặp lại liên tục (tường đá, ngã tư, đường hầm, cầu vượt). Ngoài ra có nhiều nhãn `car` quá nhỏ hoặc chỉ hở gầm 3–11 px (`vis < 0.1`) cần lọc.
- Tình huống còn thiếu:
  - Người đi bộ khuất một phần sau xe buýt hoặc mới ló ra nửa thân (2 ảnh có thêm người thứ hai là `8a6f0943.png` và `e04b23dc.png` nhưng đều đứng trên vỉa hè lộ 100%).
  - Đối tượng đa dạng hơn: trẻ em, người mặc đồ tối/áo mưa, người đi xe hai bánh.
  - Thời tiết khắc nghiệt thấy rõ (mưa lớn, sương mù dày, ngược sáng đèn pha) và cảnh phố đông đúc, ngõ hẹp kiểu Việt Nam.
- Đề xuất kịch bản cho lần chạy sau:
  - Lọc bỏ waypoint trong hầm và đoạn đường hẹp sát tường chắn; kiểm tra va chạm 3D trước khi spawn để xe buýt không cắt xuyên cây, cột, tường hay leo vỉa hè.
  - Tăng thông số mưa và sương (`precipitation` ~70–85, `fog_density` ~25–35) kèm giọt nước/nhòe nhẹ trên camera, sửa vật liệu mặt đường tránh lộ ô vuông tiling.
  - Randomize nhiều mẫu người đi bộ (cả trẻ em, trang phục tối màu), tạo chuỗi frame người thứ hai ló dần từ sau xe buýt (`vis` từ 0.2 lên 1.0) và ép có 2–5 xe con trong tầm nhìn camera.
  - Lọc bỏ nhãn có `visibility < 0.2` hoặc box dưới 20×20 px (mảnh gầm xe dưới xe buýt, xe ở quá xa) và loại/tách các ca bị vật cản cắt đôi thân xe.
