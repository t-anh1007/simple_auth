# Simple Authentication Demo

Dự án này demo hai phương pháp xác thực khác nhau trong Node.js/Express:
- **Basic Authentication** (HTTP Basic Auth)
- **Cookie-based Authentication** (Session với MongoDB)

## 🚀 Cài đặt và Chạy

### 1. Cài đặt dependencies
```bash
npm install
```

### 2. Khởi động MongoDB
Đảm bảo MongoDB đang chạy trên `mongodb://127.0.0.1:27017`

### 3. Chạy các server

#### Basic Authentication Server (Port 3000)
```bash
node basic_auth.js
```

#### Cookie Authentication Server (Port 3001)
```bash
node cookie_auth.js
```

## 📋 Hướng dẫn Test với Postman

### 🔐 Basic Authentication (Port 3000)

#### Tài khoản demo:
- **Username**: `admin`
- **Password**: `12345`

#### Test Cases:

1. **GET Public Route (Không cần xác thực)**
   - **URL**: `http://localhost:3000/`
   - **Method**: GET
   - **Expected**: "Welcome! Visit first public resource."
[Demo](./public/results/login.png)
2. **GET Public Route 2 (Không cần xác thực)**
   - **URL**: `http://localhost:3000/public`
   - **Method**: GET
   - **Expected**: "Welcome! Visit second public resource."
[Demo](./public/results/login_public.png)
3. **GET Secure Route (Cần xác thức)**
   - **URL**: `http://localhost:3000/secure`
   - **Method**: GET
   - **Authorization**: 
     - Type: Basic Auth
     - Username: `admin`
     - Password: `12345`
   - **Expected**: "You have accessed a protected resource 🎉"
[Demo](./public/results/secure.png)

4. **GET Secure Route (Không có xác thực)**
   - **URL**: `http://localhost:3000/secure`
   - **Method**: GET
   - **Authorization**: None
   - **Expected**: 401 "Authentication required."

---

### 🍪 Cookie Authentication (Port 3001)

#### Tài khoản demo:
- **Username**: `admin`
- **Password**: `12345`
- **Role**: `adsys`

#### Test Cases:

1. **POST Login**
   - **URL**: `http://localhost:3001/login`
   - **Method**: POST
   - **Headers**: `Content-Type: application/json`
   - **Body** (raw JSON):
     ```json
     {
       "username": "admin",
       "password": "12345"
     }
     ```
   - **Expected**: "Logged in!" + Cookie được set
[Demo](./public/results/login_cookie.png)
2. **GET Profile (Sau khi login)**
   - **URL**: `http://localhost:3001/profile`
   - **Method**: GET
   - **Cookies**: Sử dụng cookie từ response login
   - **Expected**: "Welcome user 1, your cookie is valid."
[Demo](./public/results/profile.png)

3. **GET Profile (Chưa login)**
   - **URL**: `http://localhost:3001/profile`
   - **Method**: GET
   - **Cookies**: None
   - **Expected**: 401 "No cookie found"

4. **POST Logout**
   - **URL**: `http://localhost:3001/logout`
   - **Method**: POST
   - **Cookies**: Sử dụng cookie hiện tại
   - **Expected**: "Logged out." + Cookie bị xóa
[Demo](./public/results/logout.png)

5. **GET Profile (Sau logout)**
   - **URL**: `http://localhost:3001/profile`
   - **Method**: GET
   - **Expected**: 401 "Invalid or expired cookie"

## 🛠️ Chi tiết kỹ thuật

### Basic Authentication
- Sử dụng HTTP Basic Auth header
- Credentials được mã hóa base64
- Mỗi request cần gửi kèm authentication header
- Không lưu trữ session

### Cookie Authentication
- Sử dụng MongoDB để lưu session
- Cookie token được tạo bằng `crypto.randomUUID()`
- Cookie tự động expire sau 5 phút
- HttpOnly cookie để bảo mật
- Session được lưu trong database với TTL

## 📁 Cấu trúc Project

```
simple_auth/
├── basic_auth.js          # Basic Authentication server
├── cookie_auth.js         # Cookie Authentication server
├── package.json          # Dependencies
├── public/
│   └── results/
│       └── login.png     # Demo screenshot
└── README.md            # Hướng dẫn này
```

## 🔧 Cấu hình

### MongoDB
- Database: `cookieApp`
- Collection: `cookies`
- Connection: `mongodb://127.0.0.1:27017/cookieApp`
- TTL: 5 phút (300 giây)

### Ports
- Basic Auth Server: `3000`
- Cookie Auth Server: `3001`

## ⚠️ Lưu ý

1. **Basic Auth**: Credentials được gửi với mỗi request, không phù hợp cho production
2. **Cookie Auth**: Cần HTTPS trong production, sử dụng secure cookies
3. **Demo Purpose**: Passwords được hardcode, trong thực tế cần hash/encrypt
4. **Session Expiry**: Cookie session tự động hết hạn sau 5 phút
5. **CORS**: Cần cấu hình CORS nếu frontend và backend khác domain

## 🚨 Security Notes

- Đây chỉ là demo, không dùng cho production
- Passwords cần được hash (bcrypt)
- Sử dụng HTTPS cho production
- Implement rate limiting cho login attempts
- Validate và sanitize input data
- Sử dụng environment variables cho sensitive data