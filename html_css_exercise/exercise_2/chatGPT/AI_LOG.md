### 🟩 VÒNG 1: Khung cấu trúc tổng thể (HTML Layout)

**Prompt gửi AI:**  
> "Hãy tạo cấu trúc HTML5 cho một landing page một trang giới thiệu ứng dụng di động có tên 'HW-Solver' (App chụp ảnh chữa bài tập thông minh). Cấu trúc phải chuẩn semantic bao gồm: header (navbar có logo, links, và button tải), section hero (tiêu đề h1, đoạn mô tả ngắn, nhóm nút CTA tải app, và một vùng chứa ảnh mockup), section features (lưới tính năng gồm 3 thẻ con), section workflow (quy trình sử dụng app qua 3 bước), và footer."

**Kết quả nhận được:**  
AI thiết lập khung HTML rất sạch, chia đúng các thẻ semantic như:
- `<header>`
- `<nav>`
- `<section>`
- `<footer>`

Các thành phần được phân chia hợp lý giúp dễ dàng viết CSS và responsive ở các bước sau.

**Lý do:**  
Ở vòng đầu tiên, mục tiêu chính là tạo bộ khung chuẩn semantic HTML để:
- Dễ maintain code
- Tối ưu SEO
- Giúp responsive và styling ở các vòng sau thuận tiện hơn

---

### 🟦 VÒNG 2: Styling & màu sắc (CSS Phong cách cụ thể)

**Prompt gửi AI:**  
> "Dựa trên khung HTML ở Vòng 1, viết mã CSS độc lập. Thiết kế theo phong cách giao diện SaaS hiện đại, tối giản. Sử dụng hệ màu chủ đạo: màu xanh navy đậm (#1e3a8a) cho text tiêu đề/nút chính, màu xanh electric (#3b82f6) làm màu nhấn làm nổi bật các từ khóa quan trọng và icon. Nền của hero section sử dụng dải màu gradient nhẹ nhàng, tươi sáng từ xanh lá nhạt sang xanh dương nhạt để tạo cảm giác tri thức và công nghệ."

**Kết quả nhận được:**  
AI tạo:
- Hệ thống màu sắc hiện đại
- Hero section gradient
- Các card bo góc
- Button hover effect
- Layout Flexbox/Grid responsive

Thiết kế mang phong cách startup SaaS khá chuyên nghiệp và trực quan.

**Lý do:**  
Ở vòng này tập trung vào:
- Tính thẩm mỹ
- Tạo nhận diện màu sắc đồng nhất
- Tăng trải nghiệm người dùng

Việc dùng gradient và electric blue giúp landing page mang cảm giác công nghệ hiện đại và năng động.

---

### 🟨 VÒNG 3: Chi tiết & Polish (Tinh chỉnh khoảng cách & Hiệu ứng động)

**Prompt gửi AI:**  
> "Hãy bổ sung và làm mượt mã CSS:
> 1. Thêm thuộc tính scroll-behavior: smooth vào toàn cục để cuộn trang êm ái.
> 2. Đưa thuộc tính transition: all 0.3s cubic-bezier(...) vào các nút bấm và feature-card để khi hover chuột vào, chúng sẽ nhấc nhẹ lên (transform translateY) và đổ bóng mịn màng.
> 3. Cấu hình Media Queries chi tiết: Khi màn hình nhỏ hơn 992px, chuyển hero section, lưới tính năng và quy trình bước thành hàng dọc (flex-direction: column). Khi dưới 768px, ẩn bớt thanh nav-links để giống xu hướng thiết kế di động."

**Kết quả nhận được:**  
AI cải thiện:
- Hiệu ứng hover mượt
- Scroll animation
- Responsive mobile tốt hơn
- Typography và spacing cân đối hơn

Landing page sau vòng này có cảm giác “production-ready” hơn rõ rệt.

**Lý do:**  
Mục tiêu của vòng cuối:
- Tăng độ chuyên nghiệp cho UI
- Tối ưu trải nghiệm mobile
- Tạo micro-interactions giúp website sinh động hơn

Những tinh chỉnh nhỏ về spacing, hover và responsive giúp giao diện giống sản phẩm thực tế hơn.