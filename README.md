# 📚 Library Management System (ASP.NET Core 8 + React.js)

Gelişmiş **Kütüphane Yönetim Sistemi**, .NET 8 tabanlı bir **RESTful Web API (Backend)** ve React.js tabanlı bir **Frontend** arayüzden oluşur.  
Proje, üyelik sistemi, kimlik doğrulama, kitap & yazar yönetimi, ödünç alma işlemleri ve istatistiksel analiz özelliklerini kapsar.

---

## 🚀 Teknolojiler

### 🔧 Backend (.NET 8 - Web API)
- ASP.NET Core 8.0  
- Entity Framework Core  
- SQL Server  
- JWT Authentication  
- AutoMapper  
- Repository & Service Pattern  
- Onion / Clean Architecture  

### 💻 Frontend (React.js)
- React 18 + Hooks  
- Axios (API iletişimi)  
- React Router  
- Modern UI (Material UI veya TailwindCSS desteği)  

---

## 🧩 Proje Çalıştırma

### 📍 Gereksinimler
| Katman | Gereken |
|--------|----------|
| Backend | .NET 8 SDK |
| Frontend | Node.js 18+ |

---

### ▶️ Backend Başlatma
```bash
cd Backend/LMS-Backend
dotnet restore
dotnet run

Backend varsayılan olarak http://localhost:5050 adresinde çalışır.

cd Frontend/LMS-FrontEnd
npm install
npm start


Frontend varsayılan olarak http://localhost:3000 adresinde çalışır.

## 🔐 **Kimlik Doğrulama (JWT)**

Kullanıcı girişi **AuthController** üzerinden yapılır.  
Backend, **JWT Token** üretir ve kullanıcı rolüne göre erişim sağlar (**Member**, **Librarian**, **Admin** vb).

### 🔸 **Login**

**POST** `/api/Auth/Login`

**Body örneği:**
```json
{
  "email": "user@example.com",
  "password": "123456"
}


{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "vQ0P6sBY+eGZxZbI...",
  "expires": "2025-10-30T15:10:00Z"
}

| Endpoint                           | Açıklama                                       |
| ---------------------------------- | ---------------------------------------------- |
| **GET /api/Search/Search**         | Gelişmiş arama (kitap, yazar, üye, ISBN bazlı) |
| **GET /api/Stat/GetDashboardData** | Dashboard verileri (istatistikler)             |


📊 Özellikler

Üye, Yazar, Kitap, Yayıncı yönetimi

Ödünç alma / iade takibi

Tür ve ISBN bazlı gelişmiş arama

Rol tabanlı kimlik doğrulama (JWT)

İstatistiksel dashboard (toplam kitap, aktif üyeler, geciken kitaplar vb.)

Modern React arayüzü (responsive tasarım, component tabanlı yapı)
