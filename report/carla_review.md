# Đánh giá lô ảnh CARLA S-01

Báo cáo đối chiếu 30 cặp ảnh gốc và ảnh vẽ nhãn với [kịch bản S-01](../SCENARIO.md). Mỗi ảnh có một xe buýt trắng–xanh chắn ngang và một người đi bộ chính đã hiện trong lòng đường. Cảnh thường có nền đường bóng và chiếu sáng ban đêm. Hạt mưa và mức che người bởi thân xe khó nhận ra ở hầu hết các khung đã xem.

Nguồn nhãn gồm [objects.json](../labels_carla/objects.json), mask instance, mask lớp và ảnh overlay. Đã đối chiếu box và số pixel nhìn thấy từ JSON với mask instance, đồng thời đối chiếu ID với mask lớp. Cả 76 vật có pixel nhìn thấy đều nhất quán giữa ba nguồn. Điều này xác nhận tính nhất quán của tệp nhãn. Mức dễ nhận diện vẫn được đánh giá trên ảnh gốc.

Thông số như seed, góc mặt trời, mức mưa và tổng số tác nhân trên bản đồ là giá trị yêu cầu trong đề. Từ 30 ảnh tĩnh chỉ có thể nhận xét dấu hiệu ánh sáng, thời tiết, vị trí tương đối và số vật xuất hiện trong khung.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![Nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- **Hiện trạng.** Trước tòa nhà đỏ bo góc, xe buýt chắn ngang vạch đôi và người đã bước ra giữa làn. Mặt đường phản sáng nhẹ. Vị trí xe phù hợp S-01, nhưng chưa thấy rõ mưa rơi hay ô tô phía trước.
- **Nhận xét nhãn.** Box người bám từ đầu đến chân, mask tách khỏi vệt sáng dưới sườn xe. Giữ cả hai nhãn.
- **Cần cải thiện kịch bản.** Đặt một xe con bật đèn pha ở làn đối diện, chừa khoảng trống để thấy xe đó và người đi bộ cùng lúc.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![Nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- **Hiện trạng.** Tán cây che góc trên phía đuôi xe. Người ở sát bánh trước bên phải, dưới đèn đường. Đúng bố cục xe chắn ngang của S-01, song người vẫn lộ gần như toàn thân.
- **Nhận xét nhãn.** Mask xe chừa tán lá, với visibility 0,938. Person #3 nhìn trọn và đủ lớn, nên giữ cả hai.
- **Cần cải thiện kịch bản.** Dịch điểm dừng khỏi tán cây và lấy chuỗi lúc người đi từ phía khuất đến mép đầu xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![Nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- **Hiện trạng.** Giao lộ mở rộng, xe ngang vạch vàng và người xuất hiện ở nửa thân phía đuôi. Có đèn đường, nhưng mặt đường sáng khá đều và giao lộ trống. Thành phần xe con của S-01 chưa hiện trong khung.
- **Nhận xét nhãn.** Mask người đi qua vùng sọc xanh trên xe mà vẫn tách riêng. Box xe phủ tới gương và không có box ô tô.
- **Cần cải thiện kịch bản.** Bố trí xe con chờ ở nhánh đối diện và lấy khung lúc người cắt qua làn tiếp cận.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![Nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- **Hiện trạng.** Thân cây che một phần đuôi xe ở mép trái. Người đi sát lề, còn ô tô đỏ hiện trên nhánh phải. Có thêm xe như S-01, nhưng điểm che nổi bật thuộc về cây.
- **Nhận xét nhãn.** Mask xe buýt dừng đúng tại thân cây, visibility 0,926. Car #16 có phần thấy được 129×39 px và nên giữ.
- **Cần cải thiện kịch bản.** Dịch điểm dừng về bên phải để thân xe tạo góc khuất cho người, đồng thời giữ ô tô đỏ ở nhánh rẽ.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![Nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- **Hiện trạng.** Xe buýt chiếm phần lớn chiều ngang, đầu gần bồn cây. Người đã bước ra trước phần giữa xe. Đạt bố cục chắn đường của S-01, còn xe con chỉ lộ dưới gầm.
- **Nhận xét nhãn.** Car #4 chỉ có 55 pixel nhìn thấy trong box 77×5 px, visibility 0,012. Giữ bus và person, đưa car vào tập ca che nặng.
- **Cần cải thiện kịch bản.** Dịch xe con lệch về phía đầu xe buýt để thân và đèn xe xuất hiện trong một chuỗi khung liên tiếp.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![Nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- **Hiện trạng.** Đường cong và nhà mái đỏ làm rõ bối cảnh khu dân cư. Người lộ rõ trước nửa phải thân xe, khớp tình huống băng ngang của S-01. Chưa thấy ô tô trước xe hoặc mưa rơi.
- **Nhận xét nhãn.** Box người bao trọn đầu và chân. Mask xe bám phần nóc và bánh nhìn thấy. Giữ hai nhãn.
- **Cần cải thiện kịch bản.** Bố trí ô tô giảm tốc ở phía xa khúc cua và thu khung khi đèn pha chiếu vào vùng người sắp bước qua.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![Nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- **Hiện trạng.** Ô tô tối màu bị cắt ở mép trái, người đi trước thân xe buýt cạnh tòa nhà gạch đỏ. Đây là ca S-01 có thêm xe trong tầm nhìn, dù phần đường ướt chủ yếu nhận ra qua phản xạ.
- **Nhận xét nhãn.** Car #12 có box chạm biên ảnh và vẫn nhận diện được. Car #7 lộ dưới gầm với box 82×18 px, visibility 0,183. Nên rà riêng #7 khi lọc box nhỏ.
- **Cần cải thiện kịch bản.** Dịch hướng camera về trái một chút để có khung thấy trọn #12, rồi giữ bố cục cũ làm ca cắt biên.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![Nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- **Hiện trạng.** Xe chắn ngang trong hầm và người đi trước khu vực bánh sau. Đèn trần phản trên mặt đường, song mái hầm khiến ảnh khó minh họa mưa trực tiếp của S-01.
- **Nhận xét nhãn.** Mask người và xe tách rõ. Car #2 chỉ lộ 38×9 px, visibility 0,031, khó nhận ra từ RGB. Đưa nhãn này vào tập ca che nặng.
- **Cần cải thiện kịch bản.** Lấy thêm khung ngay ngoài cửa hầm với cùng hướng người đi để đối chiếu hạt mưa và phản sáng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![Nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- **Hiện trạng.** Xe chắn gần tòa nhà trắng, người đi gần vạch làn bên phải. Đúng bố cục chính của S-01, nhưng phía đường trước xe trống và độ ướt chỉ hiện nhẹ.
- **Nhận xét nhãn.** Box người bao được cả chân cạnh vạch, mask xe chừa mặt đường. Giữ hai nhãn.
- **Cần cải thiện kịch bản.** Cho người đi từ phía vỉa hè tòa nhà trắng và chụp từ lúc thân xe che người đến khi hai chân đã lộ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![Nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- **Hiện trạng.** Khúc cua có dải cỏ bên phải được đèn rọi sáng. Xe chắn ngang và người hiện trước bánh sau. Ảnh hợp bố cục xe cản đường của S-01, còn mưa chưa rõ.
- **Nhận xét nhãn.** Mask người tách khỏi bánh xe tối ngay sau lưng. Box xe bao cả gương. Giữ hai nhãn.
- **Cần cải thiện kịch bản.** Xoay xe theo tiếp tuyến khúc cua vài góc khác nhau và điều chỉnh lối sang đường để người xuất hiện ở đầu xe trong một lượt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![Nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- **Hiện trạng.** Mặt đường trước tường gạch và cây lá vàng có mảng sáng loang. Người lộ trọn dáng trước thân xe. S-01 thể hiện được nền ướt và xe chắn đường, còn mức che người thấp.
- **Nhận xét nhãn.** Mask người và xe tách riêng. Mảng sáng trên đường vẫn là nền. Giữ hai nhãn.
- **Cần cải thiện kịch bản.** Thay trang phục người đi bộ bằng áo mưa tối màu và cho người xuất phát từ phía tường để kiểm tra khả năng thấy người trong tương phản thấp.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![Nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- **Hiện trạng.** Xe chiếm gần hết bề ngang trước dãy nhà cong, người đi ngang gần bánh ở nửa trái. Bố cục hợp S-01, nhưng cỡ xe rất lớn trong khung và thiếu xe con nhìn thấy.
- **Nhận xét nhãn.** Box người bao được dáng nghiêng và hai chân. Xe vẫn lọt trọn khung. Giữ cả hai lớp.
- **Cần cải thiện kịch bản.** Lấy thêm một lượt ở đầu xa của khoảng 10–12 m yêu cầu rồi so với khung gần để đo độ biến thiên kích thước box.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![Nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- **Hiện trạng.** Đèn tạo quầng lớn trên tường phải. Người đi qua vùng giữa làn, hai ô tô chỉ lộ một phần bên trái hoặc dưới xe buýt. S-01 có đủ ba lớp, nhưng mức che ô tô cao.
- **Nhận xét nhãn.** Car #17 có box 23×29 px, visibility 0,265, có thể giữ làm ca khó. Car #2 chỉ lộ dải 80×6 px, visibility 0,028, nên để riêng khi lọc vật quá nhỏ.
- **Cần cải thiện kịch bản.** Cho #17 lần lượt lộ đèn, góc đầu và nửa thân khi đi ra qua đuôi xe, đồng thời giảm quầng đèn trên tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![Nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- **Hiện trạng.** Ô tô đỏ bị cắt bên phải, người băng trước nửa trái thân xe buýt. Sự hiện diện của ô tô phù hợp S-01. Mặt đường có vệt rọi, còn mưa rơi khó thấy.
- **Nhận xét nhãn.** Box car #14 chạm biên phải và mask chỉ tô phần nằm trong ảnh. Box người không nhập vùng bánh xe. Giữ cả ba lớp.
- **Cần cải thiện kịch bản.** Lấy thêm khung camera hướng nhẹ sang phải để giữ trọn ô tô đỏ và so với lượt cắt biên.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![Nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- **Hiện trạng.** Người đi sát đầu xe buýt phía tường đá. Đây là điểm tốt để dựng ca góc khuất S-01, nhưng người đã lộ gần trọn dáng. Nền ướt phản sáng rõ phía trái.
- **Nhận xét nhãn.** Mask bao được chân trước nền bánh tối, visibility của người là 0,999. Giữ person và bus.
- **Cần cải thiện kịch bản.** Lùi vị trí xuất phát của người về phía khuất sau đầu xe và lấy vài khung trước khi người ra hết khỏi mép xe.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![Nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- **Hiện trạng.** Một người đi trước bánh xe dưới lòng đường, người áo xanh đứng gần ghế trên vỉa hè. Có thêm người như biến thể S-01, nhưng cả hai đều lộ gần trọn.
- **Nhận xét nhãn.** Hai mask person tách nhau. #3 có visibility 0,999 và #7 là 1,000. Giữ cả hai nhãn.
- **Cần cải thiện kịch bản.** Cho người thứ hai bắt đầu khuất sau xe và chậm hơn người chính một nhịp, để thu được hai mức che trong cùng cảnh.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![Nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- **Hiện trạng.** Xe chắn trước tường gạch, người nằm gần vạch đôi và phía bánh sau. Nền phản sáng thành mảng, nhưng mưa rơi chưa rõ. Đúng phần chắn ngang của S-01, còn góc nhìn dễ lặp với các ảnh khác.
- **Nhận xét nhãn.** Mask người giữ riêng sải chân trước bánh tối. Giữ bus và person.
- **Cần cải thiện kịch bản.** Đảo hướng xe trong một lượt đối chứng, cho người băng từ phía tường để đa dạng hóa chiều xuất hiện.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![Nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- **Hiện trạng.** Xe lớn trước hàng rào, người cắt qua làn gần mũi tên trắng. Mặt đường ướt sáng ở tiền cảnh. S-01 cho thấy người băng qua trước xe, nhưng không có ô tô trong vùng quan sát rõ.
- **Nhận xét nhãn.** Mask person tách khỏi mảng phản sáng. Box xe ôm phần gương và thân nhìn thấy. Giữ hai nhãn.
- **Cần cải thiện kịch bản.** Đặt xe con chờ ở làn có mũi tên, với đèn pha rọi chéo qua lối đi của người.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![Nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- **Hiện trạng.** Nút giao đèn đỏ gần như trống ngoài xe buýt và người ở làn tiếp cận. Bối cảnh đêm và nền ướt phù hợp S-01, mật độ nhìn thấy còn thấp.
- **Nhận xét nhãn.** Box người hẹp 27 px nhưng bao đủ đầu và chân. Mask xe buýt không lan vào vùng phản quang. Giữ hai nhãn.
- **Cần cải thiện kịch bản.** Thêm xe đang dừng theo tín hiệu ở nhánh ngang, lấy khung trước và sau khi người đi vào làn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![Nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- **Hiện trạng.** Dầm trên cao và cột gần đầu xe chia vùng sáng tối. Người đi qua nửa phải của xe chắn ngang. Độ bóng đường thể hiện nền ướt, còn mái che làm tín hiệu mưa S-01 yếu.
- **Nhận xét nhãn.** Mask xe kết thúc ở vùng cột che. Box người bao đủ phần thấy được. Không có box ô tô trong nhãn.
- **Cần cải thiện kịch bản.** Lấy chuỗi lúc camera ra khỏi vùng dưới dầm để so ánh sáng và khả năng nhìn thấy mưa với cùng bố trí xe.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![Nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- **Hiện trạng.** Ô tô tối lộ ở bên trái đuôi xe, đèn pha quét mặt đường. Người đi gần vạch vàng. Khung này thể hiện cả ba lớp của S-01 với mức che rất khác nhau giữa hai ô tô.
- **Nhận xét nhãn.** Car #4 có visibility 0,580 và giữ được dáng xe. Car #2 chỉ lộ 6×2 px, visibility 0,001, nên loại khỏi tập huấn luyện chính hoặc giữ riêng để phân tích.
- **Cần cải thiện kịch bản.** Dịch #2 ra ngoài đường nhìn của gầm xe theo từng khoảng để thu đủ ca chỉ lộ đèn đến ca lộ nửa thân.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![Nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- **Hiện trạng.** Cột hầm che phía trái của xe, còn người đi ở vùng sáng gần bánh trước. Hình học chắn ngang vẫn phù hợp S-01, nhưng bóng cột và đèn trần nổi bật hơn mưa.
- **Nhận xét nhãn.** Mask xe chừa cột, visibility 0,862. Person có visibility 1,000. Giữ hai nhãn và ca che xe bởi cột.
- **Cần cải thiện kịch bản.** Lấy thêm khung lúc người còn ở ranh giới bóng cột, với một lượt ngoài hầm để giữ được dấu hiệu mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![Nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- **Hiện trạng.** Xe chắn ngang bên dãy cửa xanh dưới dầm. Người lộ rõ trước thân xe, phần đường còn lại vắng. Ảnh đạt bố cục S-01, nhưng vẫn thiếu xe con nhìn thấy và mưa trực tiếp.
- **Nhận xét nhãn.** Box ôm được dáng người và mask xe tách nền cửa xanh. Giữ bus và person.
- **Cần cải thiện kịch bản.** Bổ sung một xe van đang chờ ở phần làn còn thấy được và thêm người đi từ phía cửa xanh ra để tạo nhiều cự ly.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![Nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- **Hiện trạng.** Cột giữa hầm chia thân xe thành hai mảng, người rất khó thấy vì đứng trong vùng tối trước cột. Đây là ca tương phản thấp của S-01, với mưa khó nhận ra.
- **Nhận xét nhãn.** Mask xe tách hai mảng nhưng box bao cả hai, visibility 0,660. Person có visibility 1,000 dù tối. Giữ làm ca kiểm tra độ tương phản.
- **Cần cải thiện kịch bản.** Lấy một chuỗi người đi từ bóng cột ra vùng đèn bên phải và gắn cùng cấu hình ID để so khả năng nhận diện theo ánh sáng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![Nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- **Hiện trạng.** Vạch sang đường nằm ngay trước xe buýt. Người ở phía đầu xe, một phần xe đỏ lộ bên phải. Đây là ca S-01 có vạch qua đường dễ đọc, còn cảnh khá tối.
- **Nhận xét nhãn.** Car #6 có phần lộ 57×36 px, visibility 0,457. Car #2 chỉ 3×3 px, nên để riêng. Mask người tách khỏi sọc trắng.
- **Cần cải thiện kịch bản.** Cho xe đỏ chờ xa vạch hơn và thu cả quá trình người đi trên sọc, từ lúc sát đầu xe tới giữa đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![Nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- **Hiện trạng.** Đèn dưới kết cấu thép chiếu xuống vạch vàng và nền đường. Người lộ trước thân xe. Ô tô ở xa bên trái quá nhỏ để nhận diện qua ảnh thường, nên mật độ hữu hình vẫn thấp so với S-01.
- **Nhận xét nhãn.** Car #4 có visibility 1,000 nhưng box chỉ 9×4 px. Nên lọc theo kích thước, đồng thời giữ nhãn bus và person.
- **Cần cải thiện kịch bản.** Đưa xe con xa vào làn còn nhìn thấy rõ hơn và lấy thêm một khung ở ngoài phần mái che để thấy mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![Nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- **Hiện trạng.** Vật cản tối che vùng trái của xe và khiến người đi bộ khó phân biệt với nền. Cảnh có che khuất và tương phản thấp, nhưng ảnh chưa cho thấy người bị chính xe buýt che như biến thể S-01.
- **Nhận xét nhãn.** Mask xe dừng ở biên vật cản, visibility 0,797. Box người chỉ rộng 29 px nhưng bao phần dáng thấy được. Giữ làm ca nền tối.
- **Cần cải thiện kịch bản.** Chụp thêm một lượt đổi đường đi của người sao cho lúc đầu bị sườn xe buýt che, rồi hiện dần ở đầu xe.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![Nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- **Hiện trạng.** Trước tòa nhà cong, người chính đi sát đầu xe và người thứ hai đứng phía vỉa hè phải. S-01 có đủ ca hai người, nhưng người phụ vẫn nhìn thấy khá rõ. Mặt đường bóng, mưa rơi khó thấy.
- **Nhận xét nhãn.** Hai box person tách nhau. #29 có box 40×92 px và visibility 0,999. Giữ cả hai lớp người và xe buýt.
- **Cần cải thiện kịch bản.** Cho người thứ hai vào vùng khuất ở đầu xe trước khi người chính băng qua để có thêm pha lộ dần.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![Nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- **Hiện trạng.** Xe buýt chắn ngang tại nút có đèn tín hiệu. Người đi gần bánh sau, nền bên phải phản sáng. Bố cục đạt phần chắn đường của S-01, còn xe con và mưa chưa rõ trong ảnh.
- **Nhận xét nhãn.** Mask người phân biệt với phần bánh tối và không có ô tô đủ dấu hiệu để đề xuất box bổ sung.
- **Cần cải thiện kịch bản.** Bố trí xe con đứng chờ trên nhánh trái, giữ đèn tín hiệu và chụp lúc người đi qua làn có xe.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![Nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- **Hiện trạng.** Tường đá nhận một đốm đèn mạnh, người ở gần đầu xe. Phần ô tô chỉ lộ dưới gầm, nên chưa đọc rõ vai trò xe con phía trước theo S-01.
- **Nhận xét nhãn.** Car #2 lộ dải 81×11 px với visibility 0,094. Giữ bus và person, rà riêng car trước khi dùng để huấn luyện.
- **Cần cải thiện kịch bản.** Dời xe con từ dưới gầm ra phía trái đuôi xe theo từng bước và giảm đèn rọi tường để chi tiết xe dễ phân biệt.

## Tổng kết cả lô

| Quan sát | Kết quả |
|---|---:|
| Ảnh được đánh giá | 30 |
| Box nhìn thấy của `person` | 32 |
| Box nhìn thấy của `car` | 14 |
| Box nhìn thấy của `bus` | 30 |
| Ảnh có ít nhất một box `car` | 10/30 |
| Box `car` có ít nhất một cạnh dưới 20 px | 8/14 |
| Visibility của xe buýt | 0,660–0,989 |
| Visibility của người chính #3 | 0,999–1,000 |

**Ba vấn đề lặp lại.**

1. Xe buýt chắn ngang, đầu hướng phải ở cả 30 ảnh. Người chính lặp trang phục và hầu như luôn lộ toàn thân. Cây hoặc cột có thể che xe buýt, nhưng tình huống người ló ra khỏi vùng xe che còn ít.
2. Mật độ trong khung thấp. Có ô tô ở 10 ảnh, với 8 box rất hẹp hoặc rất nhỏ. Hai người phụ chỉ xuất hiện trong `8a6f0943.png` và `e04b23dc.png`. Cả hai gần như nhìn trọn.
3. Nền đường bóng và đèn phản chiếu giúp nhận ra bối cảnh ẩm ướt. Mưa rơi khó đọc, đặc biệt trong hầm hoặc dưới dầm. Quầng đèn trên tường đôi lúc sáng hơn vùng người đi bộ.

**Tình huống còn thiếu.** Cần chuỗi cùng góc máy cho thấy người từ chỗ bị thân xe che tới lúc lộ toàn thân, nhất là cảnh có thêm người thứ hai còn khuất. Cần thêm giao lộ ngoài trời có vạch sang đường, xe con đủ lớn để nhận dạng và mưa nhìn rõ trước đèn.

**Lần chạy tiếp theo.** Giữ cấu hình S-01 làm mốc, đặt xe buýt ở hai đầu của khoảng 10–12 m và thay đổi hướng đặt theo từng lượt. Ghi liên tiếp trước, trong và sau khi người ló ở đầu hoặc đuôi xe, rồi đo phân bố visibility theo frame. Bố trí một ô tô trong vùng nhìn rõ và một ô tô lộ dần. Chạy lại cùng bố cục với mức mưa 42 và một mức cao hơn, có phiên bản ngoài trời dùng đèn pha để kiểm tra hạt mưa và độ tương phản. Giữ các box rất nhỏ trong nhãn gốc để truy vết, và tách chúng khi đánh giá khả năng nhận diện từ RGB.
