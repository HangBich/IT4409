# NHẬT KÝ VIBE CODING (AI LOG) - LANDING PAGE

* **Học viên:** Hang Nguyen Thi Bich
* **Sản phẩm Landing Page:** HW-Solver (Ứng dụng chụp ảnh chữa bài tập bằng AI)

---

## MÔ TẢ 3 VÒNG LẶP PROMPT

### 🟩 VÒNG 1: Khung cấu trúc tổng thể (HTML Layout)
* **Prompt gửi AI:**
  > "Hãy tạo cấu trúc HTML5 cho một landing page một trang giới thiệu ứng dụng di động có tên 'HW-Solver' (App chụp ảnh chữa bài tập thông minh). Cấu trúc phải chuẩn semantic bao gồm: header (navbar có logo, links, và button tải), section hero (tiêu đề h1, đoạn mô tả ngắn, nhóm nút CTA tải app, và một vùng chứa ảnh mockup), section features (lưới tính năng gồm 3 thẻ con), section workflow (quy trình sử dụng app qua 3 bước), và footer."
* **Kết quả nhận được:** AI thiết lập khung HTML rất sạch, chia đúng các thẻ ngữ nghĩa `<header>`, `<section>`, `<nav>`, `<footer>` mà không bị lạm dụng thẻ `<div>`.
* **Lý do:** Thiết lập móng vững chắc cho dự án để cấu trúc dữ liệu không bị lỗi khi viết CSS.

### 🟨 VÒNG 2: Styling & Màu sắc (CSS Phong cách cụ thể)
* **Prompt gửi AI:**
  > "Dựa trên khung HTML ở Vòng 1, viết mã CSS độc lập. Thiết kế theo phong cách giao diện SaaS hiện đại, tối giản. Sử dụng hệ màu chủ đạo: màu xanh navy đậm (#1e3a8a) cho text tiêu đề/nút chính, màu xanh electric (#3b82f6) làm màu nhấn làm nổi bật các từ khóa quan trọng và icon. Nền của hero section sử dụng dải màu gradient nhẹ nhàng, tươi sáng từ xanh lá nhạt sang xanh dương nhạt để tạo cảm giác tri thức và công nghệ."
* **Kết quả nhận được:** Hệ thống có màu sắc trực quan, độ tương phản text và background tốt đạt chuẩn tiếp cận người dùng. Các khối card được xếp gọn gàng nhờ CSS Flexbox.
* **Lý do:** Định hình bản sắc thị giác cho sản phẩm giáo dục công nghệ: Vừa uy tín (Navy) vừa trẻ trung, nhạy bén (Electric Blue & Gradient).

### 🟦 VÒNG 3: Chi tiết & Polish (Tinh chỉnh khoảng cách & Hiệu ứng động)
* **Prompt gửi AI:**
  > "Hãy bổ sung và làm mượt mã CSS: 
  > 1. Thêm thuộc tính scroll-behavior: smooth vào toàn cục để cuộn trang êm ái.
  > 2. Đưa thuộc tính transition: all 0.3s cubic-bezier(...) vào các nút bấm và thẻ feature-card để khi hover chuột vào, chúng sẽ nhấc nhẹ lên (transform translateY) và đổ bóng mịn màng.
  > 3. Cấu hình Media Queries chi tiết: Khi màn hình nhỏ hơn 992px, chuyển hero section, lưới tính năng và quy trình bước thành hàng dọc (flex-direction: column). Khi dưới 768px, ẩn bớt thanh nav-links để chống vỡ khung trên thiết bị di động."
* **Kết quả nhận được:** Sản phẩm hoàn thiện có tính tương tác cao (Interactive UI), trải nghiệm mượt mà, responsive hoàn hảo từ desktop xuống mobile nhỏ.
* **Lý do:** Tinh chỉnh vi mô (Micro-interactions) là chìa khóa nâng cao trải nghiệm người dùng trên môi trường web thương mại thực tế.
