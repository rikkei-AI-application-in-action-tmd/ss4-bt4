# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## 1. Đáp án lựa chọn
**Đáp án: Phương án B**
> "Hàm fib đệ quy trên có độ phức tạp O(2N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

## 2. Giải thích lý do lựa chọn
Phương án B tối ưu nhất trong kỹ thuật Iterative Prompting vì tính cụ thể cao và điều hướng AI cực kỳ chính xác:
- **Cung cấp ngữ cảnh lỗi rõ ràng:** Nêu rõ lý do "độ phức tạp O(2^N) gây treo hệ thống khi n = 50" giúp AI hiểu tại sao giải pháp trước đó thất bại.
- **Định hướng thuật toán cụ thể:** Chỉ định rõ phương pháp giải quyết là "Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization)", điều này loại bỏ khả năng AI dùng công thức toán học Binet (dễ sai số) hoặc chỉ khử đệ quy bằng vòng lặp thông thường mà không tối ưu không gian.
- **Ràng buộc thông số kỹ thuật (Độ phức tạp):** Ràng buộc chặt chẽ về độ phức tạp thời gian $O(N)$ và không gian $O(1)$ hoặc $O(N)$. AI sẽ bắt buộc phải sinh ra một giải pháp tối ưu tài nguyên nhất, đáp ứng tiêu chuẩn phần mềm.
- **Ràng buộc Data Type:** "Giữ nguyên kiểu trả về long" đảm bảo tính tương thích và ngăn AI tự đổi sang `int` hoặc `BigInteger` phá vỡ kiến trúc cũ.

## 3. Phân tích nhược điểm của 2 phương án còn lại
- **Phương án A ("Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."):**
  - **Nhược điểm:** Quá cảm tính và thiếu định hướng. Từ "chậm quá" và "tối ưu hơn" không đem lại thông số đo lường cho AI. AI có thể sinh ra giải pháp khử đệ quy bằng công thức toán học (Binet's formula) mà với n lớn có thể gây sai số dấu phẩy động (float precision), hoặc chuyển sang dùng mảng tốn $O(N)$ bộ nhớ mà không hề biết bạn muốn đạt mức độ tối ưu nào.
- **Phương án C ("Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."):**
  - **Nhược điểm:** Hiểu sai hoàn toàn vấn đề gốc. Việc thuật toán chạy chậm ở đây là do **độ phức tạp thuật toán** dạng hàm số mũ ($O(2^N)$) khi nó tính lặp lại cùng một giá trị nhiều lần, không phải do thiếu đa luồng (multi-threading).
  - Áp dụng Java Stream API `parallel` không giúp giảm số lần gọi đệ quy lặp thừa thãi mà ngược lại còn gây lãng phí bộ nhớ và CPU khổng lồ (overhead của quản lý thread), khiến máy bị sập nhanh hơn. Đây là một hướng dẫn hoàn toàn sai lầm về mặt kỹ thuật cho AI.
