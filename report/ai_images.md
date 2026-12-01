# Ảnh sinh bằng AI

- Model / công cụ:
  1. Công cụ sinh ảnh AI tích hợp (sinh 15 ảnh ở độ phân giải 1376×768).
  2. `stable-diffusion-v1-5/stable-diffusion-v1-5` trên Google Colab (sinh thêm 22 ảnh độ phân giải 768×432, lọc giữ lại 10 ảnh đạt).
- Prompt (ghi các prompt đã dùng):
  - **15 ảnh từ công cụ tích hợp**:
    - **G1 (`g1_01`–`g1_03`)**: Góc nhìn dashcam trên đường phố Việt Nam (sáng / chiều âm u / chiều tà), xe buýt đỗ sát lề phải và học sinh (đồng phục hoặc đồ thường có ba lô) bước ra từ sau/trước xe buýt, có ô tô và xe máy xung quanh, không UI/watermark.
    - **G2 (`g2_01`–`g2_05`)**: Góc nhìn dashcam ban đêm ở Hà Nội/Việt Nam trời mưa lớn, hạt mưa rọi rõ trong đèn pha, đường ướt phản chiếu đèn, người mặc áo mưa/cầm ô băng qua vạch kẻ đường, ngã tư, trạm xe buýt cùng ô tô và xe buýt.
    - **G3 (`g3_01`–`g3_03`)**: Góc nhìn dashcam ban ngày trong ngõ hẹp Việt Nam (nhà ống, dây điện), nhiều ô tô và xe máy đỗ sát hai bên, người đi bộ bước ra quanh xe đỗ.
    - **G4 (`g4_01`–`g4_02`)**: Góc nhìn dashcam trên đường ngoại ô/đường đèo Việt Nam trong sương mù dày đặc, phía trước có xe buýt/xe khách và ô tô bật đèn hậu, người đi bộ đội nón lá hoặc mặc áo mưa bên lề/qua đường.
    - **G5 (`g5_01`–`g5_02`)**: Góc nhìn dashcam giờ tan tầm chiều muộn ở TP.HCM và ngã tư Hà Nội đông đúc, có xe buýt, nhiều ô tô, xe máy và người đi bộ qua đường.
  - **22 ảnh từ Stable Diffusion 1.5**: Dùng 5 prompt trong `SCENARIO.md`:
    - `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
    - `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
    - `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
    - `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
    - `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: 37 (15 + 22)            Số ảnh giữ lại: 25 (G1: 6, G2: 5, G3: 5, G4: 5, G5: 4; giữ 15/15 ảnh từ công cụ tích hợp và 10/22 ảnh từ SD 1.5, loại 12 ảnh SD 1.5 bị nhòe, biến dạng hoặc trống vật thể)
- Lỗi thường gặp ở ảnh AI:
  - **Ở SD 1.5**: Tỷ lệ ảnh hỏng cao (loại 12/22 ảnh): góc nhìn hay bị đẩy lên cao như flycam/cầu vượt thay vì dashcam (`g5_00`, `g5_03` và 2 ảnh loại ở G5), xe hơi biến dạng hoặc dính khối vào nhau, người và xe ban đêm bị nhòe bệt (`g2_00` và các ảnh loại ở G2), có chữ rác ở góc ảnh (`g5_01` bản SD), hoặc đường trống không có xe/người để gán nhãn (`g4_02` bản SD).
  - **Ở công cụ tích hợp**: Chữ trên biển hiệu, tên tuyến và biển số hay sai chính tả hoặc lặp (`NHÀ HÀNG MINH ĐỨC` lặp hai bên đường ở `g2_01`, `SA PHÊ PHẢO` ở `g5_01`, biển số lặp `123.45` ở `g1_01` và `g2_03`); vài chi tiết đời thực hơi lệch (người đi bộ đội mũ bảo hiểm ở `g3_02`, xe `VinBus` ghi tuyến `HÀ NỘI - BÃI CHÁY` ở `g1_02`); chân người đi bộ ban đêm dễ hòa vào vệt đèn pha trên đường ướt (`g2_05`).
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn CARLA**: Bối cảnh Việt Nam rất chân thực (nhà ống, ngõ hẹp, dây điện, xe máy, xe buýt đúng thực tế), ánh sáng, mưa rơi, sương mù và mặt đường ướt phản chiếu tự nhiên hơn hẳn. Người đi bộ cũng đa dạng (trẻ em, người lớn, áo mưa, ô, nón lá) chứ không lặp 1 model như CARLA.
  - **Kém CARLA**: Không có sẵn ground truth (phải tự vẽ box từng ảnh bằng tay, không có segmentation mask hay visibility); chất lượng không đồng đều (nhất là SD 1.5 phải sinh dư và lọc bỏ nhiều); khó kiểm soát chặt góc camera dashcam, số lượng vật thể hay chuỗi frame liên tiếp theo thời gian.
