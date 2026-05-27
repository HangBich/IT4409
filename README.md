# IT4409 - Công nghệ Web và dịch vụ trực tuyến

https://github.com/HangBich/IT4409

Kho lưu trữ toàn bộ các bài tập thực hành và dự án thành phần của môn học **IT4409 - Công nghệ Web**, Học kỳ 20252, Trường Công nghệ Thông tin và Truyền thông (SOICT) - HUST.

* **Học viên:** Hang Nguyen Thi Bich  
* **Chuyên ngành:** Kỹ thuật máy tính 
* **Môi trường phát triển:** Visual Studio Code, Git, Cấu hình kiểm thử Responsive trên Google Chrome Developer Tools.

---

## 📂 Cấu trúc Thư mục Dự án (Project Architecture)

Dự án được tổ chức phân lớp rõ ràng theo từng bài tập thực hành (Exercises) và công cụ đối chứng kết quả tương tác AI:

```text
IT4409/
├── .gitignore               # Cấu hình chặn đẩy các file môi trường ảo (.venv) lên Git
├── html_css_exercise/       # Thư mục chính chứa chuỗi bài tập HTML & CSS
│   ├── exercise_1/          # BÀI TẬP 1: Xây dựng Portfolio Card Cá nhân
│   │   ├── result/          # Thư mục lưu trữ ảnh minh họa kết quả
│   │   │   └── prompt1.png
│   │   ├── index.html       # Mã nguồn cấu trúc giao diện Card (Định hướng Robotics/Backend)
│   │   ├── style.css        # Mã nguồn CSS phong cách Cyber Tech / Glassmorphism
│   │   ├── avatar.jpg       # Ảnh đại diện cá nhân cục bộ (Local Asset)
│   │   └── AI_LOG.md        # Nhật ký Vibe coding ghi lại các bước Prompt tinh chỉnh
│   │
│   └── exercise_2/          # BÀI TẬP 2: Xây dựng Landing Page Ứng dụng "HW-Solver"
│       ├── chatGPT/         # Phiên bản tạo bởi ChatGPT (GPT-4o)
│       │   ├── index.html
│       │   ├── style.css
│       │   └── AI_LOG.md
│       ├── gemini/          # Phiên bản tạo bởi Gemini (Advanced)
│       │   ├── index.html
│       │   ├── style.css
│       │   ├── result/      # Ảnh chụp Full-page màn hình kết quả
│       │   └── AI_LOG.md
│       └── COMPARE.md       # Báo cáo phân tích và so sánh đối chứng kỹ thuật giữa hai AI