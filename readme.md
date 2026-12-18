# Medical English & PubMed Reader (v3.0)

Ứng dụng web học tiếng Anh y khoa chuyên ngành **Ngoại Lồng ngực (Thoracic Surgery)** & **Ngoại Mạch máu (Vascular Surgery)** kết hợp đọc bài báo **PubMed** mỗi ngày, thiết kế mobile-first tối ưu cho **iPhone 14 (Safari)** với phong cách **Pastel Green Liquid Glass**.

## Các nâng cấp mới nhất (v3.0)

1. **Random Mixed Practice (thay thế hoàn toàn Word Matching)**

   * Trộn ngẫu nhiên 5 dạng bài trong một buổi học: **Flashcard (3D Flip)**, **Multiple Choice**, **Fill in the Blank**, **English → Vietnamese**, và **Vietnamese → English**.
   * Cơ chế trộn thông minh: tự động bỏ qua dạng bài thiếu dữ liệu (chỉ tạo Fill in the Blank khi có câu ví dụ), không lặp cùng một từ liên tiếp, không lặp cùng một dạng bài quá 2 lần liền nhau, ưu tiên Flashcard/MCQ khi bắt đầu và tăng Fill/VN→EN với từ đã ôn nhiều lần.
   * Màn hình kết quả có **Phân tích theo từng dạng bài**, danh sách **Các từ trả lời sai / cần ôn thêm**, và các nút **Practice Again**, **Review Incorrect Answers**, **Back to Dashboard**.

2. **Âm thanh phản hồi (Audio Feedback — Web Audio API)**

   * Phát âm thanh ngắn, vui tai khi trả lời đúng (kèm hiệu ứng viền xanh lá) và âm báo nhẹ nhàng khi trả lời sai (kèm viền cam/đỏ và giải thích đáp án đúng).
   * Tuân thủ chính sách autoplay của iPhone Safari (chỉ khởi tạo âm thanh sau tương tác người dùng), không ảnh hưởng đến Web Speech API phát âm từ vựng.
   * Cài đặt trong **Settings**: bật/tắt **Sound Effects**, thanh trượt **Volume (0–100%)**, và 2 nút **Preview Correct / Incorrect Sound**.

3. **Learning Dashboard 3 khu vực + Daily Learning Goals + Learning Streak**

   * **Today's Learning Goal**: 2 thanh tiến độ độc lập cho **New Words** (mặc định 5 từ/ngày) và **Review Words** (mặc định 15 từ/ngày), kèm thông báo chúc mừng nhẹ khi hoàn thành (không khóa tính năng học thêm).
   * **3 khu vực hành động 1 chạm**: **Learn New Words** (chọn Deck, học từ chưa thuộc), **Review — Smart SRS** (ưu tiên từ quá hạn & từ yếu, chọn Mixed SRS hoặc Flashcard SRS), và **Test Yourself** (chọn Deck + số câu, mở Random Mixed Practice).
   * **Learning Streak**: tính theo **ngày địa phương** (`YYYY-MM-DD`), hiển thị đầy đủ **Current Streak**, **Longest Streak**, **Total Learning Days** và **Last Study Date** (không tính ngày chỉ mở app, không cộng trùng trong ngày).

4. **Smart SRS (Ôn tập thông minh) & Bảo toàn dữ liệu**

   * Thứ tự ưu tiên: **Quá hạn** → **Hay trả lời sai** → **Đang học đến hạn** → **Từ mới** → **Đã thuộc đến hạn** (giới hạn số từ đã thuộc để không lấn át từ yếu).
   * Phân biệt rõ **Practice** (luyện tập tự do, không đổi lịch SRS) và **SRS Review** (cập nhật SM-2 & lịch ôn tập); chống ghi nhận trùng câu hỏi bằng bộ khóa phiên.
   * Giữ nguyên cấu trúc IndexedDB (`MedEngPubMedDB` v2, 10 Object Stores) — **không xóa hoặc reset dữ liệu cũ**.

## Checklist kiểm thử thủ công trên iPhone 14 Safari

Do môi trường kiểm thử tự động không chạy trên thiết bị iPhone 14 vật lý, vui lòng xác nhận thêm các mục sau trên Safari iOS:

* \[ \] Mở **Settings** → bấm **Preview Correct Sound** & **Preview Incorrect Sound** để kiểm tra âm thanh phát ra sau chạm đầu tiên và điều chỉnh **Volume**.
* \[ \] Trong **Random Mixed Practice**, bấm nghe phát âm từ vựng rồi chọn đáp án để xác nhận âm thanh phản hồi không làm ngắt hoặc lỗi giọng đọc tiếng Anh.
* \[ \] Kiểm tra 3 khu vực **Learn New Words / Review / Test Yourself** hiển thị xếp dọc gọn gàng trên màn hình iPhone 14, không cuộn ngang, không bị thanh điều hướng che nút bấm.
* \[ \] Vuốt lật thẻ Flashcard 3D trên Safari để xác nhận mượt mà và không xung đột cử chỉ vuốt mép quay lại của iOS.
* \[ \] Nhấn **Làm mới PubMed** trên thiết bị có internet để xác nhận tải 2 bài Thoracic + 2 bài Vascular bình thường.

## Cập nhật PWA

Chép đè 3 tệp `index.html`, `sw.js` (`medeng-pubmed-v4`) và `README.md` vào thư mục triển khai hiện tại (giữ nguyên `manifest.json`). Trình duyệt sẽ tự động làm mới bộ nhớ đệm mà vẫn giữ nguyên toàn bộ dữ liệu IndexedDB.