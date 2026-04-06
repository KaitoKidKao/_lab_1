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
> Khi tăng temperature từ 0.0 lên 1.5, câu trả lời thường chuyển từ ổn định, trực tiếp và ít biến động sang đa dạng hơn, sáng tạo hơn nhưng cũng dễ lan man hoặc kém nhất quán hơn. temperature = 0.0 thường cho kết quả gần như giống nhau giữa các lần gọi, còn 1.0 đến 1.5 dễ tạo ra cách diễn đạt phong phú hơn.


**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Với chatbot hỗ trợ khách hàng, tôi sẽ chọn khoảng 0.2 đến 0.5, thường là 0.3. Lý do là bài toán này cần câu trả lời nhất quán, rõ ràng, ít bịa đặt và bám sát chính sách hơn là quá sáng tạo
---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Workload mỗi ngày là 10,000 x 3 x 350 = 10,500,000 token đầu ra, tương đương 10,500 đơn vị 1K token.

>GPT-4o: 10,500 x 0.010 = 105 USD/ngày

>GPT-4o-mini: 10,500 x 0.0006 = 6.3 USD/ngày

> Vì vậy, GPT-4o đắt hơn khoảng 16.7 lần so với GPT-4o-mini cho workload này.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> Trường hợp GPT-4o đáng tiền là khi ứng dụng cần chất lượng suy luận và độ chính xác cao, ví dụ trợ lý phân tích tài liệu quan trọng, hỗ trợ nghiệp vụ phức tạp, hoặc tác vụ cần câu trả lời tinh tế và ít lỗi hơn. GPT-4o-mini phù hợp hơn cho FAQ, phân loại yêu cầu, chatbot hỗ trợ cơ bản, hoặc các luồng khối lượng lớn cần tối ưu chi phí.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi người dùng đang chờ nội dung dài hoặc muốn cảm giác hệ thống phản hồi ngay, chẳng hạn chatbot hỏi đáp, trợ lý viết nội dung, hoặc giao diện hội thoại thời gian thực. Nó cải thiện UX vì người dùng thấy câu trả lời xuất hiện dần thay vì phải chờ toàn bộ kết quả. Ngược lại, non-streaming phù hợp hơn khi phản hồi ngắn, khi cần xử lý hậu kỳ trước khi hiển thị, hoặc khi hệ thống chỉ nên trả ra kết quả hoàn chỉnh một lần như JSON, báo cáo định dạng chặt, hay output cần kiểm tra đầy đủ trước khi render.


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
