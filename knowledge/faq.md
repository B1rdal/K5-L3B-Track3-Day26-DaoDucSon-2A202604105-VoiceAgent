# FAQ hỗ trợ bản MVP CamSearch NL

Nguồn: README của dự án [P-065](https://github.com/AI20K-Build-Phase-Cohort-5/P-065), các mục Kiến trúc, Cài đặt, Chạy và Giới hạn hiện tại. Phạm vi là hướng dẫn vận hành bản MVP.

## CamSearch NL dùng để làm gì?
CamSearch NL hỗ trợ tìm đoạn camera từ mô tả tiếng Việt về ngoại hình, địa điểm và thời gian.

## Chạy bản demo trên máy
Trong thư mục mvp, chạy uvicorn app:app với host 127.0.0.1 và port 8000. Sau đó mở localhost cổng 8000.

## Kiểm tra máy chủ đã sẵn sàng
Đợi giao diện báo mô hình đã sẵn sàng hoặc xem API /api/ready có trả ready bằng true.

## Chỉ mục dữ liệu và tệp index.db
Bản MVP cần tệp mvp/data/index.db và thư mục mvp/data/crops. Nhận dữ liệu từ trưởng nhóm theo hướng dẫn nội bộ.

## Thư mục video phát lại web_videos
Đặt video bản web trong thư mục mvp/web_videos để bản MVP có dữ liệu phát lại.

## Tệp manifest ánh xạ camera
Tệp mvp/manifest.csv ánh xạ tệp video sang tên camera và giờ bắt đầu quay.

## Ollama và mô hình hiểu câu hỏi
Cấu hình mặc định dùng Ollama với mô hình Qwen 2.5 7B để diễn giải câu hỏi thành điều kiện tìm kiếm.

## Fallback khi LLM lỗi
Nếu LLM gặp lỗi, agent chuyển sang bộ luật dự phòng để phân tích câu hỏi.

## Xếp hạng kết quả theo mô tả
MVP kết hợp độ tương đồng M-CLIP và màu áo quần theo tỷ lệ 70 phần trăm và 30 phần trăm, rồi gộp điểm theo người.

## Nới bộ lọc khi trống kết quả
Khi tìm kiếm ra không kết quả, agent có thể nới điều kiện rồi thử lại. Ví dụ, nếu ngày không có dữ liệu, agent có thể bỏ điều kiện ngày.

## Xem dòng thời gian kết quả
Agent gọi track_timeline cho ba kết quả khớp nhất để lấy hành trình theo camera và thời gian.

## Làm mờ và yêu cầu xem rõ
Ảnh được làm mờ mặc định. Luồng demo yêu cầu điều tra viên khác duyệt trước khi xem rõ.

## Hạn chế tìm theo danh tính
Luồng tìm kiếm từ chối yêu cầu dựa vào tên, giấy tờ hoặc khuôn mặt.

## Nhận dạng giọng nói thành chữ
MVP dùng nhận dạng giọng nói để chuyển âm thanh thành văn bản trước khi chuyển câu hỏi cho agent.

## Giới hạn ghép hành trình giữa camera
Theo tài liệu MVP, các lượt xuất hiện từ nhiều camera chưa được hợp nhất thành một hành trình xuyên camera duy nhất.
