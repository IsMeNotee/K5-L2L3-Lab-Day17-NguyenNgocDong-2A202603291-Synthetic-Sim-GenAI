# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt nằm gần vuông góc với hướng xe, chắn cả hai làn. Người mặc đồ nâu đi trước hông xe, rõ từ đầu đến chân. Trời tối, có vệt phản chiếu trên mặt đường; không thấy hạt mưa rõ hoặc xe con trong khung.
- Nhận xét nhãn: Mask xe bám thân, bánh và gương phải; box rộng vì tính cả gương. Mask và box người #3 bám dáng đi (visibility 1,00), nên giữ làm mẫu ít che khuất.
- Cần cải thiện kịch bản: Giữ tư thế xe hiện tại làm đối chứng. Thêm một biến thể đặt xe con ở làn đối diện, cách camera 20 m, lệch ngang đủ để hiện ngoài đuôi xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Người đang bước trước đầu xe buýt, gần bánh trước. Ánh đèn phản trên đường ướt. Phần đuôi xe nằm trên lề và cây ở bên trái chồng lên cửa kính, làm vị trí xe thiếu tự nhiên.
- Nhận xét nhãn: Mask xe chừa vùng cành lá rõ nhất ở cửa sổ, nhưng phần thân cây qua kính khó tách. Box vẫn bao đúng phần xe còn thấy (0,938); box người sát vai, chân và tay dù đứng trên nền bánh sẫm.
- Cần cải thiện kịch bản: Dời điểm đặt xe buýt 2 m sang phải để bánh sau nằm dưới lòng đường, rồi lấy thêm ảnh từ góc giữ cây ở sát mép khung thay vì giao với xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ở giao lộ có đèn tín hiệu đỏ, người đi gần vạch vàng giữa đường trong khi xe buýt chắn ngang. Có ánh sáng loang trên nhựa, nhưng chưa thấy mưa thành vệt và giao lộ vắng.
- Nhận xét nhãn: Box xe chứa gương ngoài và hai bánh; mask giữ các khe trống dưới gầm. Person #3 khá rõ (0,999); box bao chân ở bên dưới thân xe và hai nhãn tách nhau dù box chồng.
- Cần cải thiện kịch bản: Đặt thêm một ô tô dừng chờ đèn đỏ ở nhánh phải, cách camera khoảng 18–22 m, và lấy một frame khi người bắt đầu bước qua vạch vàng.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây và lề chiếm phần trái; người đang bước sát bó vỉa trước phía đuôi xe buýt. Có một ô tô đỏ ở nhánh đường phải dưới đèn tường. Ánh đèn loang trên nhựa nhưng vệt mưa không rõ.
- Nhận xét nhãn: Mask bus #1 bỏ vùng cây che (0,926); box và mask car #16 khớp với ô tô đỏ phía phải. Người #3 đủ dáng, không nên đánh dấu là khuất chỉ vì màu áo gần thân xe.
- Cần cải thiện kịch bản: Lấy ba mốc người từ lề trái tới giữa làn, cách nhau 0,5 giây; giữ ô tô đỏ ở nhánh phải làm nền giao thông.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần, chiếm gần toàn chiều ngang. Người đứng gần vạch vàng giữa khung, đầu xe sát bậc vỉa và chậu hoa. Trời tối, khoảng đường trống phía trước khá sáng.
- Nhận xét nhãn: Box xe phủ bánh và gương; người #3 tách rõ khỏi hông. Car #4 chỉ lộ dải 77×5 px (0,0126), không đủ hình dạng cho bài toán box thông thường. Nên đánh dấu mẫu khó hoặc lọc box này.
- Cần cải thiện kịch bản: Thêm vị trí camera lùi 3–4 m và dời ô tô sau xe buýt lệch về đầu xe khoảng 1,5 m để có khung chỉ lộ một phần thân nhưng còn nhận ra được.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ở đoạn cua cạnh nhà mái đỏ, xe buýt bắc ngang các vạch làn. Người bước ở nửa phải khung ngay trước nửa trước xe. Ít tín hiệu mưa ngoài các vệt phản chiếu và không thấy ô tô con.
- Nhận xét nhãn: Box bus tính cả gương vươn khỏi thân, còn mask phân biệt phần trống dưới gầm. Người #3 visibility 1,00, đủ silhouette. Không thấy ứng viên ô tô rõ ở đoạn cua.
- Cần cải thiện kịch bản: Lấy thêm ảnh khi camera nằm trước cua khoảng 5 m và cho một ô tô bật đèn chiếu gần xuất hiện ở lối vào cua phía trái.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe con sẫm đen lộ ở mép trái, xe buýt chặn làn giữa và người đi ngang ngay cạnh vệt phản sáng đỏ dưới gầm. Có nền giao thông rõ hơn ảnh chỉ có xe buýt và người.
- Nhận xét nhãn: Car #12 bị cắt ở cạnh trái nhưng mask bám phần thân thấy được (0,935), nên giữ. Car #7 dưới gầm chỉ còn dải cao 18 px, visibility 0,183; nên tách sang tập ca khó. Người và xe buýt có mask riêng đúng biên.
- Cần cải thiện kịch bản: Tạo cặp frame camera lệch trái và lệch phải 0,75 m để thay đổi độ lộ của ô tô dưới gầm mà vẫn giữ được người băng ngang.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ảnh ở trong hầm với nhiều ánh đèn trắng và mặt đường bóng. Xe buýt chắn ngang, người đi phía trái gần trụ. Không thể quan sát mưa rơi dưới mái hầm.
- Nhận xét nhãn: Box người tách chân và thân khỏi nền tối, mask bus chừa khe dưới gầm. Car #2 chỉ thấy một dải 38×9 px (0,031), nên giữ dưới dạng audit ca khó, không coi là box ô tô nhận dạng rõ.
- Cần cải thiện kịch bản: Chụp thêm ở cửa hầm, nơi nhìn thấy mưa bên ngoài, và lùi xe buýt 3 m khỏi trụ để có khoảng trống cho ô tô sau xe lộ một phần.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Người đã tới gần vạch trắng bên phải và gần đầu xe buýt. Mặt tiền trắng hắt sáng mạnh vào xe và vỉa hè; đoạn đường trống với vài đốm phản sáng, chưa có dấu hiệu mưa rõ.
- Nhận xét nhãn: Box bus tính cả gương gần tường, mask không tô mặt tiền. Box và mask người bám thân và hai chân, visibility 1,00. Không thấy xe con nào đủ rõ trong khung.
- Cần cải thiện kịch bản: Lấy ảnh người bước vào đoạn bóng đổ trước mặt tiền, giảm cường độ chiếu của đèn bên phải 30% trong một lần chạy để kiểm tra độ tương phản.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong, bên phải có dải cỏ. Người ở nửa trái khung trước bánh sau, thân áo lẫn vào nền tối dù cả dáng còn thấy được. Mặt đường có mảng tối loang; không rõ mưa đang rơi.
- Nhận xét nhãn: Mask người tách áo tối khỏi bánh và box vẫn ôm cả hai chân (1,00). Bus #1 có visibility 0,980, mask đi theo bánh xe và không tràn xuống vỉa cỏ.
- Cần cải thiện kịch bản: Thêm biến thể xe buýt xoay 15° theo hướng cua và tăng mưa từ 42 lên 60 để dễ đối chiếu mức độ ẩm và khả năng nhìn người.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Người đi gần vạch trắng từ nửa phải về giữa đường. Đèn bên trái tạo vệt sáng trên mặt nhựa; tường gạch và cây bên phải cho thêm ngữ cảnh nhưng không có xe con thấy được.
- Nhận xét nhãn: Người #3 có box hẹp 38×115 px và đủ đầu, chân, phù hợp dáng nhìn ngang. Mask xe buýt chừa khe dưới gầm và không dính vào cây cạnh gương.
- Cần cải thiện kịch bản: Cho người mặc áo mưa màu tối ở một lượt và áo phản quang ở lượt khác, giữ nguyên vị trí đèn để so độ tương phản.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Người ở bên trái vạch đôi, ngay cạnh bánh sau. Xe buýt gần camera, phía phải là dãy cửa cuốn. Ánh sáng mặt đường đều và nền ít giao thông.
- Nhận xét nhãn: Box người cao 146 px, mask bám chân trước và không tô nhầm bánh sau dù hai hình chạm sát. Mask xe buýt nhìn rõ thân và kính, box bao cả gương, visibility 0,978.
- Cần cải thiện kịch bản: Bổ sung ảnh cùng vị trí với camera cách xe buýt 15–18 m và lấy thêm nhịp trước khi người bước ra khỏi phần đuôi xe.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Điểm sáng gắt trên tường đá bên phải và quầng đèn làm nền sáng trong khi người giữa đường vẫn tối. Hai ô tô chỉ lộ ít ở mé trái hoặc qua khe dưới xe buýt.
- Nhận xét nhãn: Car #2 chỉ 80×6 px (0,028), nên lọc khỏi tập cơ bản. Car #17 còn 23×29 px (0,265), có thể giữ riêng làm ca che khuất sâu. Mask người và xe buýt tách rõ trước vùng đèn.
- Cần cải thiện kịch bản: Lùi đầu xe buýt cách tường ít nhất 1,5 m và thay đổi độ lệch ngang car #17 khoảng 1 m để thu mẫu ô tô lộ nhiều hơn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người ở nửa trái, giữa hai vạch làn. Ô tô đỏ từ nhánh phải nằm sát mép và bị cắt đuôi, đèn tạo vệt trên làn giao nhau. Trời tối nhưng mưa khó nhìn.
- Nhận xét nhãn: Mask car #14 bám phần thân tới cột pixel cuối, box chạm mép phải (visibility 0,968), nên giữ và ghi nhận bị cắt khung. Person #3 và bus #1 giữ biên riêng.
- Cần cải thiện kịch bản: Thêm ảnh sớm hơn khoảng 0,5 giây và một ảnh sau 0,5 giây để ô tô đỏ đi từ mép khung vào trọn khung, đồng thời tránh giao cắt với người.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt nằm ngang giữa lề cao bên trái và tường bên phải. Người đã gần đầu xe và bánh trước. Đèn làm mặt đường loáng, nhưng giao thông nhìn thấy vẫn chỉ có hai vật thể chính.
- Nhận xét nhãn: Mask bus giữ đúng mép kính và bánh; người #3 có visibility 0,999 dù hai box chồng mạnh quanh đầu xe. Không thấy ô tô thành hình riêng.
- Cần cải thiện kịch bản: Cho người xuất phát từ phía đối diện và ghi ba mức che khuất từ sau đầu xe, nửa thân lộ đến toàn thân lộ.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ngoài người băng đường trước bánh xe buýt còn có người áo xanh đứng cạnh ghế bên phải. Tình huống có nhiều người hơn phần lớn lô, nhưng cả hai đều đang nằm ngoài vùng bị xe che.
- Nhận xét nhãn: Có hai box person riêng (#3 và #7, visibility xấp xỉ 1,00), mask không lẫn ghế hoặc thùng rác. Người ngoài lề vẫn là mẫu dương tính tốt cho lớp person.
- Cần cải thiện kịch bản: Đưa một người phụ sang phía sau đầu xe buýt và lấy thêm frame khi họ vừa ló vai, giữ người băng đường chính ở vị trí hiện tại.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đang ở sát vạch vàng về phía bánh sau; tường gạch thấp chạy dọc bên phải. Thân xe buýt hơi xiên so với mặt ảnh. Nhựa đường có mảng phản sáng gần góc trái nhưng không thấy mưa rõ.
- Nhận xét nhãn: Box người rộng 53 px, đủ dáng đi chân tách; mask không dính vào bánh. Xe buýt được khoanh hết phần thấy được (0,984), chừa khoảng trống dưới gầm.
- Cần cải thiện kịch bản: Đổi kiểu người đi bộ và cho họ đi nhanh hơn, khoảng 1,6 m/s, rồi lấy ba thời điểm quanh vạch đôi để đa dạng tư thế.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Người rõ và khá lớn ở nửa phải, cạnh mũi tên rẽ; bên phải có hàng rào sáng và cây xanh. Xe buýt chiếm phần lớn chiều ngang và mặt nhựa phản đèn mạnh.
- Nhận xét nhãn: Box người cao 163 px, đủ đầu, tay và chân, nên giữ làm mẫu gần. Mask bus bám hai bánh và gương phải, không chạm hàng rào. Không thấy car riêng.
- Cần cải thiện kịch bản: Chạy thêm với xe buýt đặt xa 16 m và người ở sát hàng rào khi bắt đầu sang đường; giữ frame này làm mức khoảng cách gần.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ở giao lộ rộng có nhiều đèn đỏ. Người nhìn ngang, hình thể hẹp và đứng gần giữa khung trước xe buýt. Tiền cảnh có mảng phản chiếu đỏ nhưng các làn trống.
- Nhận xét nhãn: Box người chỉ rộng 27 px, vẫn đủ biên và visibility 1,00 nên giữ. Mask bus dừng ở gương phải, không gom đèn tín hiệu vào nhãn.
- Cần cải thiện kịch bản: Thêm một ô tô chờ đèn đỏ ở bên trái và lấy hai hướng băng khác nhau để tránh lặp mãi dáng nghiêng tương tự.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Các dầm cầu phía trên và trụ lớn bên phải làm bối cảnh khác hẳn đường mở. Người đi ngay trước đầu xe buýt, đường phản sáng dưới cầu; mưa trực tiếp khó đánh giá vì có kết cấu che phía trên.
- Nhận xét nhãn: Mask xe buýt tách trụ khỏi thân dù box hai chiều vươn tới gần trụ. Person #3 còn toàn thân (1,00). Không thấy đối tượng rõ ở đoạn đường bên trái.
- Cần cải thiện kịch bản: Lấy cặp ảnh trước và sau khi camera đi qua mép cầu 5 m để thấy thay đổi giữa khu vực có mái che và đoạn mưa rơi trực tiếp.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ô tô sẫm bật đèn lộ một phần ở phía trái đuôi xe buýt, người đi trước bánh sau. Đèn ô tô tạo phản chiếu trắng dài trên nhựa tại giao lộ.
- Nhận xét nhãn: Car #4 có 129×77 px và visibility 0,58, còn nhận ra mặt trước nên giữ làm mẫu bị che. Car #2 6×2 px (0,001) không có hình dạng, nên loại khỏi tập huấn luyện box. Mask xe buýt và người vẫn tách được.
- Cần cải thiện kịch bản: Tạo thêm biến thể lệch car #4 về trái 0,5 m và 1,5 m, thu cả mức che vừa và mức nhìn rõ để tránh thiếu mẫu chuyển tiếp.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trụ hầm bên trái che phần đuôi xe buýt. Người còn thấy rõ cạnh bánh trước dưới đèn tường. Đoạn này có trần và không thấy mưa rơi dù mặt đường có phản sáng.
- Nhận xét nhãn: Visibility bus #1 giảm còn 0,862; mask dừng sát trụ, còn box chứa ít nền ở góc do hình dạng xe. Person #3 vẫn là 1,00, nên giữ như ca xe buýt bị che chứ không xếp người bị che.
- Cần cải thiện kịch bản: Lấy thêm ảnh từ góc camera dịch trái 0,5 m và phải 0,5 m so với hiện tại để thay đổi phần đuôi lộ ra.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn ngang dưới dầm, bánh trước sát lề phải và người đi ở phần sáng gần giữa làn. Ảnh khá sáng vì đèn dưới dầm, chưa thể hiện rõ mưa đêm ngoài trời.
- Nhận xét nhãn: Box người cao 153 px, mask rõ hai chân trên mặt đường. Box xe chứa phần gương cạnh cửa cuốn, mask ngừng ở biên thân xe; không thấy ô tô rõ ngoài hai vật chính.
- Cần cải thiện kịch bản: Thêm một lượt ở đoạn đường hở bên ngoài dầm, cho bánh trước xe buýt cách bó vỉa khoảng 0,75 m và chọn mốc ánh sáng thấp hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trụ lớn giữa hầm chia xe buýt thành hai dải nhìn thấy. Người đứng trước mặt trụ, gần như lẫn vào bóng dù vẫn thấy dáng ở ảnh gốc. Đây là ca thiếu sáng và xe buýt bị che rõ.
- Nhận xét nhãn: Bus #1 có visibility 0,66. Box bao cả khoảng trống do trụ gây ra, đúng với hình chữ nhật phủ hai mảnh; mask chừa trụ. Người #3 có visibility 1,00, khó thấy do tương phản thấp.
- Cần cải thiện kịch bản: Bổ sung ảnh người đi qua mép trụ ở 0,5 giây trước và sau mốc này để có cả người thật sự bị che và người chỉ bị thiếu sáng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Vạch qua đường rõ ở tiền cảnh, người đi cạnh đầu xe buýt trong vùng khá tối. Ô tô đỏ lộ ở phía phải đầu xe và có vệt sáng do đèn xa.
- Nhận xét nhãn: Car #6 còn 57×36 px (0,457) và thấy được một phần thân, nên giữ làm mẫu bị che. Car #2 chỉ 3×3 px (0,002), nên lọc khỏi tập cơ bản. Mask người vẫn bám dáng trong vùng tối.
- Cần cải thiện kịch bản: Lấy thêm frame lúc người đang ở giữa các vạch sang đường và dời car #6 ra thêm khoảng 0,75 m khỏi đầu xe buýt để so độ lộ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dãy trụ và đèn dưới cầu kéo dài về trái. Người đi gần giữa đường trước xe buýt; sàn phản sáng rõ, nhưng ô tô ở cuối đường chỉ còn một đốm.
- Nhận xét nhãn: Car #4 có visibility 1,00 theo nhãn nhưng box chỉ 9×4 px, quá nhỏ để dùng như một ô tô nhận ra được. Box và mask hai vật chính có biên rõ.
- Cần cải thiện kịch bản: Cho ô tô xa tiến thêm về camera cho đến khi cạnh ngắn của box ít nhất 20 px, giữ nguyên một ảnh xa làm mẫu kiểm tra giới hạn kích thước.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tường sát camera che sâu phần đuôi xe buýt. Người ở rìa tường, rất tối trước bánh sau; chỉ có vài đốm phản đèn trên nhựa. S-01 thể hiện được tình huống nhìn khó, còn mưa không đọc được rõ.
- Nhận xét nhãn: Mask xe buýt chừa mảng tường lớn (0,797). Mask người rộng khoảng 29 px ở vùng tối, nhãn báo visibility 1,00 dù tương phản rất thấp. Giữ ảnh, nhưng ghi rõ hai khái niệm này khác nhau.
- Cần cải thiện kịch bản: Giữ một frame ánh sáng gốc rồi thêm một biến thể bật đèn chiếu gần để tách biên người; lấy thêm khi người bắt đầu ló khỏi mép tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Người chính cạnh đầu xe buýt, người thứ hai ở vỉa phải trước dãy cửa. Có phản sáng giữa làn nhưng không có xe con thấy rõ. Có thêm người nền, cả hai vẫn ít bị che.
- Nhận xét nhãn: Mask hai người tách đúng, người phụ #29 vẫn có box 40×92 px và visibility 0,999 dù sát biên. Mask xe buýt không tô dính người chính ở vùng đầu xe.
- Cần cải thiện kịch bản: Cho người phụ đi từ vỉa phải về phía sau đầu xe buýt và lấy ảnh lúc lộ một phần cơ thể; thay một lượt bằng áo mưa tối màu.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Người trước bánh sau, gần đường chia làn. Xe buýt chắn ngang tại giao lộ, cạnh cột đèn sáng ở bên phải; mặt đường có vệt sáng rời, chưa thấy hạt mưa rõ.
- Nhận xét nhãn: Box xe buýt vươn tới gương ở sát cột nhưng mask không ăn vào cột. Người #3 còn đủ chân và tay (1,00), không thấy vật khác cần box rõ ràng.
- Cần cải thiện kịch bản: Tạo một phiên bản camera cao 1,4 m và một phiên bản 1,8 m tại giao lộ này, giữ xe và người để so ảnh hưởng góc nhìn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đầu xe buýt ở sát tường đá và đèn hắt thành vùng trắng lớn. Người đang đi phía trước bánh trước; dưới đuôi xe chỉ có một dải nhỏ của xe con.
- Nhận xét nhãn: Car #2 lộ 81×11 px (0,094), nên lọc khỏi tập cơ bản hoặc giữ riêng dưới dạng mẫu che sâu. Box người bám dáng bước và mask bus không tô vùng tường sáng.
- Cần cải thiện kịch bản: Đặt đầu xe buýt cách tường khoảng 1,5 m và lấy thêm khung với car #2 lệch trái tầm 1 m để có mẫu nhận ra thân ô tô thật sự.

## Tổng kết cả lô

### Ba vấn đề lặp lại nhiều nhất

1. **Mưa khó nhận ra.** Trời tối và các vệt phản chiếu trên mặt đường gợi điều kiện ẩm, nhưng nhiều ảnh không có vệt mưa rõ. Các ảnh trong hầm hoặc dưới cầu như 08, 20, 22, 24 và 26 chủ yếu cho thấy mặt đường bóng hoặc ánh đèn. Không thể xác nhận cường độ mưa 42 chỉ từ ảnh.
2. **Ca người bị che gần như chưa xuất hiện trong nhãn nhìn thấy.** Có 32 box người trên 30 ảnh, đều có visibility từ 0,999 đến 1,00. Chỉ ảnh 16 và 28 có thêm người nhìn thấy. Ảnh 24 và 27 khó nhìn vì bóng tối, nhưng đây là vấn đề tương phản. Xe buýt bị trụ che mạnh hơn, chẳng hạn visibility 0,66 ở ảnh 24.
3. **Lớp ô tô ít và nhiều mẫu quá nhỏ.** Có 14 box ô tô trên 10/30 ảnh. Trong đó, 9 box có visibility dưới 0,5 và 8 box có cạnh ngắn dưới 20 px. Quanh gầm xe thường chỉ còn dải vài pixel. Bộ ảnh lặp lại xe buýt cùng kiểu và một người chính mặc đồ nâu dù nền có đổi giữa phố, giao lộ và hầm. Số phương tiện nhìn thấy trong ảnh không cho biết có bao nhiêu phương tiện được tạo trên cả bản đồ.

### Tình huống còn thiếu

- Người đi bộ hoặc trẻ em ở ba giai đoạn sau xe buýt, từ lộ đầu hoặc vai đến nửa người và toàn thân. Thêm người mặc áo mưa có màu khác nhau, người đi ở cả hai hướng và vài người đi cùng lúc.
- Mưa lớn nhìn thấy trên đường mở, đèn pha ngược chiều, sương dày và các mức độ sáng khác nhau. Cần có ô tô đi qua rìa xe buýt, ô tô chờ đèn và trường hợp bị cắt mép ảnh nhưng còn đủ hình dạng.

### Đề xuất lần chạy sau

- Dùng S-01 hiện có làm đối chứng. Bổ sung các lượt mưa 42, 60 và 80 với góc mặt trời −8° và −14°, lấy cả đường mở lẫn cửa hầm. Tách cường độ mưa khỏi độ ướt của mặt đường trong thiết kế so sánh.
- Thay đổi khoảng cách xe buýt theo các mốc 8, 12 và 16 m, đổi góc đỗ và phía người xuất hiện. Ghi ba mốc lộ người trên mỗi lượt với mục tiêu visibility khoảng 0,25, 0,50 và trên 0,90. Dùng số đo sau khi render để kiểm tra mẫu đạt mức nào.
- Tạo và chọn khung theo số ô tô thực sự thấy trong camera, thay đổi seed, điểm quay, kiểu xe và người. Kiểm tra box so với mask và giữ riêng mẫu ô tô quá nhỏ hoặc quá khuất. Dùng cả ảnh sáng rõ lẫn ảnh thiếu tương phản khi đánh giá chất lượng nhãn.
