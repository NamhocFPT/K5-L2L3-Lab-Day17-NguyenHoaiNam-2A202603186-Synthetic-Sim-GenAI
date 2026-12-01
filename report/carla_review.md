# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh về đêm tối hẳn (bầu trời đen), không phải sắc chập tối như S-01 yêu cầu; mặt đường có vệt ướt phản chiếu đèn nhưng không thấy hạt mưa rơi. Bus đỗ gần vuông góc đường, khoảng cách hợp lý, chỉ 1 người băng qua, không có xe nào khác trong khung — mật độ thấp hơn nhiều so với yêu cầu tối đa 40 xe/20 người.
- Nhận xét nhãn: Box bus (vis 0.99) và person (vis 1.00) đều sát vật, không có vật nào quá nhỏ hay bị che cần lọc.
- Cần cải thiện kịch bản: Chỉnh lại góc mặt trời để ra đúng sắc chập tối thay vì đêm đen hoàn toàn; thêm xe/người nền gần camera hơn để tăng mật độ giao thông.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Một cành cây lớn che một phần nóc và đầu bus (nền hầm/tường gạch bên phải); vẫn là cảnh đêm đen, không thấy mưa rơi. Chỉ 1 người, không có xe khác.
- Nhận xét nhãn: Box bus vis 0.94 (giảm nhẹ do tán cây che) và person vis 1.00 vẫn sát vật, chưa cần lọc vì visibility còn cao.
- Cần cải thiện kịch bản: Nên tránh đặt cây che ngay trước đầu xe nếu muốn giữ ca 'rõ toàn bộ xe buýt'; tăng mật độ xe/người.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Quảng trường rộng, có đèn giao thông đỏ ở xa bên phải, nền tòa nhà trắng; cảnh vẫn là đêm đen, không có xe nào khác ngoài bus.
- Nhận xét nhãn: Box bus (vis 0.99) và person (vis 1.00) sát vật, không có vật phụ gây nhiễu.
- Cần cải thiện kịch bản: Bổ sung thêm 1 xe con phía trước như mô tả kịch bản (hiện khung này hoàn toàn không có xe nào).

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Có 1 xe con đậu xa bên phải khung hình (đèn đỏ hậu, cạnh cần cẩu công trường) — đáp ứng đúng chi tiết 'một xe con phía trước' của kịch bản, dù vị trí hơi lệch ra rìa ảnh.
- Nhận xét nhãn: Box bus (vis 0.93), person (vis 1.00) và car (vis 1.00) đều sát vật, nhãn tốt.
- Cần cải thiện kịch bản: Giữ nguyên bố cục nhưng kéo xe con vào gần tâm khung hơn để rõ vai trò 'xe phía trước'.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Cây lớn che một phần đầu bus; có một vệt gần như vô hình được gán là 'car' (bbox 77x5px) thực chất chỉ là phản chiếu sát mép dưới khung, không phải xe thật.
- Nhận xét nhãn: Box bus (vis 0.99) và person (vis 1.00) ổn; riêng car vis chỉ 0.01, bbox 77x5px — quá nhỏ/vô nghĩa, nên lọc bỏ khỏi nhãn thay vì giữ.
- Cần cải thiện kịch bản: Rà lại script sinh nhãn để không tạo box cho vật có visibility gần 0; nếu muốn có xe thật trong khung thì đặt xe gần camera hơn.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Có 1 xe con màu xanh chạy/đậu rõ ràng ở làn bên phải (car #16) — đúng chi tiết 'xe chạy tự do trên bản đồ' của kịch bản; nền tường gạch sáng đèn.
- Nhận xét nhãn: Box bus (vis 0.98), person (vis 1.00), car (vis 1.00) đều sát vật, không vật nào cần lọc.
- Cần cải thiện kịch bản: Đây là một trong số ít ảnh có xe nền đúng yêu cầu — nên nhân rộng kiểu bố cục này ở lần chạy sau.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có 1 xe hơi tối màu đậu bên trái vỉa hè (car #12, rõ nét); ngoài ra có thêm một vệt xe gần như vô hình ngay dưới gầm bus (car #7). Nền chung cư đỏ.
- Nhận xét nhãn: Box car #12 (vis 0.94) sát vật, giữ được. Car #7 chỉ vis 0.18, bbox 82x18px dẹt — nên lọc vì gần như không thấy được trong ảnh.
- Cần cải thiện kịch bản: Giữ ca có xe đậu ven đường (car #12) làm mẫu tốt; bỏ bớt các xe phụ visibility quá thấp khỏi kịch bản sinh nhãn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bus đỗ bên trong gara/hầm đỗ xe (cột bê tông, tường gạch men trắng) chứ không phải đường khu dân cư ngoài trời như kịch bản mô tả — bối cảnh không khớp S-01. Có thêm một vệt xe gần như vô hình phía trước bánh bus.
- Nhận xét nhãn: Box bus (vis 0.99) và person (vis 1.00) vẫn sát vật dù bối cảnh sai; car có vis chỉ 0.03 — nên lọc, gần như không nhìn thấy.
- Cần cải thiện kịch bản: Đổi lại map/vị trí spawn để bus luôn nằm trên đường ngoài trời khu dân cư, không lọt vào không gian kín như gara/hầm.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Nền tòa nhà có biểu tượng chữ thập đỏ kiểu bệnh viện/trạm y tế, đèn cột cao chiếu sáng rõ bus; không có xe nào khác, chỉ 1 người băng qua.
- Nhận xét nhãn: Box bus (vis 0.99) và person (vis 1.00) sát vật, không có vấn đề nhãn.
- Cần cải thiện kịch bản: Bối cảnh tòa nhà này khá đặc thù (biển chữ thập) — nên đa dạng hoá bằng nhà dân thông thường hơn cho đúng 'khu dân cư'.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu nhà dân có hàng rào gỗ và cây, đúng tinh thần 'khu dân cư' của kịch bản nhất trong số các ảnh đã xem; vẫn là cảnh đêm đen, không có xe khác.
- Nhận xét nhãn: Box bus (vis 0.98) và person (vis 1.00) sát vật, không có vấn đề.
- Cần cải thiện kịch bản: Nên lấy bối cảnh kiểu này làm chuẩn, nhân rộng thêm nhiều góc nhà dân tương tự thay vì các bối cảnh phi dân cư (gara, cầu vượt...).

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Bus đỗ cạnh lối dốc xuống hầm để xe chung cư; phía xa bên phải đường có một xe con với đèn pha đỏ nhìn thấy khá rõ bằng mắt thường trong ảnh RGB.
- Nhận xét nhãn: Chỉ có nhãn bus (vis 0.99) và person (vis 1.00) — xe con nhìn thấy rõ ở hậu cảnh lại KHÔNG có box car nào trong overlay, tức bị bỏ sót nhãn (false negative), không phải do quá nhỏ.
- Cần cải thiện kịch bản: Kiểm tra lại script/pipeline sinh nhãn: vật thể xe con rõ ràng trong khung nhưng không được ghi nhận — có thể do ngưỡng khoảng cách/kích thước lọc quá chặt, cần nới để không bỏ sót xe thật.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Quảng trường rộng, nhiều cột đèn, không có xe nào khác; bus nhìn hơi xa hơn các ảnh khác nên bbox bus rộng hơn bình thường.
- Nhận xét nhãn: Box bus (vis 0.98) và person (vis 1.00) sát vật.
- Cần cải thiện kịch bản: Bổ sung xe/người nền vì khung cảnh rộng này rất hợp để thể hiện mật độ giao thông cao hơn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Có 1 xe con bị che gần hết, chỉ lộ một góc nhỏ sát vệ đường bên phải (car, vis 0.27); thêm một vệt xe gần như vô hình khác dưới gầm bus. Nền phố nhiều cửa hàng.
- Nhận xét nhãn: Box bus (vis 0.99), person (vis 1.00) ổn; car vis 0.27 với bbox 23x29px khá nhỏ — biên giới giữ/lọc, có thể giữ làm ca 'xe bị che nặng' nhưng cần ghi chú occluded; car còn lại vis 0.03 nên lọc hẳn.
- Cần cải thiện kịch bản: Giữ lại ca xe bị che một phần (vis 0.27) làm ví dụ huấn luyện occlusion, nhưng tăng độ hiện diện (ít nhất 1 phần thân xe rõ hơn) thay vì chỉ lộ một góc.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Có 1 xe màu đỏ đậu/di chuyển rõ ràng bên phải đường, nền chung cư cao tầng và xe thể thao màu đỏ nổi bật.
- Nhận xét nhãn: Box bus (vis 0.99), person (vis 1.00), car (vis 0.97) đều sát vật, nhãn tốt, không cần lọc gì.
- Cần cải thiện kịch bản: Đây là ca mẫu tốt (đủ bus + person + car rõ nét) — nên lấy làm chuẩn tỉ lệ xuất hiện xe nền cho các lần chạy sau.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Bối cảnh khu dân cư tương tự ảnh '506e3c94' nhưng góc máy xa hơn một chút; không có xe nào khác, chỉ 1 người.
- Nhận xét nhãn: Box bus (vis 0.98) và person (vis 1.00) sát vật.
- Cần cải thiện kịch bản: Khung cảnh lặp khá giống ảnh khác trong lô — nên đa dạng hoá thêm vị trí bus/người thay vì lặp bố cục.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có thêm một người đi bộ thứ hai đứng trên vỉa hè cạnh ghế đá (nữ, áo xanh lá, tóc vàng) — khác hẳn nhân vật nam lặp lại ở gần như toàn bộ các ảnh khác, đây là một trong số rất ít ảnh có đa dạng nhân vật.
- Nhận xét nhãn: Box bus (vis 0.98), person #3 băng qua đường (vis 1.00) và person #7 đứng vỉa hè (vis 1.00) đều sát vật.
- Cần cải thiện kịch bản: Nên nhân rộng việc dùng nhiều mẫu người đi bộ khác nhau như ảnh này cho toàn bộ lô, thay vì chỉ xuất hiện ở 1-2 ảnh hiếm hoi.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Nền tường gạch kiểu công nghiệp/nhà kho, không có xe nào khác, chỉ 1 người băng qua.
- Nhận xét nhãn: Box bus (vis 0.98) và person (vis 1.00) sát vật.
- Cần cải thiện kịch bản: Thêm chi tiết khu dân cư (nhà, cây, hàng rào) thay vì tường gạch trơn để đúng bối cảnh 'khu dân cư' hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Nền nhà dân có hàng rào gỗ, cây mùa thu lá vàng — bối cảnh khu dân cư khá hợp lý; không có xe nào khác.
- Nhận xét nhãn: Box bus (vis 0.99) và person (vis 1.00) sát vật.
- Cần cải thiện kịch bản: Bối cảnh ổn, chỉ cần bổ sung thêm xe/người nền để tăng mật độ giao thông theo kịch bản.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Có đèn giao thông đỏ ở cả hai phía xa, quảng trường/giao lộ rộng; không có xe nào khác ngoài bus.
- Nhận xét nhãn: Box bus (vis 0.99) và person (vis 1.00) sát vật, person có bbox hẹp hơn một chút (27px rộng) do góc nghiêng nhưng vẫn khớp hình.
- Cần cải thiện kịch bản: Thêm xe dừng đèn đỏ ở giao lộ này sẽ hợp lý và tăng mật độ giao thông đúng bối cảnh.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bus đỗ ngay dưới gầm cầu vượt/đường trên cao (dầm bê tông phía trên đầu) — không phải khu dân cư mở như kịch bản mô tả.
- Nhận xét nhãn: Box bus (vis 0.99) và person (vis 1.00) vẫn sát vật dù bối cảnh không khớp kịch bản.
- Cần cải thiện kịch bản: Tránh spawn bus ngay dưới gầm cầu vượt trừ khi chủ đích tạo tình huống khuất tầm nhìn do công trình; nếu không thì đổi về đường khu dân cư thông thường.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Bus đỗ dưới gầm cầu vượt tương tự ảnh 'a126bc19'; có thêm 1 xe con tối màu đậu bên trái, bị che một phần ở bánh sau.
- Nhận xét nhãn: Box bus (vis 0.98), person (vis 1.00) sát vật; car chính vis 0.58 (bbox che một phần, hợp lý để giữ làm ca occlusion nhẹ); còn 1 car khác vis 0.00 bbox 6x2px — nên lọc vì vô nghĩa.
- Cần cải thiện kịch bản: Giữ ca xe bị che một phần (vis 0.58) làm ví dụ huấn luyện, nhưng đổi bối cảnh khỏi gầm cầu vượt để đúng kịch bản khu dân cư hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột bê tông của cầu vượt che một phần đầu xe buýt, khiến chỉ còn thấy phần thân sau rõ, đúng kiểu tình huống 'vật cản che khuất một phần' — nên giữ ảnh này làm ca che khuất thay vì loại.
- Nhận xét nhãn: Box bus vis giảm còn 0.86 do bị cột che — vẫn còn đủ cao để giữ nhãn, không cần lọc; person (vis 1.00) sát vật.
- Cần cải thiện kịch bản: Giữ nguyên ca che khuất này, nhưng nên có thêm vài frame khác với mức che nhẹ hơn (ví dụ chỉ che 10-20% xe) để đa dạng mức độ occlusion.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Nền có ghế đá công viên, cửa cuốn gara màu xanh — bối cảnh khu dân cư/ngõ phố hợp lý; không có xe nào khác.
- Nhận xét nhãn: Box bus (vis 0.98) và person (vis 1.00) sát vật.
- Cần cải thiện kịch bản: Bổ sung xe/người nền để tăng mật độ, bối cảnh hiện tại đã khá ổn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bus đỗ trong hầm đỗ xe tối, bị một cột bê tông lớn che gần nửa thân xe (chỉ còn lộ phần đuôi và một phần hông) — mức occlusion nặng nhất trong cả lô.
- Nhận xét nhãn: Box bus vis chỉ còn 0.66 — thấp nhất trong 30 ảnh do bị cột che gần nửa xe; vẫn nên giữ nhãn vì object vẫn còn >50% hiện diện, nhưng cần đánh dấu occluded rõ. Person (vis 1.00) sát vật.
- Cần cải thiện kịch bản: Nếu muốn giữ ca che khuất nặng này thì nên tăng sáng khu vực trong hầm để nhìn rõ phần xe còn lại hơn; nếu không chủ đích thì tránh spawn bus trong hầm kín.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Có vạch sang đường (zebra crossing) kẻ sọc trắng rõ trên mặt đường ngay trước bus — khớp đúng nhất với mô tả 'người đi bộ băng qua đường' của kịch bản S-01 trong cả lô 30 ảnh. Ảnh cũng tối/mờ hơn hẳn các ảnh khác, giống hiệu ứng sương hoặc mưa nặng hơn. Có 1 xe đỏ phía xa bên phải.
- Nhận xét nhãn: Box bus (vis 0.99) và person (vis 1.00) sát vật; car (vis 0.46) hơi mờ nhưng vẫn giữ được; còn 1 car khác vis 0.00 bbox 3x3px — nên lọc vì vô nghĩa.
- Cần cải thiện kịch bản: Đây là ca mẫu tốt nhất (có vạch sang đường + sương/mưa rõ) — nên nhân rộng kiểu bối cảnh này; cần đảm bảo đủ sáng để vẫn nhìn rõ người/xe dù trời mờ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Bus đỗ dưới một công trình dầm gỗ/giàn giáo (như công trường hoặc mái che), không phải đường khu dân cư mở; có 1 xe con đậu xa bên trái, nhìn khá rõ.
- Nhận xét nhãn: Box bus (vis 0.99), person (vis 1.00), car (vis 1.00) đều sát vật, nhãn tốt dù bối cảnh không khớp kịch bản.
- Cần cải thiện kịch bản: Đổi bối cảnh về đường khu dân cư mở; giữ nguyên cách bố trí xe con rõ nét như ảnh này.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh thiếu sáng nặng nhất trong cả lô, khó phân biệt chi tiết người đi bộ (gần như chỉ thấy bóng đen); bus bị cắt khung hình bên trái nên chỉ thấy phần giữa/đuôi xe.
- Nhận xét nhãn: Box bus vis giảm còn 0.80 do bị cắt khung hình (không phải do vật cản) — vẫn giữ được nhưng ảnh quá tối khiến khó kiểm chứng bằng mắt; person (vis 1.00) theo nhãn nhưng ngoài đời khó nhận ra silhouette rõ ràng do thiếu sáng.
- Cần cải thiện kịch bản: Tăng mức phơi sáng/độ sáng đèn đường cho các khung bị cắt mép này, hoặc dịch camera để bus không bị cắt khung; cải thiện exposure chung cho các ca tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có thêm một người đi bộ thứ hai đứng xa bên phải gần cửa gara (nam, áo kẻ ca-rô) — giống trường hợp hiếm hoi ở ảnh '8a6f0943', cho thấy việc có 2 người khác diện mạo là khả thi nhưng ít khi xảy ra.
- Nhận xét nhãn: Box bus (vis 0.98), person #3 băng qua (vis 1.00) và person phụ đứng xa (vis 1.00) đều sát vật.
- Cần cải thiện kịch bản: Tăng tần suất xuất hiện người đi bộ phụ với diện mạo khác nhau (như ảnh này) trong toàn bộ lô thay vì chỉ 2/30 ảnh.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Có đèn giao thông đỏ phía xa, khu vực đỗ xe mở; không có xe nào khác ngoài bus.
- Nhận xét nhãn: Box bus (vis 0.98) và person (vis 1.00) sát vật.
- Cần cải thiện kịch bản: Bổ sung xe dừng đèn đỏ ở hậu cảnh để tăng mật độ giao thông và tính chân thực.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Nền tường đá hộc dưới một lối hầm nhỏ (gần giống cổng vào hầm để xe); có một vệt xe gần như vô hình phía dưới gầm bus.
- Nhận xét nhãn: Box bus (vis 0.98) và person (vis 1.00) sát vật; car vis chỉ 0.09, bbox 81x11px dẹt — nên lọc vì gần như không nhìn thấy trong ảnh.
- Cần cải thiện kịch bản: Đổi bối cảnh ra đường mở thay vì lối hầm; bỏ các nhãn xe gần như vô hình khỏi script sinh nhãn.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: Toàn bộ 30 ảnh đều là cảnh ban đêm tối đen chứ không phải sắc 'chập tối' (mặt trời -8 độ) như kịch bản S-01 yêu cầu, và không ảnh nào thấy rõ hạt mưa rơi dù thông số mưa=42 — chỉ có mặt đường ướt phản chiếu đèn. Người đi bộ chính gần như luôn là cùng một nhân vật nam duy nhất lặp lại suốt cả lô (chỉ 2/30 ảnh — '8a6f0943' và 'e04b23dc' — có thêm nhân vật thứ hai khác diện mạo), thiếu đa dạng nghiêm trọng. Mật độ giao thông thực tế rất thấp so với yêu cầu tối đa 40 xe/20 người đi bộ: đa số ảnh chỉ có 0-1 xe mờ ở xa, nhiều nhãn 'car' thực chất chỉ là vệt gần như vô hình (visibility dưới 0.2, ví dụ '2b359456', '40394169', 'f49a4e3a'...) cần lọc bỏ; một số ảnh còn đặt bus trong gara/hầm đỗ xe hoặc dưới gầm cầu vượt ('40394169', 'a126bc19', 'a3cc7d29', 'aa16401a', 'ba18d40f', 'd5f2d73a') thay vì đường khu dân cư mở, khiến cột bê tông che khuất tới 14-34% thân xe ở một vài ca.
- Tình huống còn thiếu: Không có frame nào trong cả lô ghi lại người thứ hai 'ló ra một nửa' từ sau xe buýt như mô tả kịch bản — các instance person phụ trong objects.json luôn có visibility=0 tuyệt đối (ẩn hoàn toàn), chưa từng chỉ hiện một phần để tạo ca occlusion trung gian. Chỉ có đúng 1/30 ảnh ('cac46a37') có vạch sang đường (zebra crossing) rõ ràng, phần lớn các ảnh còn lại chỉ là bus+người đứng giữa đường chứ chưa thể hiện rõ hành vi 'băng qua'. Phát hiện thêm 1 trường hợp nhãn bị bỏ sót thật sự ('5b7d2bfe'): có xe con hiện rõ trong ảnh RGB nhưng không có box car nào trong nhãn.
- Đề xuất kịch bản cho lần chạy sau: Chỉnh lại góc mặt trời về đúng mức chập tối thay vì ban đêm; dùng nhiều mẫu nhân vật đi bộ khác nhau (giới tính, trang phục, dáng người) thay vì lặp lại một model xuyên suốt; tăng số xe/người nền thực sự xuất hiện gần camera để đạt mật độ yêu cầu, đồng thời lọc các vật phụ có visibility dưới khoảng 0.2 khỏi nhãn thay vì giữ nguyên; tránh spawn bus trong không gian kín (gara/hầm/gầm cầu) trừ khi chủ đích tạo ca che khuất; cho người thứ hai phía sau bus ló ra một phần thay vì luôn ẩn hoàn toàn để có ca 'che khuất một phần' đúng như mô tả; thêm vạch sang đường ở nhiều vị trí hơn; tăng cường hiệu ứng mưa nhìn thấy được (hạt mưa/giọt nước trên kính) nếu muốn thể hiện rõ thời tiết mưa 42/100; và rà lại script sinh nhãn để không bỏ sót xe hiện rõ như ca '5b7d2bfe'.
