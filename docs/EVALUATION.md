# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 100% (19/19)
```

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Đăng ký môn học ở đâu? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 2 | Lịch đăng ký học phần bắt đầu khi nào? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 3 | Hai môn trùng giờ thì làm sao? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 4 | Muốn rút học phần cần thủ tục gì? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 5 | Xin xác nhận đang học ở đâu? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 6 | Làm sao xin bản sao bảng điểm? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 7 | Hạn nộp học phí là khi nào? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 8 | Thanh toán học phí bằng cách nào? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 9 | Quên mật khẩu cổng sinh viên? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 10 | Mất thẻ sinh viên thì làm lại thế nào? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 11 | Đổi phòng ký túc xá ra sao? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 12 | Đặt phòng tự học ở thư viện như thế nào? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 13 | Xin bảo lưu kết quả học tập thế nào? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 14 | Nghỉ học thì có phải làm đơn không? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 15 | Nhận chứng chỉ tạm thời ở đâu? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 16 | Liên hệ cố vấn học tập thế nào? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Cần transcript/log thật |
| 17 | Giá vàng hôm nay bao nhiêu? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Ngoài phạm vi |
| 18 | Sân vận động trường mở cửa mấy giờ? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Ngoài phạm vi |
| 19 | Dự báo thời tiết Hà Nội ngày mai? | Chưa chạy giọng thật | Chưa chạy giọng thật | Chưa xác nhận | Ngoài phạm vi |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | Chưa có kết quả realtime |
| Từ chối đúng (ngoài phạm vi) | Chưa có kết quả realtime |
| Câu bịa thông tin | Chưa kiểm tra realtime |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | Chưa kiểm tra realtime |
| Latency trung bình (s) | Chưa đo |

## 4. Phân tích lỗi

Đánh giá realtime chưa thể thực hiện trong môi trường hiện tại vì chưa có API key và thiết bị
micro được sử dụng cho phiên lab. Khi chạy, cần ghi ba lỗi lớn nhất kèm nguyên nhân và bằng chứng
trích từ `logs/transcript-*.jsonl`:

1. Cắt lời do VAD hoặc ngập ngừng: kiểm tra `VAD_STOP_SECS`, thay đổi và đo lại cùng 19 câu.
2. Sai retrieval: so câu STT nghe được với heading trong knowledge base; hạ hoặc tăng
   `KB_MIN_SCORE` dựa trên kết quả chạy thật.
3. TTS đọc sai tên/mã: cập nhật cách đọc trong câu trả lời hoặc thay giọng/tốc độ, sau đó chạy lại
   các câu liên quan.
