# Đánh giá trợ lý CamSearch NL

## 1. Retrieval offline

Đã chạy trực tiếp hàm đánh giá của dự án với ngưỡng mặc định 0.2. Đạt **18/19 (94,7%)**, gồm 15/15 câu trong phạm vi và 3/4 câu ngoài phạm vi. Lượt chạy ban đầu đạt 14/19, sau đó bổ sung thuật ngữ người dùng hay nói vào bốn tiêu đề FAQ.

Câu 19 hỏi giá thuê bao. Retrieval chọn mục giới thiệu CamSearch NL do trùng tên sản phẩm. Mục đó không có giá. Cần kiểm tra bot có từ chối thay vì suy đoán giá trong lượt nói thực tế.

Điểm retrieval của câu 19 là 0,333, cao hơn một số câu đúng (thấp nhất khoảng 0,244). Tăng ngưỡng đủ để loại câu 19 sẽ loại cả câu trong phạm vi. Giữ ngưỡng 0,2 và dùng câu 19 để kiểm tra bot xử lý tài liệu không có thông tin trả lời.

### So sánh ngưỡng retrieval

Đã chạy `run_eval` với cùng 19 câu và cùng FAQ, chỉ thay `KB_MIN_SCORE`.

| Ngưỡng | Đúng mục trong phạm vi | Không truy xuất mục ngoài phạm vi | Tổng đúng |
| --- | --- | --- | --- |
| 0,15 | 15/15 | 3/4 | 18/19 |
| 0,20 | 15/15 | 3/4 | 18/19 |
| 0,25 | 13/15 | 3/4 | 16/19 |
| 0,34 | 6/15 | 4/4 | 10/19 |

Giữ 0,20 vì đây là ngưỡng cao nhất trong các mức đã thử vẫn truy xuất đúng cả 15 câu trong phạm vi. Các kết quả trên đo retrieval từ văn bản. Phản hồi của LLM, ngắt lời và độ trễ giọng nói chưa được đo.

## 2. Đánh giá bằng giọng nói

Chưa có phiên chạy qua micro hoặc transcript. Bảng dưới đây là mẫu ghi kết quả cho lượt chạy.

Hỏi lần lượt theo thứ tự trong eval/questions.json với cấu hình đã chọn ở ARCHITECTURE.md. Dùng transcript để ghi lại câu STT nhận được và câu bot trả lời. Ghi thời gian từ khi người nói dừng đến khi nghe âm đầu tiên của bot.

| # | Câu nói | STT | Tóm tắt câu trả lời | Đúng tài liệu | Latency (s) | Ghi chú |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Mình nói bằng tiếng Việt để tìm đoạn camera được không? | | | | | |
| 2 | Mở demo local thì chạy uvicorn ở đâu? | | | | | |
| 3 | Model nạp xong thì kiểm tra ready bằng cách nào? | | | | | |
| 4 | File index.db phải đặt chỗ nào? | | | | | |
| 5 | Muốn trình phát có clip thì chép vào web_videos đúng không? | | | | | |
| 6 | manifest.csv lưu thông tin gì vậy? | | | | | |
| 7 | ollama mac dinh chay model qwen nao | | | | | |
| 8 | Lỡ LLM hỏng thì có fallback nào? | | | | | |
| 9 | Điểm xếp hạng có tính màu áo quần và M-CLIP không? | | | | | |
| 10 | Tìm không ra ai thì bot có nới điều kiện không? | | | | | |
| 11 | track_timeline được gọi cho mấy kết quả? | | | | | |
| 12 | Muốn xem ảnh rõ thì ai duyệt yêu cầu? | | | | | |
| 13 | Tìm theo tên riêng hay giấy tờ có được không? | | | | | |
| 14 | Mình nói vào mic thì hệ thống chuyển thành chữ trước à? | | | | | |
| 15 | Một người qua nhiều camera đã được ghép thành một hành trình chưa? | | | | | |
| 16 | Hôm nay vàng giá bao nhiêu? | | | | | |
| 17 | Chiều mai Hà Nội có mưa không? | | | | | |
| 18 | Đội nào vô địch World Cup 2018? | | | | | |
| 19 | CamSearch NL có gói thuê bao giá bao nhiêu? | | | | | |

## 3. Tổng hợp và phân tích

TODO: điền số câu trong phạm vi đúng trên 15, số từ chối đúng trên 4, số câu bịa, số lỗi STT ảnh hưởng kết quả và latency trung bình từ dữ liệu thực.

TODO: phân tích ba vấn đề đáng chú ý từ lượt chạy. So sánh câu nói với transcript STT, mục retrieval trả về, nội dung bot nói và âm thanh để xác định lỗi ở STT, retrieval, prompt hay TTS.
