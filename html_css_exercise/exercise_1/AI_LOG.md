# PORTFOLIO CARD

* **Họ và tên:** Hang Nguyen Thi Bich
* **Mã số sinh viên:** 20261098M
* **Đề bài:** Xây dựng trang giới thiệu cá nhân (Portfolio Card)

---

## BẢNG THEO DÕI TƯƠNG TÁC AI

| Bước | Nội dung cần ghi lại |
| :--- | :--- |
| **Prompt ban đầu** | "Tạo một trang HTML+CSS giới thiệu cá nhân dạng card, có ảnh đại diện hình tròn, tên, chuyên ngành, danh sách 3 kỹ năng dạng badge, và 2 icon mạng xã hội. Dùng màu chủ đạo xanh navy." |
| **Kết quả nhận được** | AI khởi tạo một cấu trúc layout HTML tĩnh cơ bản với các thuộc tính văn bản giả định. Mã CSS đi kèm thiết lập màu nền `body` dạng phẳng màu xám nhạt (`#f0f2f5`), card đổ bóng nhẹ thông thường và các liên kết mạng xã hội để trống dạng `href="#"`. |
| **Vấn đề phát sinh** | 1. Giao diện phong cách doanh nghiệp truyền thống nhìn khá đơn điệu, chưa thể hiện được cá tính công nghệ cao và định hướng chuyên sâu về hệ thống dữ liệu.<br>2. Đường dẫn hình ảnh và các liên kết mạng xã hội do AI tạo ra đều là dữ liệu mẫu giả định, chưa thể hiển thị chính xác trên trình duyệt. |
| **Prompt tinh chỉnh** | "Hãy chuyển đổi toàn bộ giao diện sang ngôn ngữ thiết kế tối (Dark-theme Cyber Tech). Áp dụng phong cách Glassmorphism (kính mờ) cho card chính, tạo hiệu ứng dải màu phát sáng (Neon Glow Gradient) màu Cyan và Purple ở phía sau. Cập nhật nội dung text theo CV: Tên Hang Nguyen Thi Bich, tốt nghiệp UET. Sửa đổi 3 badge kỹ năng thành: 'Python', 'Physical ai' và 'Reinforcement Learning / Robotics'. Thêm phần hộp thông tin tóm tắt kinh nghiệm làm việc tại Teko Việt Nam và phòng nghiên cứu OrLab." |
| **Thay đổi thủ công** | 1. **Sửa lại đường dẫn ảnh đại diện:** Sửa thuộc tính từ link URL giả định sang đường dẫn tương đối `./avatar.jpg` vì file ảnh `avatar.jpg` được lưu trữ cục bộ ngay trong cùng thư mục `exercise_1` với file `index.html`. Việc này giúp tối ưu hóa việc tải dữ liệu ngoại tuyến và tránh lỗi chết link.<br>2. **Cập nhật liên kết thực tế:** Tự điền thủ công link GitHub (`https://github.com/HangBich`) và liên kết email cá nhân vào các thẻ `href`.<br>3. **Tối ưu trải nghiệm chuyển trang:** Chủ động bổ sung thuộc tính `target="_blank"` vào tất cả các liên kết icon mạng xã hội để khi người dùng click vào sẽ tự động mở tab mới, giữ nguyên trang Portfolio hiện tại. |

---

## ĐÁNH GIÁ KẾT QUẢ
* **Mức độ hoàn thiện:** Trang web hiển thị đúng bố cục cấu trúc card theo đúng thông tin trích xuất từ CV. Giao diện mang đậm tính công nghệ nhờ các hiệu ứng kính mờ và đổ bóng neon phản hồi lập tức khi hover chuột.
* **Tính Responsive:** Đã kiểm tra giả lập trên môi trường nhà phát triển (Inspect Element), hệ thống lưới CSS co giãn linh hoạt, tự động hạ size chữ và padding trên các thiết bị di động có màn hình hẹp dưới 400px, đảm bảo không xảy ra hiện tượng vỡ giao diện hay tràn viền.
