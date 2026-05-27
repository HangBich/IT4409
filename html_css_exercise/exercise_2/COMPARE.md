# BÁO CÁO SO SÁNH ĐỐI CHỨNG CÔNG CỤ AI - BÀI TẬP 2

* **Học viên:** Hang Nguyen Thi Bich
* **Đề tài:** Landing Page giới thiệu ứng dụng chữa bài tập thông minh
* **Công cụ đối chứng:** ChatGPT (GPT-4o) vs Gemini (Advanced) cùng thực hiện một yêu cầu prompt ở Vòng 2.

---

## 📊 BẢNG PHÂN TÍCH VÀ SO SÁNH MÃ NGUỒN THỰC TẾ

Dựa trên mã nguồn HTML/CSS do hai công cụ AI sinh ra, dưới đây là bảng đối chứng kỹ thuật chi tiết:

| Tiêu chí phân tích | Giải pháp của ChatGPT (`SolveX AI`) | Giải pháp của Gemini (`HW-Solver`) |
| :--- | :--- | :--- |
| **Cấu trúc HTML & Ngữ nghĩa (Semantic)** | **Cơ bản.** Sử dụng các thẻ ngữ nghĩa cơ bản tốt (`<header>`, `<section>`, `<footer>`). Layout text thuần túy, chưa tích hợp các bộ icon bổ trợ trực quan khiến giao diện hơi thô. | **Chuyên nghiệp & Thực tế.** Tích hợp sẵn thư viện icon `FontAwesome`. Cấu trúc phân lớp Class rõ ràng, khoa học (`.hero-content`, `.image-mockup`), giúp dễ quản lý và mở rộng. |
| **Quản lý mã nguồn CSS (Architecture)** | **Hard-coded (Thủ công).** Định nghĩa các thuộc tính màu sắc, font chữ trực tiếp tại từng class riêng lẻ. Khó thay đổi giao diện (Theme) toàn cục vì phải sửa tay nhiều nơi. | **Cấu trúc linh hoạt.** Sử dụng biến toàn cục ở khối `:root` (`--primary`, `--accent`, `--transition`). Giúp tùy biến hoặc thay đổi màu sắc toàn bộ hệ thống chỉ bằng một thao tác sửa biến. |
| **Bố cục giao diện (Layout)** | Kết hợp giữa **CSS Flexbox** (Navbar, Hero, Steps) và **CSS Grid** (Features). Phần chia cột cho các thẻ card tính năng dùng `grid-template-columns: repeat(3, 1fr)` rất chuẩn mực. | Sử dụng **CSS Flexbox** toàn diện cho tất cả các phân đoạn trên trang. Khoảng cách giữa các phần tử được phân bổ đồng đều, tự nhiên thông qua thuộc tính `gap`. |
| **Thẩm mỹ & Trải nghiệm (UI/UX)** | * Phong cách tối giản, sử dụng font hệ thống mặc định (`Arial`).<br>* Nút bấm có hiệu ứng dải màu (Gradient) khá nịnh mắt nhưng khoảng cách padding ở các khối chưa cân đối. | * Phong cách Hiện đại / SaaS. Font chữ (`Segoe UI`, hệ thống font Apple) mịn và chuyên nghiệp hơn.<br>* Navbar có thuộc tính `position: sticky` và hiệu ứng kính mờ `backdrop-filter: blur(10px)` khi cuộn trang rất cao cấp. |
| **Tư duy Responsive** | **Khá.** Sử dụng một điểm gãy duy nhất ở `@media(max-width: 768px)`. Khi co màn hình, Navbar và Hero tự xếp thành hàng dọc, Grid chuyển về dạng 1 cột đơn giản. | **Xuất sắc.** Phân tầng responsive qua 2 điểm gãy gập gàng (`992px` và `768px`). Chủ động ẩn thanh `nav-links` trên mobile hẹp để bảo toàn không gian hiển thị, chống vỡ khung. |

---

## 📌 NHẬN XÉT VÀ ĐÁNH GIÁ CHUNG CỦA HỌC VIÊN

1. **Về ChatGPT:**
   * *Ưu điểm:* Thích hợp cho việc khởi tạo dự án nhanh (Rapid Prototyping). Mã nguồn sinh ra rất ngắn gọn, cấu trúc HTML mạch lạc, dễ đọc và cực kỳ dễ hiểu đối với những người mới tiếp cận lập trình Web.
   * *Nhược điểm:* Thiết kế CSS còn ở mức cơ bản, thiếu các thuộc tính tương tác nâng cao thường dùng trong môi trường thực tế để tối ưu hóa trải nghiệm người dùng (Micro-interactions).

2. **Về Gemini:**
   * *Ưu điểm:* Tư duy code có tính hệ thống hướng sản phẩm thương mại rõ rệt. Cách tổ chức CSS sạch (Clean code), tận dụng tối đa sức mạnh của biến `:root` và các chuyển động mượt mà bằng `cubic-bezier`. Khả năng xử lý Responsive chia lớp rất thông minh.
   * *Nhược điểm:* Do mã nguồn sinh ra có cấu trúc lồng nhau khá sâu và nhiều class phức tạp, đòi hỏi học viên phải có nền tảng vững về Flexbox và hệ thống lưới thì mới có thể can thiệp chỉnh sửa thủ công một cách chuẩn xác.

## 🏁 KẾT LUẬN VÀ HƯỚNG SỬ DỤNG
Để tối ưu hóa mã nguồn cho bài nộp cuối cùng, em đã sử dụng bộ khung cấu trúc CSS hệ thống và giải pháp Responsive đa lớp của **Gemini** làm nền tảng chính, đồng thời tham khảo cách chia layout Grid gọn gàng ở phần Features của **ChatGPT** để tinh chỉnh mã nguồn đạt hiệu năng và độ thẩm mỹ cao nhất.