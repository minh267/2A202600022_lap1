# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature tăng từ 0.0 → 1.5, câu trả lời trở nên đa dạng, sáng tạo và ít lặp lại hơn. Ở mức thấp (0.0), phản hồi rất ổn định và giống nhau; ở mức cao (1.0–1.5), nội dung phong phú hơn nhưng có thể kém chính xác hoặc lan man.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Nên đặt khoảng 0.2–0.4 để đảm bảo câu trả lời nhất quán, chính xác và ít sai lệch. Chatbot CSKH cần độ tin cậy cao hơn là sáng tạo.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí


**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng số request mỗi ngày:
10.000 × 3 = 30.000 calls
Tổng token:
30.000 × 350 = 10.5 triệu token/ngày

Thông thường, GPT-4o đắt hơn khoảng 5–10 lần so với GPT-4o-mini (tuỳ pricing cụ thể), nên tổng chi phí cũng cao hơn tương ứng khoảng 5–10 lần.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o phù hợp khi cần xử lý phức tạp như phân tích logic, viết nội dung chất lượng cao hoặc hỗ trợ ra quyết định.
GPT-4o-mini phù hợp cho chatbot cơ bản, FAQ, hoặc xử lý tác vụ đơn giản với số lượng lớn để tiết kiệm chi phí.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng khi cần phản hồi nhanh theo thời gian thực, như chatbot trò chuyện hoặc AI viết nội dung dài, giúp người dùng cảm thấy hệ thống phản hồi ngay lập tức. Ngược lại, non-streaming phù hợp khi cần xử lý hoàn chỉnh trước khi trả kết quả, như tạo báo cáo, phân tích dữ liệu hoặc khi độ chính xác và tính hoàn chỉnh quan trọng hơn tốc độ hiển thị.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
