# 🚀 Docker Compose Project  
## React + NodeJS + MySQL 8 + Apache

---

## 📌 Giới thiệu
Đây là project triển khai môi trường ứng dụng web sử dụng **Docker Compose**, bao gồm:

- **Frontend**: React
- **Backend**: NodeJS (Express)
- **Database**: MySQL 8
- **Web Server / Reverse Proxy**: Apache

Mục tiêu:
- Tạo môi trường **đồng nhất cho toàn bộ thành viên**
- Chạy được project **không phụ thuộc hệ điều hành**
- Phù hợp cho **học tập, đồ án môn học**

---

## 🧱 Kiến trúc hệ thống
Browser
│
▼
Apache (Port 80)
├── / → Frontend (React :3000)
└── /api → Backend (NodeJS :5000)
│▼
MySQL 8
## 🛠 Yêu cầu hệ thống

Chỉ cần cài **DUY NHẤT**:

- Docker Desktop  
- Git  

❌ **Không cần cài** NodeJS, MySQL, Apache

---