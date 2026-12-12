# Kiến trúc trợ lý CamSearch NL

## 1. Phạm vi và luồng xử lý

Trợ lý tiếng Việt dành cho người thử bản MVP CamSearch NL. Phạm vi gồm cài đặt, dữ liệu cần thiết, cách dùng và giới hạn được ghi trong README P-065.

Micro trình duyệt → SmallWebRTC → Silero VAD và nhận dạng giọng nói → LLM gọi search_knowledge → tổng hợp giọng nói → SmallWebRTC → loa. Pipeline Pipecat lưu nội dung từng lượt vào logs/transcript-*.jsonl để đối chiếu.

## 2. Cấu hình ban đầu

| Thành phần | Cấu hình |
| --- | --- |
| STT | Faster Whisper base chạy trên CPU, ngôn ngữ vi |
| LLM | DeepSeek deepseek-flash, chế độ không suy luận, temperature 0.3, tối đa 300 token |
| TTS | Piper chạy cục bộ, giọng vi_VN-vais1000-medium |
| VAD | Silero, ngưỡng 0.7, dừng sau 0.2 giây im lặng, bật ngắt lời |
| Kiến thức | 15 mục từ README P-065, top-k 3, ngưỡng 0.2 |

## 3. Grounding và dữ liệu nhật ký

Prompt yêu cầu gọi search_knowledge trước khi trả lời câu hỏi kiến thức và giới hạn nội dung vào tài liệu tìm được. Khi found=false, bot thông báo chưa có thông tin. Khi kết quả chỉ trùng tên sản phẩm, prompt vẫn yêu cầu có thông tin trả lời cụ thể trong tài liệu. FAQ được tìm theo từ khóa, có chuẩn hóa tiếng Việt và trọng số cho tiêu đề. Chỉ đưa đoạn transcript đã bỏ thông tin cá nhân vào báo cáo.

## 4. Thí nghiệm tuning

Đã thử bốn ngưỡng retrieval trên 19 câu và chọn 0,20 theo [kết quả offline](docs/EVALUATION.md#so-sánh-ngưỡng-retrieval). Chưa có số liệu độ trễ hoặc chất lượng từ pipeline giọng nói.

Dùng cùng các câu 2, 4, 10, 14 và 16 trong bộ eval. Thêm một nhịp ngập ngừng ở cùng vị trí trong câu 2 cho mỗi lượt chạy. Đo từ lúc ngừng nói đến lúc nghe âm đầu tiên của bot. Dùng đồng hồ hoặc bản ghi màn hình để đo end-to-end và dùng TTFB từng dịch vụ để phân tích.

| Cấu hình | Thay đổi so với baseline | Latency trung bình | Số lượt bị cắt | Đúng / tổng |
| --- | --- | --- | --- | --- |
| Baseline | Theo cấu hình ở mục 2 | TODO | TODO | TODO |
| A | VAD_STOP_SECS=0.6 | TODO | TODO | TODO |
| B | VAD_STOP_SECS=1.0 | TODO | TODO | TODO |
| C | LLM_MAX_TOKENS=150 | TODO | TODO | TODO |

Khôi phục giá trị baseline trước khi chuyển cấu hình, khởi động lại bot sau mỗi lần sửa. Ghi nhận kết quả trước khi chọn cấu hình cuối.

## 5. Hành vi cần xác minh

| Tình huống | Hành vi mong đợi |
| --- | --- |
| Ngoài phạm vi | Từ chối lịch sự bằng tiếng Việt |
| Câu hỏi mơ hồ | Hỏi lại ngắn gọn |
| Người dùng nói chen | Bot dừng lời đang phát |
| Provider báo lỗi | Đối chiếu lỗi trong terminal và kiểm tra lại cấu hình |
| Người dùng im lặng | Quan sát hành vi thực tế và ghi vào kết quả |

## 6. Tái lập

Dùng Python 3.13 và cài phụ thuộc bằng `python -m pip install -e ".[dev,local-speech]"`. Tạo .env từ .env.example và đặt các giá trị sau để tái lập cấu hình ở mục 2.

```dotenv
LLM_PROVIDER=openai
LLM_MODEL=deepseek-flash
LLM_BASE_URL=https://api.deepseek.com
OPENAI_API_KEY=sk-replace_me
STT_PROVIDER=whisper
STT_MODEL=base
TTS_PROVIDER=piper
TTS_MODEL=
TTS_VOICE=vi_VN-vais1000-medium
```

Điền key DeepSeek vào OPENAI_API_KEY vì endpoint DeepSeek dùng giao diện tương thích OpenAI. Chạy voice-agent check --online rồi voice-agent run. Lần đầu cần kết nối mạng để tải mô hình Whisper và giọng Piper. Mở http://localhost:7860/client và dùng tai nghe khi thử ngắt lời. Ghi phiên bản Python, Pipecat và điều kiện mạng khi thực hiện phép đo.

Kiểm tra CP1 trên Windows: đã tìm thấy Python 3.13.18. Môi trường kiểm tra không phân giải được pypi.org để tải Pipecat, và lệnh kiểm tra cấu hình báo thiếu API key vì .env còn giá trị mẫu. Chưa có lượt hỏi đáp qua micro để ghi nhận.
