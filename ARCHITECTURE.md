# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► Silero VAD ─► STT ─► LLM ◄──► search_knowledge
                                                   │
Loa ◄── WebRTC ◄──────────────────── TTS ◄────────┘
                                                   │
                                                   └──► logs/transcript-*.jsonl
```

**Domain:** Trung tâm Hành chính Sinh viên (dữ liệu lab có chủ đích sử dụng giả lập).
**Người dùng:** sinh viên muốn tra cứu nhanh học phần, học phí, giấy tờ, thẻ, ký túc xá và thư viện.
**Phạm vi:** các chủ đề có trong `knowledge/faq.md`. Câu hỏi ngoài 16 mục này phải từ chối lịch sự.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi` | Phù hợp pipeline OpenAI, hỗ trợ tiếng Việt |
| LLM | OpenAI `gpt-4.1-mini` | `temperature=0.3`, `max_tokens=300` | Cấu hình mặc định, cân bằng tốc độ và độ ổn định |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `voice=marin`, `speed=1.0` | Giọng rõ, streaming để giảm độ trễ nghe |
| VAD / turn-taking | Silero | `stop_secs=0.2`, `confidence=0.7`, interruptions bật | Cấu hình baseline của lab |
| Knowledge base | 16 mục, dữ liệu hành chính sinh viên giả lập | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Top 3 đủ ngữ cảnh cho câu hỏi ngắn |

## 3. Grounding và an toàn

- `prompts.py` yêu cầu agent trả lời ngắn, không markdown và chỉ dùng kết quả của `search_knowledge`.
- Với câu hỏi kiến thức, LLM phải gọi tool trước khi trả lời. Nếu tool trả `found=false`, bot phải
  nói rằng chưa có thông tin trong tài liệu thay vì suy đoán.
- Câu chào, cảm ơn và câu mơ hồ có thể được xử lý tự nhiên nhưng không được dùng để tạo ra dữ liệu
  hành chính ngoài knowledge base.
- Transcript chỉ ghi vai trò và nội dung text. Không ghi API key và không lưu file âm thanh.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`) | Chưa đo | Chưa đo | Chưa đo | Chưa chạy realtime vì chưa cấu hình API key/phần cứng |
| 1 | `VAD_STOP_SECS=0.8` | Chưa đo | Chưa đo | Chưa đo | Giảm nguy cơ cắt câu ngập ngừng, tăng chờ |
| 2 | `VAD_STOP_SECS=0.8`, `LLM_MAX_TOKENS=150`, `temperature=0.2` | Chưa đo | Chưa đo | Chưa đo | Câu ngắn hơn, có thể giảm độ trễ phát |
| 3 | Cấu hình #2 + `KB_TOP_K=2`, `KB_MIN_SCORE=0.2` | Chưa đo | Chưa đo | Chưa đo | Giảm bối cảnh gửi LLM, cần đo retrieval song song |

**Trạng thái:** chưa thể ghi kết luận số liệu vì cấu hình này cần API key hợp lệ và phiên chạy
giọng thật. Khi chạy, đo cùng 19 câu eval trên cùng máy/mạng, ghi TTFB và transcript, sau đó chọn
cấu hình duy nhất. Không ghi số liệu ước lượng là số đo thật.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có kiểm tra offline |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Chưa kiểm tra realtime |
| Người dùng ngắt lời | Dừng phát âm thanh và lắng nghe câu mới | Chưa kiểm tra realtime |
| Provider lỗi 401/429/timeout | `check --online` báo lỗi trước; chạy dừng rõ ràng thay vì giả kết quả | Có kiểm tra cấu hình; chưa kiểm tra key thật |
| Người dùng im lặng lâu | VAD chờ theo `VAD_STOP_SECS`, không gửi câu rỗng | Chưa kiểm tra realtime |

## 6. Reproducibility

- Python: 3.11.9 trong môi trường thực nghiệm.
- Thư viện: `pipecat-ai>=1.18,<2` theo `pyproject.toml`.
- Model: OpenAI `gpt-4.1-mini`, `gpt-4o-transcribe`, `gpt-realtime-2.1-mini`.
- Lệnh offline: `python -m pip install -e ".[dev]"`, `voice-agent eval`,
  `voice-agent submission-check`.
- Lệnh realtime: `voice-agent run`, truy cập `http://localhost:7860/client`.
- Phần cứng/mạng cho lần đo thực tế: cần ghi lại tên máy, hệ điều hành, mạng và phiên bản
  provider trong transcript hoặc checklist sau khi chạy. Không suy ra từ bài mẫu.
