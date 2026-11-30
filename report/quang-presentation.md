# Phần trình bày của Quang

Quang trình bày một khối liền từ slide 8 tới slide 11: thách thức và cơ chế của phương pháp (slide 8), thí nghiệm loại bỏ thành phần E3 (slide 9), thí nghiệm điểm gãy E4 (slide 10) và phần đối chiếu dự đoán (slide 11). Đây là các phần Quang làm theo bảng phân công ở phụ lục A của báo cáo. Bản lời nói dưới đây khoảng 1.150 tiếng, đọc vừa phải mất khoảng sáu phút.

## Mạch trình bày theo slide

| Slide | Phần nói của Quang | Thời lượng dự kiến |
|---|---|---:|
| 8 | Thách thức C, hạn chế F, cơ chế của P, nối về môn học | 90 giây |
| 9 | E3: bỏ các pha giữa hai chữ số | 60 giây |
| 10 | E4: tăng pha lăn có kiểm soát tới khi gãy | 90 giây |
| 11 | Đối chiếu bốn dự đoán viết trước thực nghiệm | 100 giây |
| Chuyển phần | Mời Tiên kết luận | 10 giây |

Phúc nói ngay trước, từ slide 5 tới slide 7: baseline, dải tuần hoàn, E1 và E2. Slide 8 giải thích vì sao dải tuần hoàn thắng, nên mở đầu bằng câu nối từ kết quả E1. Phần hỏi đáp không chia người: ai nắm câu hỏi thì trả lời.

## Lời nói cho slide 8

“Phúc vừa cho thấy dải tuần hoàn đọc tốt hơn baseline ở tầng lăn. Em xin giải thích vì sao.

Thách thức của nhóm là chữ số cuối đang lăn. Khi bánh xe đang chuyển từ chữ số d sang d cộng 1, ô cửa sổ chỉ cho thấy nửa dưới của d, khe nền ở giữa và nửa trên của d cộng 1. Khung cửa sổ che mất một phần mỗi chữ số, nên đây là một dạng che khuất do chính đồng hồ tạo ra. Nhóm đo cường độ của nó bằng pha lăn, tức phần bánh xe đã quay qua: pha 0 là chữ số nằm giữa ô, pha 0,5 là hai chữ số chia đôi ô.

Baseline so ô cuối với mười mẫu chữ số đứng yên. Khi pha lăn tăng, phần ô còn giống mẫu đúng ngày càng ít, và một mẫu sai có hình dạng tình cờ giống hai nửa chữ số sẽ thắng. Đó là hạn chế của cách làm thông thường: độ chính xác chữ số cuối của baseline tụt từ 64% ở tầng lăn nhẹ xuống 21% ở tầng lăn nặng.

Phương pháp của nhóm không đổi phép so khớp mà đổi tập mẫu. Nhóm xếp mười mẫu thành một dải theo đúng thứ tự trên bánh xe, từ 0 đến 9 rồi nối vòng. Hình bên trái là một đoạn dải với ba cửa sổ ở các vị trí khác nhau. Mọi trạng thái lăn đều là một đoạn liền của dải này, nên luôn có một cửa sổ trên dải giống ô thật. Vị trí của cửa sổ khớp nhất cho biết cả chữ số lẫn pha lăn. Nói gọn, pha lăn từ chỗ là nhiễu trở thành một đại lượng được ước lượng.

Phương pháp dựa trên hai nội dung của môn học: so khớp mẫu bằng tương quan chuẩn hóa, tức đo hai ảnh giống nhau tới đâu mà không phụ thuộc độ sáng chung, và tìm phép dịch bằng vị trí đạt tương quan lớn nhất. Phần nhóm tự sửa là bước dựng mẫu. Theo thang tính mới của đề, đó là mức 2; các dự đoán điểm gãy viết trước khi cài đặt nhắm tới mức 3, và em sẽ đối chiếu chúng ở cuối phần thực nghiệm.

Nhóm cố định ba điều bằng giả định: vùng đọc đã được cắt và nắn phẳng, hướng ảnh biết trước, và chỉ xét đồng hồ năm chữ số. Ánh sáng, độ mờ và vết bẩn được giữ nguyên như ảnh thật.

Nếu cơ chế này đúng, bỏ các cửa sổ nằm giữa hai chữ số thì mức tăng phải mất. Thí nghiệm E3 kiểm tra đúng điều đó.”

## Lời nói cho slide 9

“Thí nghiệm E3 trả lời câu hỏi: mức tăng có thật sự đến từ phần được thiết kế cho ô đang lăn hay không. Nhóm giữ nguyên toàn bộ phương pháp và cấu hình, chỉ bỏ các cửa sổ nằm giữa hai chữ số trên dải. Khi đó phương pháp chỉ còn các cửa sổ gần tâm chữ số, tức gần giống mười mẫu rời của baseline.

Kết quả gần như trở về baseline. Ở tầng lăn nặng, độ chính xác chữ số cuối giảm từ 28,75% xuống 21,38%, trong khi baseline là 20,64%. Trên toàn tập đánh giá, con số là 48,95%, so với 48,25% của baseline và 54,45% của phương pháp đầy đủ.

Nghĩa là trong 6,20 điểm phần trăm tăng thêm, khoảng 5,5 điểm đến từ chính các pha giữa hai chữ số. Phần thay đổi phụ như cách co mẫu hay cách giải mã chỉ đóng góp khoảng 0,7 điểm. Thành phần nhắm vào thách thức là thành phần đang chịu lực.”

## Lời nói cho slide 10

“Thí nghiệm E4 tăng dần cường độ thách thức một cách có kiểm soát để tìm điểm gãy. Ảnh thật không cho biết chính xác pha lăn, nên nhóm tạo ảnh lăn tổng hợp: ghép nửa dưới của một ô chữ số d đứng yên với nửa trên của ô chữ số d cộng 1, ở các pha từ 0 đến 0,5. Có 165 cặp ô lấy từ tập phát triển. Tiêu chí gãy định trước là tỉ lệ đọc ra d hoặc d cộng 1 xuống dưới 50%.

Đường màu nâu là baseline được phép trượt mẫu lên xuống 6 điểm ảnh. Nó gãy ở pha 0,20 với 47,27%, và gãy sớm hay muộn theo bán kính trượt: 0,10, 0,20 và 0,30 khi bán kính là 2, 6 và 10 điểm ảnh. Đường màu xanh là dải tuần hoàn: nó giữ trong khoảng 56 đến 70% suốt dải pha, không xuống dưới 50% ở pha nào.

Pha lớn nhất có thể là 0,5, nên không thể làm nặng thêm theo pha. Nhóm làm nặng thêm theo một chiều khác: cho bước bánh xe thật lệch khỏi bước của dải. Khi đó phương pháp bắt đầu gãy. Độ chính xác định vị pha gãy ở pha khoảng 0,4 khi bước khớp, sớm dần về 0,3 khi bước thật dài hơn từ 10%, và gãy ở cả pha nhỏ khi bước thật ngắn hơn từ 15%. Sai số định vị pha theo từng pha nằm ở slide dự phòng 16; phép quét lệch bước nằm ở mục 8.4 của báo cáo.”

## Lời nói cho slide 11

“Trước khi cài đặt, nhóm đã viết bốn dự đoán về nơi các phương pháp sẽ gãy. Bảng này đối chiếu từng dự đoán với kết quả.

Dự đoán 1: baseline gãy quanh pha bằng bán kính trượt chia cho bước bánh xe. Chiều thay đổi đúng, điểm gãy dời đều theo bán kính, nhưng xảy ra muộn hơn dự đoán từ 0,07 đến 0,13. Lý do là mẫu đúng vẫn thắng khi phần trùng còn đủ lớn, không cần trùng trọn. Đánh giá: đúng một phần.

Dự đoán 2: dải tuần hoàn không gãy giữa tầng nhẹ và tầng trung bình. Trên ảnh tổng hợp nó không xuống dưới 50%; trên ảnh thật, khoảng chênh giữa hai tầng giảm từ 12 điểm của baseline còn 5 điểm, nhưng vẫn lớn hơn mức vài điểm đã dự đoán. Đúng một phần.

Dự đoán 3 sai, và đây là phát hiện quan trọng nhất. Nhóm dự đoán phần lớn lỗi còn lại sẽ là lệch sang chữ số kề bên. Thực tế chỉ 25% lỗi ở tầng nặng là lệch một chữ số. E4 cho thấy ngay cả khi chữ số đứng yên, một phần ba số cặp vẫn bị đọc sang chữ số khác hẳn. Lỗi chính vì thế là nhầm hình dạng chữ số, chung với baseline, không phải lỗi định vị pha.

Dự đoán 4: phương pháp gãy khi chiều cao chữ số lệch quá 9%. Trên ảnh thật chỉ có 18 ảnh như vậy, chưa đủ để kết luận. Trên ảnh tổng hợp, lệch bước làm định vị pha gãy sớm dần, gần mức 9% đã dự đoán nhưng không có ngưỡng sắc. Đúng một phần.

Mời Tiên tổng kết kết quả của nhóm.”

## Câu hỏi có thể gặp

1. Vì sao không dùng mạng học sâu? Đề yêu cầu kỹ thuật nối được về nền tảng môn học; nhóm chọn so khớp mẫu để lập luận được cơ chế và dự đoán điểm gãy. Công trình dùng học sâu cho bài này được nêu ở mục 3 của báo cáo.
2. Phương pháp có biết chiều quay của bánh xe không? Chưa. Dải xếp xuôi và xếp ngược khớp gần như bằng nhau trên 836 ảnh đang lăn của tập phát triển (tương quan trung bình 0,420 và 0,421). Đây là giả định yếu nhất; slide dự phòng 13.
3. Ảnh tổng hợp có đại diện cho ảnh thật không? Chỉ cho biết cơ chế, không cho số tuyệt đối: hai nửa có thể đến từ hai đồng hồ khác nhau, và chu kỳ ghép cố định 60 hàng. Slide dự phòng 14.
4. Vì sao tầng nặng vẫn chỉ 28,75%? Vì lỗi chính là nhầm hình dạng chữ số (dự đoán 3), không phải lỗi pha. Mẫu trung bình bị nhòe và kiểu chữ khác nhau giữa các đồng hồ là hai ứng viên, nhóm chưa kiểm chứng riêng.
5. Tham số có bị chọn trên tập đánh giá không? Không. Mọi tham số chọn trên tập phát triển; tập đánh giá chạy một lần cho cấu hình đã chốt.
6. Mức tăng có ý nghĩa thống kê không? Toàn tập +6,20 điểm, khoảng tin cậy 95% từ 4,42 đến 7,98, kiểm định McNemar p khoảng 1,1 nhân 10 mũ trừ 11. Tầng nhẹ +0,69 điểm, p khoảng 0,78, chưa có bằng chứng cải thiện.

## Các con số cần nhớ

| Ý nghĩa | Giá trị |
|---|---|
| Chữ số cuối, toàn tập đánh giá | Baseline 48,25%, bỏ pha giữa 48,95%, đầy đủ 54,45% |
| Chữ số cuối, tầng nặng | Baseline 20,64%, bỏ pha giữa 21,38%, đầy đủ 28,75% |
| Phần tăng do pha giữa hai chữ số | Khoảng 5,5 trên 6,20 điểm phần trăm |
| Điểm gãy baseline, bán kính 2, 6, 10 điểm ảnh | Pha 0,10; 0,20; 0,30 |
| Dải tuần hoàn trên ảnh tổng hợp | 56% đến 70%, không gãy theo pha |
| Định vị pha của dải tuần hoàn | Gãy khoảng pha 0,4; về 0,3 khi bước dài hơn từ 10% |
| Lỗi tầng nặng lệch một chữ số | 25,2% |

Nguồn: mục 1.2, 5, 8.3, 8.4 và 9.1 của báo cáo; [`e3_summary.csv`](../experiments/quang/results/e3_summary.csv), [`e4_curve.csv`](../experiments/quang/results/e4_curve.csv), [`e4_pitch_curve.csv`](../experiments/quang/results/e4_pitch_curve.csv).
