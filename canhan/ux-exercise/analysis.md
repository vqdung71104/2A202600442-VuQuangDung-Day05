# UX exercise — NEO chatbot

## Sản phẩm
Vietnam Airlines — Chatbot NEO (chatbot hỗ trợ khách hàng, tra cứu chuyến bay)

## 4 paths

### 1. AI đúng
- User gõ mã đặt chỗ hoặc chọn menu "Quy định hành lý".
- NEO hiển thị chính xác trạng thái chuyến bay hoặc thông tin hành lý.
- User nhận được câu trả lời trực tiếp hoặc qua dạng thẻ (carousel) rất trực quan.
- UI hiển thị thông tin kèm các CTA cho bước tiếp theo, ví dụ: "Mua thêm hành lý", "Quay lại".
- Không hỏi confirm thừa thãi.

### 2. AI không chắc
- User gõ một từ khóa chung chung, ví dụ: "đổi vé", "trễ chuyến".
- NEO không đưa ra câu trả lời chốt ngay.
- Hệ thống đưa ra các lựa chọn dưới dạng Quick Replies, ví dụ: "Ý của bạn có phải là: [Điều kiện đổi vé], [Phí đổi vé]?".
- Vấn đề: nếu các gợi ý của bot đều không đúng ý người dùng, user không có nút "Không phải các ý trên" để thoát nhanh.

### 3. AI sai
- User gõ một câu hỏi phức tạp hoặc dài, ví dụ: "Mình lỡ chuyến bay sáng nay do kẹt xe thì giờ đổi vé mất bao nhiêu tiền?".
- NEO bắt sai keyword hoặc hoàn toàn không hiểu.
- User nhận biết ngay vì bot trả lời lạc đề hoặc xuất hiện câu cửa miệng "Xin lỗi, NEO chưa hiểu ý bạn".
- User phải tự gõ lại một câu ngắn hơn, đổi từ khóa, hoặc bấm "Quay lại Menu chính".
- Mạch trò chuyện bị cắt đứt thô bạo, bot không giữ được ngữ cảnh câu hỏi trước đó.

### 4. User mất niềm tin
- Sau nhiều lần bot báo "chưa hiểu" và lặp lại vòng lặp menu, user ức chế và muốn gặp người thật.
- Không có nút "Tắt bot" hay "Chuyển tư vấn viên" xuất hiện ngay lúc bot lỗi.
- Fallback có tồn tại, như chuyển live agent hoặc gọi 19001100, nhưng bị giấu sâu.
- User phải chủ động gõ "Gặp nhân viên" hoặc click tìm trong phần "Hỗ trợ khác".

## Path yếu nhất: Path 3 + 4
- Khi AI sai (Path 3), recovery flow rất kém: ném user về Menu chính khổng lồ thay vì giúp họ thu hẹp vấn đề.
- Cảm giác bị đẩy về vạch xuất phát làm trải nghiệm bị đứt gãy.
- Không có lối thoát rõ ràng ngay tại điểm gãy (Path 4).
- Khi user đang bế tắc nhất, bot không tự động gợi ý: "Bạn có muốn gặp nhân viên hỗ trợ không?".

## Gap marketing vs thực tế
- Marketing: truyền thông mạnh mẽ định vị NEO là "Trợ lý ảo thông minh", "Trợ lý AI", hỗ trợ giải đáp 24/7.
- Thực tế: NEO thiên về Rule-based/Decision Tree, dựa trên kịch bản nút bấm và bắt từ khóa cơ bản.
- Khả năng xử lý ngôn ngữ tự nhiên (NLP) còn yếu với các câu hỏi tự do.
- Gap lớn nhất: cụm từ "Trợ lý AI" tạo kỳ vọng user có thể chat tự nhiên, linh hoạt như với ChatGPT hay một nhân viên thật.
- Thực tế, user bị ép đi theo luồng nút bấm; chỉ cần lệch kịch bản là trải nghiệm lập tức đổ vỡ.