# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, thư viện `diffusers`, fp16) chạy trên Google Colab GPU T4, kích thước ảnh 768×432. Tuân thủ giấy phép CreativeML OpenRAIL-M.
- Prompt (ghi các prompt đã dùng):
  - G1 – Trẻ em ló ra từ sau xe buýt đỗ: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - G2 – Đêm mưa, người băng qua đường: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` → lần đầu ra ảnh cận cảnh/macro nên sinh lại với prompt sửa: `[ghi prompt G2 đã sửa]`
  - G3 – Ngõ hẹp ban ngày: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - G4 – Sương mù: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - G5 – Giờ tan tầm: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` → lần đầu ra góc nhìn từ trên cao (aerial) nên sinh lại với prompt sửa: `[ghi prompt G5 đã sửa]`
- Số ảnh sinh ra: 40 ảnh lần đầu (8 ảnh/nhóm) + [số ảnh sinh lại cho G2, G5]            Số ảnh giữ lại: 27 (G1: 6, G2: 5, G3: 5, G4: 6, G5: 5)
  - Loại bỏ: ảnh sai góc nhìn (macro, nhìn từ trên cao, không phải dashcam) và ảnh người/xe biến dạng nặng.
- Lỗi thường gặp ở ảnh AI:
  - **Không theo đúng nội dung prompt:** G1 không có ảnh nào có xe buýt, model thay bằng ô tô con nên chưa đúng ca "trẻ em ló ra sau xe buýt". G3 hầu như chỉ có xe máy, không có ô tô đỗ trong ngõ. G4 chỉ có g4_06 là có xe buýt.
  - **Góc nhìn không nhất quán:** nhiều ảnh không giống camera trên xe. Ví dụ g1_05 là ảnh chụp chân dung trẻ em ngang tầm mắt; g2_01 và g5_05 thì thấy cả nắp capo hoặc táp-lô.
  - **Chữ và biển số vô nghĩa:** biển hiệu, biển số và chữ trên xe buýt (g2_02, g5_01, g5_02) là ký tự lộn xộn, không ra tiếng Việt.
  - **Chi tiết vật thể sai:** xe ô tô kiểu dáng cũ, giống nhau. Người ở xa bị nhòe, mất tay chân. Trong ảnh mưa đêm, đèn bị nhòe thành vệt sáng nên khó xác định ranh giới xe.
  - **Bối cảnh chưa thật sự Việt Nam:** nhà cửa, xe cộ mang nét Đông Nam Á/Nam Á chung chung. Xe buýt màu đỏ kiểu nước ngoài, không giống xe buýt Hà Nội.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** bối cảnh đa dạng hơn hẳn (ngõ hẹp, sương mù, đêm mưa có phản chiếu thật, phố đông giờ tan tầm), trông giống ảnh thật hơn, có người đi xe máy và trẻ em – những thứ lô CARLA không có. Mưa và sương thể hiện rõ hơn CARLA (CARLA đặt mưa 42 nhưng không thấy hạt mưa).
  - **Kém:** không kiểm soát được vị trí, khoảng cách, số lượng vật (xe buýt không đặt được ở 10–12 m, có khi không xuất hiện). Không có nhãn sẵn nên phải gán box tay, trong khi CARLA cho sẵn box, mask và visibility chính xác. Ảnh không tái lập được theo tham số, còn hình học và chữ thì có lỗi. Vì vậy ảnh AI hợp để bổ sung độ đa dạng, còn CARLA hợp để sinh ca có kiểm soát và nhãn chính xác.
