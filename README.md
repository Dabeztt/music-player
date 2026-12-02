# Datmusik — Music Player

Ứng dụng nghe nhạc trực tuyến full-stack (đang trong quá trình phát triển) xây dựng bằng React, TypeScript, Express và MongoDB.

## Công nghệ sử dụng

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, shadcn/ui (Radix UI), Zustand, React Router, Axios, Clerk Auth
- **Backend:** Node.js, Express 5, MongoDB (Mongoose), Clerk Express, Cloudinary, express-fileupload, Socket.IO

## Cấu trúc thư mục

```text
music-player/
├── backend/                # Express API server
│   ├── src/
│   │   ├── controller/     # Xử lý logic nghiệp vụ
│   │   ├── lib/            # Cấu hình DB & Cloudinary
│   │   ├── middleware/     # Xác thực & phân quyền Admin
│   │   ├── models/         # Mongoose schemas (User, Song, Album, Message)
│   │   ├── routes/         # REST API routes
│   │   ├── seeds/          # Script khởi tạo dữ liệu mẫu
│   │   └── index.js        # Entry point
│   └── .env.example
├── frontend/               # React + Vite client
│   ├── src/
│   │   ├── components/     # UI components
│   │   ├── layout/         # MainLayout, LeftSidebar
│   │   ├── lib/            # Axios instance & utils
│   │   ├── page/           # Home, Chat, AuthCallback
│   │   ├── providers/      # AuthProvider
│   │   ├── stores/         # Zustand stores
│   │   └── types/          # TypeScript interfaces
│   └── .env.example
├── .gitignore
└── README.md
```

## Yêu cầu môi trường

- Node.js >= 18
- Tài khoản [MongoDB Atlas](https://www.mongodb.com/atlas) (hoặc MongoDB local)
- Tài khoản [Clerk](https://clerk.com/) cho xác thực người dùng
- Tài khoản [Cloudinary](https://cloudinary.com/) để lưu trữ file nhạc và ảnh bìa

## Cài đặt & chạy dự án

### 1. Clone repository

```bash
git clone https://github.com/Dabeztt/music-player.git
cd music-player
```

### 2. Cấu hình Backend

```bash
cd backend
npm install
cp .env.example .env
```

Mở file `backend/.env` và điền đầy đủ thông tin MongoDB, Cloudinary, Clerk và `ADMIN_EMAIL`.

Chạy server ở chế độ phát triển:

```bash
npm run dev
```

*(Tùy chọn)* Seed dữ liệu mẫu:

```bash
npm run seed:songs
npm run seed:albums
```

### 3. Cấu hình Frontend

Mở terminal mới tại thư mục gốc:

```bash
cd frontend
npm install
cp .env.example .env
```

Mở file `frontend/.env` và điền `VITE_CLERK_PUBLISHABLE_KEY`.

Chạy ứng dụng:

```bash
npm run dev
```

Frontend mặc định chạy tại `http://localhost:3000` và gọi API tới `http://localhost:5000/api`.

## API Endpoints chính

| Nhóm | Prefix | Quyền truy cập |
| --- | --- | --- |
| Auth | `/api/auth` | Public |
| Songs | `/api/songs` | Public (featured/made4u/trending), Admin (`/`) |
| Albums | `/api/albums` | Public |
| Users & Messages | `/api/users` | Authenticated |
| Admin (Songs/Albums) | `/api/admin` | Admin |
| Stats | `/api/stats` | Admin |
