# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối, đèn đường đã bật. Đường hơi ẩm nhưng không thấy mưa rơi. Xe buýt nằm ngang đường, người đi bộ băng qua giữa hai bánh xe. Xe buýt trông khá gần, chắc chưa tới 10 m. Không thấy xe con nào phía trước.
- Nhận xét nhãn: Box xe buýt và người đều sát. Nhiều xe với người khác có trong nhãn nhưng không nhìn thấy (bbox null) nên bỏ.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa hơn (10–12 m), tăng mưa để thấy rõ, thêm xe con chạy phía trước.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường có phản chiếu nước khá rõ. Lỗi nặng: cây thông đâm xuyên qua thân xe buýt, đầu xe dính vào tường. Người đi bộ đứng sát đầu xe. Nhìn là biết cảnh giả.
- Nhận xét nhãn: Box sát, mask đã trừ phần lá cây che. Nhưng ảnh bị lỗi xuyên vật nên mình nghĩ nên bỏ cả ảnh.
- Cần cải thiện kịch bản: Cần kiểm tra để xe buýt không chồng lên cây, tường khi đặt vào cảnh.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đường rộng gần ngã tư, có đèn đường, xa xa hơi mờ sương. Đường hơi ướt, không có mưa rơi. Người băng qua giữa hai bánh, xe buýt đặt đúng. Cảnh khá vắng, không có xe nào khác.
- Nhận xét nhãn: Box sát, mask sạch. Ảnh này ổn, giữ lại.
- Cần cải thiện kịch bản: Thêm vài ảnh người mới ló ra từ đầu xe (bị che một nửa); thêm xe cho đỡ vắng.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây bên trái che đuôi xe buýt, bánh sau xe leo lên vỉa hè. Người đứng trên vỉa hè cạnh gốc cây chứ chưa băng qua đường. Có một xe đỏ chạy bên phải.
- Nhận xét nhãn: Box xe buýt, người và xe đỏ đều sát. Mask không lấn sang thân cây.
- Cần cải thiện kịch bản: Cho người đứng dưới lòng đường trước xe buýt, không để xe leo lên vỉa hè.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt quá gần, chiếm gần hết ảnh, đầu xe đè lên lề và bồn hoa. Người đứng giữa thân xe. Phía xa sau đầu xe có một xe buýt đỏ nhỏ.
- Nhận xét nhãn: Có một box xe chỉ là dải mỏng dưới gầm xe buýt (vis 0.01), nên bỏ. Xe buýt đỏ ở xa không có nhãn, bị thiếu.
- Cần cải thiện kịch bản: Đặt xe buýt xa hơn, không cho đè lên lề hay đồ vật.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường hai làn, nhà mái đỏ bên phải. Mặt đường gần như khô, không giống đêm mưa. Người đi gần bánh trước.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng độ ướt mặt đường; cho người xuất hiện ở nhiều vị trí khác nhau.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có xe con màu tối đỗ bên trái, tòa nhà đỏ bên phải. Dưới gầm xe buýt có ánh đèn đỏ, chắc có xe phía sau. Người đi giữa thân xe, đường ướt nhẹ.
- Nhận xét nhãn: Xe bên trái box sát. Có một box xe chỉ thấy qua gầm xe buýt, quá nhỏ (vis 0.18), nên bỏ.
- Cần cải thiện kịch bản: Cho xe phía sau ló ra một phần đầu hoặc đuôi để có ca bị che khuất.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh ở trong hầm, đèn rất sáng. Đường có vũng nước nhưng trong hầm thì không có mưa, không đúng kịch bản. Đuôi xe buýt dính vào cột bê tông.
- Nhận xét nhãn: Box người và xe buýt sát. Có một box xe là dải nhỏ dưới gầm (vis 0.03), bỏ.
- Cần cải thiện kịch bản: Không đặt cảnh mưa trong hầm; tránh để xe buýt chạm cột.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khu nhà trắng, đầu xe buýt gần như chạm vào tường nhà. Người đi gần đầu xe. Đường hơi ướt, cảnh vắng.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Để xe buýt cách xa tường; thêm xe cộ cho đông hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua có bãi cỏ, nhà kiểu ngoại ô. Xe buýt nằm chéo theo đường cong chứ không ngang đường. Người đi cạnh bánh sau. Rất vắng.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Nên chọn đoạn đường thẳng trong phố, đông xe hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, tường gạch, cây lá vàng. Cả cảnh chỉ có xe buýt và một người, quá vắng so với kịch bản. Đường ướt, hơi có sương.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số xe và người trong cảnh; thêm xe đỗ ven đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt rất gần, chiếm gần hết chiều ngang, đầu xe sát tòa nhà. Người đứng ngay trước bánh sau. Đường ướt.
- Nhận xét nhãn: Box sát. Nhãn có rất nhiều xe và người nhưng không ai lọt vào ảnh, bỏ hết mấy cái đó.
- Cần cải thiện kịch bản: Cho xe và người xuất hiện gần camera hơn để thấy được trong ảnh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tường đá bên phải bị đèn xe buýt chiếu thành vệt chói. Đầu xe sát tường. Người đi gần đầu xe. Có một xe nhỏ ở xa sau đuôi xe buýt.
- Nhận xét nhãn: Xe nhỏ sau đuôi (vis 0.27) khá bé, có thể giữ và đánh dấu bị che. Một box xe dưới gầm (vis 0.03) thì bỏ.
- Cần cải thiện kịch bản: Đổi chỗ khác, cảnh tường đá này lặp lại ở nhiều ảnh (02, 15, 30).

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Có một xe thể thao đỏ chạy bên phải, sau đầu xe buýt. Đường khá khô. Người đi giữa thân xe.
- Nhận xét nhãn: Box xe đỏ, người và xe buýt đều sát.
- Cần cải thiện kịch bản: Ảnh có xe chạy ngang nên đỡ trống, nhưng cần tăng mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá bên phải, đầu xe gần chạm tường. Người đứng ngay đầu xe. Đường có vũng nước.
- Nhận xét nhãn: Box người sát dù đứng chồng lên xe buýt. Nhãn có nhiều xe, người nhưng không thấy trong ảnh.
- Cần cải thiện kịch bản: Đổi vị trí cho bớt lặp nền; đưa xe cộ vào trong tầm nhìn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ảnh duy nhất có thêm một người khác (cô gái áo xanh) đứng trên vỉa hè. Có ghế đá, thùng rác. Người chính đi cạnh bánh trước. Đường ướt rõ.
- Nhận xét nhãn: Box của cả hai người và xe buýt đều sát.
- Cần cải thiện kịch bản: Thêm nhiều kiểu người đi bộ khác nhau, hiện gần như ảnh nào cũng cùng một người.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Tường gạch, nhà mái ngói ở xa. Người đi ở phía đuôi xe. Đường ướt, có phản chiếu. Rất vắng.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm người và xe cho đông hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Có hàng rào trắng, cây và mũi tên rẽ trên đường. Người đi giữa thân xe. Đường ướt nhẹ.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Thử đặt xe buýt hơi chéo để có góc nhìn khác.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư đang đèn đỏ, dãy nhà gạch đỏ. Đường có vũng nước. Người đi giữa. Đèn đỏ mà không có xe nào chờ, hơi lạ.
- Nhận xét nhãn: Box người hơi hẹp vì người đi nghiêng nhưng vẫn sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm vài xe dừng chờ đèn ở ngã tư.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu, đầu xe buýt chạm cột bê tông. Người đi cạnh bánh trước. Đường ướt.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Dưới cầu không có mưa nên không hợp kịch bản, đổi chỗ khác.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Có xe con bật đèn ló ra sau đuôi xe buýt bên trái. Người đi phía đuôi xe. Đường ướt, hơi sương.
- Nhận xét nhãn: Xe ló ra (vis 0.58) box sát phần thấy, giữ lại. Có một box xe chỉ vài pixel, bỏ.
- Cần cải thiện kịch bản: Ca bị che khuất này tốt, nên có thêm vài ảnh như vậy.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, cột lớn che đuôi xe buýt. Người đi cạnh bánh trước. Không có mưa vì ở trong hầm.
- Nhận xét nhãn: Box xe buýt chỉ bao phần thấy được, đúng. Box người sát.
- Cần cải thiện kịch bản: Bỏ cảnh trong hầm; nền hầm này lặp lại ở ảnh 08 và 24.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới gầm cầu sắt màu vàng, bụi cây và ghế đá bên trái. Đầu xe buýt ép sát tường nhà. Người đi giữa. Vật đen ở mép phải là bệ tượng, không phải người.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Tránh gầm cầu, để xe cách tường, thêm xe cộ.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Hầm tối, cột bê tông chắn giữa thân xe buýt. Người đứng trước cột trong bóng tối, nhìn gần như không thấy.
- Nhận xét nhãn: Box xe buýt kéo qua cột là hợp lý. Người có vis 1.0 nhưng thực tế rất khó thấy vì quá tối, nên đánh dấu là ảnh khó.
- Cần cải thiện kịch bản: Bỏ cảnh trong hầm; nên có cách đánh dấu vật bị tối quá.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối nhất, có vạch sang đường phía trước, là ảnh duy nhất có vạch này. Có xe đỏ ló sau đầu xe buýt. Người đi gần đầu xe.
- Nhận xét nhãn: Xe đỏ (vis 0.46) box sát, giữ lại. Có một box xe chỉ 3×3 px, bỏ.
- Cần cải thiện kịch bản: Nên có thêm ảnh người đi đúng trên vạch sang đường như ảnh này.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới gầm cầu vàng, đường ướt có vũng nước. Người đi giữa thân xe. Có một xe rất nhỏ ở xa bên trái.
- Nhận xét nhãn: Xe ở xa chỉ khoảng 9×4 px, quá nhỏ, bỏ. Còn lại box sát.
- Cần cải thiện kịch bản: Cảnh gầm cầu vàng lặp lại (20, 23), nên đổi chỗ.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ngõ hẹp, tường tối bên trái che đuôi xe buýt. Người đứng ở đuôi xe trong bóng tối, chỉ thấy rõ chân.
- Nhận xét nhãn: Box người hẹp nhưng sát. Người này khó thấy nên đánh dấu là ảnh khó.
- Cần cải thiện kịch bản: Giữ làm ca khó (tối và bị che), có thể thêm vài ảnh tương tự.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Khu nhà cao tầng. Người chính ở đầu xe, có thêm một người áo ca rô đứng trên vỉa hè bên phải. Đường ướt nhẹ.
- Nhận xét nhãn: Box của cả hai người và xe buýt đều sát.
- Cần cải thiện kịch bản: Nên có thêm người trên vỉa hè hoặc nhiều người cùng băng qua.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư, có cột trắng ngay trước đầu xe buýt. Bánh trước leo lên lề nên xe hơi nghiêng. Đường khá khô.
- Nhận xét nhãn: Box sát, không thiếu nhãn.
- Cần cải thiện kịch bản: Để xe buýt nằm đúng trên mặt đường; tăng độ ướt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải bị đèn chiếu chói giống ảnh 13. Đầu xe sát tường. Người đi cạnh bánh trước.
- Nhận xét nhãn: Có một box xe là dải mỏng dưới gầm (vis 0.09), bỏ. Còn lại box sát.
- Cần cải thiện kịch bản: Đổi vị trí vì nền tường đá lặp nhiều; lùi xe buýt ra xa hơn.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Xe buýt đặt quá gần (nhìn chỉ khoảng 5 m chứ không phải 10–12 m) và nhiều ảnh bị dính vào cây, tường, cột hoặc leo lên lề (02, 05, 08, 13, 15, 20, 29…).
  2. Không thấy mưa rơi ở ảnh nào, đường chỉ ẩm hoặc có vũng, vài ảnh gần như khô. Một số ảnh lại nằm trong hầm hoặc dưới cầu nên không hợp với cảnh mưa.
  3. Ít đa dạng: gần như ảnh nào cũng cùng một người đi bộ, cùng một xe buýt nằm ngang, nền lặp lại (tường đá, hầm, gầm cầu vàng). Cảnh thì vắng, nhãn có nhiều xe và người nhưng không lọt vào ảnh.
- Tình huống còn thiếu: người ló ra một phần từ sau xe buýt, trẻ em, nhiều người cùng băng qua, xe con chạy phía trước, mưa to thật sự, sương mù hoặc ngược sáng, đường đông giờ tan tầm, bối cảnh đường phố Việt Nam.
- Đề xuất kịch bản cho lần chạy sau: đặt xe buýt đúng 10–12 m và không chồng lên vật khác; tăng mưa và độ ướt mặt đường; không chọn cảnh trong hầm hay dưới cầu; dùng nhiều kiểu người đi bộ khác nhau, có trẻ em; cho xe và người xuất hiện gần camera hơn; đổi vị trí và bản đồ để nền bớt lặp; khi dùng nhãn thì bỏ các vật không thấy hoặc quá nhỏ.
