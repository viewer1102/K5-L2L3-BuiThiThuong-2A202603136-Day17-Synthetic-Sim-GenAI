# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng — Xe buýt ngang đường trước dãy nhà đỏ, một người ở giữa làn. Trời tối nhưng hạt mưa không rõ.
- Nhận xét nhãn — Mask xe và người tách được dù box chồng nhau. Người hiện rõ toàn thân.
- Cần cải thiện kịch bản — Giữ vị trí camera, bắt đầu ghi trước đó để có lúc người vừa lộ ở mép xe.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng — Xe buýt sát tường, tán cây che góc mui trái. Người đang qua gần đầu xe.
- Nhận xét nhãn — Mask xe loại phần lá che. Box người bao trọn thân và chân.
- Cần cải thiện kịch bản — Dịch điểm băng qua về sau tán cây để thu thêm mức che khuất một phần.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng — Đường rộng, nhiều cột đèn và người bước cạnh vạch vàng. Không thấy xe con rõ.
- Nhận xét nhãn — Box người hẹp và bám dáng đi. Mask buýt theo thân xe.
- Cần cải thiện kịch bản — Thêm một xe con ở làn đối diện để có bối cảnh giao thông hiện rõ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng — Thân cây che đầu bên trái ảnh của xe buýt. Xe đỏ ở xa bên phải và người ở cạnh bánh xe.
- Nhận xét nhãn — Mask xe buýt cắt theo thân cây. Xe đỏ có box riêng và còn nhận diện được.
- Cần cải thiện kịch bản — Lấy thêm frame sớm hơn khi người trùng vị trí thân cây để so với lúc người lộ rõ.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng — Xe buýt choán gần hết chiều ngang, góc phải có chậu cây và xe đỏ khuất phía sau.
- Nhận xét nhãn — Box người rõ. Mảnh xe con 77×5 px dưới buýt quá mỏng để nhận diện độc lập.
- Cần cải thiện kịch bản — Cho xe con dịch về phải để thấy rõ một phần đầu xe và giữ cặp ảnh trước/sau.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng — Đường cong nhẹ, mặt đường tối và xe buýt chắn ngang. Người nằm phía phải của khung.
- Nhận xét nhãn — Box và mask người dễ đọc dù màu quần áo gần màu đường. Hai lớp tách được.
- Cần cải thiện kịch bản — Đổi hướng băng qua và thu trước khi người đi tới giữa làn.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng — Xe tối bị cắt ở mép trái, buýt ngang đường và có phản sáng đỏ gần chân người.
- Nhận xét nhãn — Giữ xe ở biên trái vì còn thấy phần thân. Mảnh xe dưới buýt cao 18 px nên đánh dấu để cân nhắc lọc.
- Cần cải thiện kịch bản — Dịch xe bị che một phần theo làn để phần nóc hoặc đầu xe xuất hiện rõ hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng — Cảnh trong hầm, đèn trần phản chiếu mạnh. Người gần cột trái và mặt đường có vệt sáng.
- Nhận xét nhãn — Mask người và buýt khớp vị trí. Mảnh xe con 38×9 px rất khó xác nhận bằng RGB.
- Cần cải thiện kịch bản — Thu cặp đầu hầm và ngoài trời để so tác động của tương phản sáng tối trong cùng kịch bản.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng — Nhà trắng sát lề phải, người đang ở gần đầu buýt và bước về phía lề.
- Nhận xét nhãn — Mask đỏ không lấn sang thân xe dù hai box giao nhau.
- Cần cải thiện kịch bản — Ghi thêm frame lúc chân người vừa bước xuống lề và trước khi sang hết.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng — Đường cong và dải cỏ bên phải. Người đang đi trước bánh sau trên ảnh.
- Nhận xét nhãn — Box người sát thân và chân. Không thấy xe con đủ rõ trong overlay.
- Cần cải thiện kịch bản — Cho xe quan sát tiến qua đoạn cong để đa dạng góc nhìn xe buýt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng — Mặt đường sáng loang ở nửa trái. Người nhỏ hơn nhiều so với xe buýt giữa đường.
- Nhận xét nhãn — Hai mask bám vùng vật thể. Vệt sáng trên mặt đường nằm ngoài nhãn.
- Cần cải thiện kịch bản — Tăng mưa trong một bản chạy và giữ lượng nước đọng cố định để kiểm tra dấu hiệu mưa đang rơi.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng — Xe buýt lệch trái, dãy nhà cao bên phải, người gần vạch vàng và bánh xe.
- Nhận xét nhãn — Mask người giữ được dáng bước phía trước bánh. Không thấy thêm người đủ rõ.
- Cần cải thiện kịch bản — Đặt thêm một người ở vỉa hè bên phải, ghi từ lúc họ còn khuất tới lúc ló ra.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng — Đèn tạo đốm trắng lớn trên tường. Xe con chỉ ló ở bên trái hoặc dưới buýt.
- Nhận xét nhãn — Mảnh xe dưới gầm 80×6 px khó dùng. Mảnh bên trái 23×29 px nên rà trước khi giữ.
- Cần cải thiện kịch bản — Đổi hướng đèn chiếu và dịch xe con để có thêm frame thấy phần thân.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng — Xe đỏ xuất hiện sát mép phải, người đi bộ gần nửa trái và xe buýt chắn ngang.
- Nhận xét nhãn — Xe đỏ có mask riêng. Box người bám phần hiện rõ.
- Cần cải thiện kịch bản — Cho xe đỏ đi từ ngoài khung vào rồi lướt sau buýt để có các mức nhìn thấy khác nhau.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng — Tường sáng bên phải và người ở sát đầu buýt. Không thấy rõ mưa rơi.
- Nhận xét nhãn — Mask người bao thân và chân dù box giao box xe. Giữ người này làm mẫu lộ gần đầu xe.
- Cần cải thiện kịch bản — Bắt đầu ghi sớm hơn và thêm frame lúc người mới xuất hiện ở đầu buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng — Một người cạnh đầu buýt, một người áo xanh đứng gần hàng rào bên phải.
- Nhận xét nhãn — Hai người có mask và box riêng. Nên giữ để đại diện hai vị trí và kích thước.
- Cần cải thiện kịch bản — Cho người ở vỉa hè di chuyển để có lúc hai người giao nhau trong ảnh.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng — Xe buýt lớn trước tường gạch, người đi bộ bước qua vạch vàng về phía trái.
- Nhận xét nhãn — Box người ôm thân và hai chân. Mask xe giữ biên thân xe phía sau.
- Cần cải thiện kịch bản — Đa dạng áo và hướng đi, thêm một lượt người mặc đồ tối trên nền tường tối.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng — Xe buýt rất lớn trong ảnh, người gần mũi tên trên làn, ánh đèn hắt lên đường.
- Nhận xét nhãn — Người vẫn tách rõ khỏi xe và vệt sáng. Box buýt phù hợp phần hiện thấy.
- Cần cải thiện kịch bản — Thử tăng khoảng cách quan sát để cùng tình huống có người nhỏ hơn.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng — Xe buýt ngang nút giao, đèn tín hiệu đỏ và người giữa đường nhìn nghiêng.
- Nhận xét nhãn — Box người chỉ rộng 27 px nhưng cao 126 px và còn rõ. Nên giữ.
- Cần cải thiện kịch bản — Thêm xe chờ ở đường cắt ngang để có tình huống giao lộ đông hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng — Dưới kết cấu cầu, người bước gần nửa phải xe và đèn trần làm nền sáng.
- Nhận xét nhãn — Mask và box người giữ phần hiện rõ. Không cần lấy phần gầm hoặc bóng quanh chân.
- Cần cải thiện kịch bản — Lấy cặp frame khi người đi từ vùng sáng xuống bóng cầu để so tương phản.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng — Xe con bên trái bật đèn và bị buýt che một phần. Người đang ở cạnh vạch vàng.
- Nhận xét nhãn — Xe trái còn 58% visibility nên giữ làm ca che khuất. Mảnh xe 6×2 px gần như không dùng được.
- Cần cải thiện kịch bản — Ghi chuỗi xe con tiến từ lúc ló đầu tới khi phần thân hiện thêm.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng — Cột hầm che đầu bên trái ảnh của buýt, đèn tường sáng bên phải.
- Nhận xét nhãn — Mask buýt dừng ở cột, visibility 86,2%. Người phía trước vẫn rõ và có box riêng.
- Cần cải thiện kịch bản — Dịch camera ngang một chút để thu các tỷ lệ xe buýt bị cột che khác nhau.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng — Cảnh dưới cầu có cửa xanh bên phải. Người bước ở giữa làn, phần đường phía trước trống.
- Nhận xét nhãn — Box người sát và mask tách tốt khỏi thân buýt. Không thấy xe con đủ rõ.
- Cần cải thiện kịch bản — Thêm xe chờ ở lối bên phải để tăng số đối tượng trong cùng khung.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng — Cột tối chia xe buýt làm hai vùng, người đi bộ đứng trước bề mặt cột tối.
- Nhận xét nhãn — Một box bao cả hai mảng buýt nhưng mask loại phần cột, visibility 66%. Người visibility 100% dù khó thấy do tối.
- Cần cải thiện kịch bản — Giữ ca này, thêm biến thể sáng hơn với cùng bố cục để tách ảnh hưởng của ánh sáng và che khuất.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng — Mặt đường tối tại vạch qua đường. Người ở phía phải và có xe con ló sau buýt.
- Nhận xét nhãn — Giữ xe con còn khoảng 46% visibility nếu đối chiếu RGB thấy được đầu xe. Mảnh 3×3 px nên lọc khỏi tập huấn luyện.
- Cần cải thiện kịch bản — Cho người bắt đầu sát lề và ghi lúc vừa đặt chân lên vạch.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng — Đèn cầu vàng, vạch đôi cong, người đi trước thân xe buýt.
- Nhận xét nhãn — Người và buýt rõ. Xe xa có visibility 100% nhưng chỉ 9×4 px, quá nhỏ để nhận diện.
- Cần cải thiện kịch bản — Cho xe xa tiến gần hơn để đo khi nào kích thước đủ để dùng.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng — Khung rất tối, tường gần che phần trái của buýt. Người ở sát rìa bóng tối.
- Nhận xét nhãn — Mask buýt loại phần tường, visibility 79,7%. Người vẫn có box dù khó nhìn bằng RGB.
- Cần cải thiện kịch bản — Thêm một lần chạy có đèn rọi nhẹ vào người, giữ nguyên vị trí và tường che.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng — Người chính ở gần đầu buýt và có người thứ hai trên vỉa hè bên phải.
- Nhận xét nhãn — Hai người có box riêng. Người xa vẫn đạt 40×92 px và nhận ra được.
- Cần cải thiện kịch bản — Thử cho người thứ hai bước ra cùng lúc hoặc đến từ hướng ngược lại.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng — Xe buýt chắn ngang gần một cột đèn, người bước gần bánh sau và nền phản sáng.
- Nhận xét nhãn — Box người bám phần hiện rõ, mask không ăn vào bánh xe.
- Cần cải thiện kịch bản — Đổi góc đặt xe buýt so với làn để có thêm góc nhìn xiên thay vì hầu như chỉ chính ngang.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng — Đèn trắng chiếu lên tường. Người ở gần bánh trước, dưới gầm có mảnh xe con.
- Nhận xét nhãn — Người có box rõ. Xe con 81×11 px chỉ còn 9,4% visibility nên cân nhắc lọc.
- Cần cải thiện kịch bản — Dịch xe con ra ngoài mép buýt và ghi cặp ảnh trước/sau khi đầu xe xuất hiện.

## Tổng kết cả lô

1. **Mưa khó đọc từ RGB.** Mặt đường có phản chiếu và nhiều cảnh có ánh đèn nhân tạo, nhưng nhiều ảnh thiếu dấu hiệu trực tiếp của mưa rơi. Các cảnh hầm và dưới cầu đặc biệt khó dùng để suy ra góc mặt trời. Giá trị cấu hình −8°, lượng mưa và khoảng cách không được xác minh chỉ từ ảnh.
2. **Cảnh đúng đối tượng chính nhưng lặp bố cục.** Cả 30 ảnh có box xe buýt và người chính. Người chính gần như luôn nhìn thấy trọn vẹn (visibility 99,9–100%), trong khi chỉ 2 frame có thêm người có box. Xe buýt phần lớn chắn gần ngang và chiếm nhiều diện tích ảnh. Nền thay đổi giữa đường cong, giao lộ và hầm nhưng vị trí tương đối người–xe còn ít biến thể.
3. **Xe con hiếm và nhiều nhãn chỉ là mảnh rất nhỏ.** Có 14 box xe con, trong đó 8 box có ít nhất một cạnh dưới 20 px. Các mảnh dưới gầm xe khó nhận diện bằng mắt. Ngược lại, mask ở frame 24 vẫn hữu ích vì giữ hai phần xe buýt nhìn thấy và chừa cột ở giữa. Dữ liệu cũng cho thấy visibility cao vẫn có thể đi cùng box rất nhỏ, như xe xa 9×4 px ở frame 26.

**Lần chạy sau:** Thu từng chuỗi từ lúc người còn khuất đến khi vừa ló, lộ nửa thân và lộ hoàn toàn. Bổ sung người thứ hai từ phía đối diện và xe con ở ba mức che khuất. Chạy cặp đối chứng khô/đang mưa/đã tạnh ở cùng góc −8° và cặp −8°/−25° ở cùng mức mưa. Giữ seed và camera trong từng cặp. Lưu cấu hình cùng frame ID, rồi QC theo kích thước box, visibility và khả năng nhận diện từ RGB trước khi đưa vào tập huấn luyện.
