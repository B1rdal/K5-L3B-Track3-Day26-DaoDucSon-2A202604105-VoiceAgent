# Báo cáo nộp bài

- Họ tên và MSSV: ĐÀO ĐỨC SƠN · 2A202604105
- Lớp: L3B
- Hình thức: cá nhân
- Domain: hỗ trợ vận hành và sử dụng bản demo CamSearch NL (P-065).

## Kết quả và phạm vi bàn giao

- Knowledge base có 15 mục lấy từ tài liệu dự án P-065.
- Retrieval offline đạt **18/19 (94,7%)** với ngưỡng 0,20. Đã so sánh bốn ngưỡng trên cùng bộ câu hỏi. Kết quả và lý do chọn ngưỡng được ghi trong [báo cáo đánh giá](../docs/EVALUATION.md).
- Ruff và 46 bài kiểm thử offline đã chạy thành công trên Python 3.13. Bài kiểm thử pipeline Pipecat chưa chạy vì chưa cài đủ phụ thuộc.
- Chưa hoàn thành chạy thử qua micro (CP1), đo độ trễ qua nhiều cấu hình (CP4) và đánh giá bằng giọng nói (CP5). Quá trình cài thư viện chưa hoàn tất và môi trường kiểm tra không kết nối được DeepSeek.

## Video demo

Chưa có video demo tại thời điểm nộp.

## Khai báo sử dụng AI

| Công cụ | Phần sử dụng |
| --- | --- |
| OpenAI Codex | Phân tích yêu cầu, soạn FAQ và câu hỏi kiểm thử, cấu hình DeepSeek và giọng nói cục bộ, chạy đánh giá retrieval offline và chuẩn bị tài liệu đo giọng nói. |
