<div align="center">
  
# 📝 Blog API - NestJS + TypeScript

<p align="center">
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

<p align="center">
  REST API sederhana untuk manajemen blog dengan fitur authentication menggunakan JWT
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue.svg" alt="Version" />
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License" />
  <img src="https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg" alt="Node" />
</p>

</div>

---

## ✨ Fitur

<table>
<tr>
<td>

- ✅ **CRUD Users & Posts** - One-to-Many Relationship
- ✅ **JWT Authentication** - Register & Login
- ✅ **Protected Routes** - dengan Guards
- ✅ **MySQL Database** - dengan TypeORM

</td>
<td>

- ✅ **E2E Testing** - untuk Authentication
- ✅ **Validation** - dengan class-validator
- ✅ **Password Hashing** - dengan bcrypt
- ✅ **TypeScript** - Type-safe code

</td>
</tr>
</table>

---

## 🏗️ Architecture Pattern

### **Modular Pattern (Domain-Driven Modules)**

Project ini menggunakan **Modular Pattern** yang merupakan best practice dari NestJS dengan pendekatan domain-driven design.

<details>
<summary><b>📖 Alasan Pemilihan Pattern</b></summary>

<br>

#### 1️⃣ Separation of Concerns
- Setiap module memiliki tanggung jawab yang jelas
- Auth module menangani authentication
- Users module menangani user management
- Posts module menangani post management

#### 2️⃣ Scalability
- Mudah menambahkan module baru tanpa mengubah yang existing
- Setiap module bisa dikembangkan secara independen
- Cocok untuk tim yang bekerja parallel

#### 3️⃣ Maintainability
- Code lebih terorganisir dan mudah dipahami
- Debugging lebih mudah karena scope yang jelas
- Testing lebih fokus per module

#### 4️⃣ Reusability
- Module bisa di-import dan digunakan kembali
- Service bisa di-share antar module dengan proper import

#### 5️⃣ NestJS Best Practice
- Mengikuti official NestJS documentation
- Memanfaatkan dependency injection dengan optimal
- Konsisten dengan ecosystem NestJS

</details>

---

## 📁 Struktur Project

```
blog-api/
├── 📂 src/
│   ├── 🔐 auth/
│   │   ├── dto/
│   │   │   ├── login.dto.ts
│   │   │   └── register.dto.ts
│   │   ├── guards/
│   │   │   └── jwt-auth.guard.ts
│   │   ├── strategies/
│   │   │   └── jwt.strategy.ts
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   └── auth.module.ts
│   ├── 👥 users/
│   │   ├── dto/
│   │   │   ├── create-user.dto.ts
│   │   │   └── update-user.dto.ts
│   │   ├── entities/
│   │   │   └── user.entity.ts
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   └── users.module.ts
│   ├── 📝 posts/
│   │   ├── dto/
│   │   │   ├── create-post.dto.ts
│   │   │   └── update-post.dto.ts
│   │   ├── entities/
│   │   │   └── post.entity.ts
│   │   ├── posts.controller.ts
│   │   ├── posts.service.ts
│   │   └── posts.module.ts
│   ├── ⚙️ config/
│   │   └── database.config.ts
│   ├── app.module.ts
│   └── main.ts
├── 🧪 test/
│   └── auth.e2e-spec.ts
├── .env.example
├── package.json
└── README.md
```

---

## 🚀 Installation

### Prerequisites

```bash
📌 Node.js (v18 atau lebih tinggi)
📌 MySQL (v8 atau lebih tinggi)
📌 npm atau yarn
```

### Setup

**1️⃣ Clone repository**

```bash
git clone <repository-url>
cd blog-api
```

**2️⃣ Install dependencies**

```bash
npm install
```

**3️⃣ Setup database MySQL**

```sql
CREATE DATABASE blog_db;
```

**4️⃣ Configure environment variables**

```bash
cp .env.example .env
```

Edit file `.env`:

```env
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=root
DATABASE_PASSWORD=your_password
DATABASE_NAME=blog_db

JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRES_IN=1d
```

**5️⃣ Run migration (auto sync enabled)**

```bash
npm run start:dev
```

---

## 🧪 Testing

### E2E Testing

```bash
# Run e2e tests
npm run test:e2e

# Run specific test file
npm run test:e2e -- auth.e2e-spec.ts
```

### Unit Testing

```bash
npm run test
```

---

## 📡 API Endpoints

### 🔓 Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/auth/register` | Register user baru |
| `POST` | `/auth/login` | Login dan dapatkan JWT token |

### 👥 Users (Protected 🔒)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/users` | Get all users |
| `GET` | `/users/:id` | Get user by ID |
| `PATCH` | `/users/:id` | Update user |
| `DELETE` | `/users/:id` | Delete user |

### 📝 Posts (Protected 🔒)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/posts` | Create new post |
| `GET` | `/posts` | Get all posts |
| `GET` | `/posts/:id` | Get post by ID |
| `PATCH` | `/posts/:id` | Update post |
| `DELETE` | `/posts/:id` | Delete post |
| `GET` | `/posts/user/:userId` | Get posts by user |

---

## 📖 API Usage Examples

<details>
<summary><b>1️⃣ Register User</b></summary>

```bash
POST http://localhost:3000/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "name": "John Doe"
}
```

**Response:**
```json
{
  "id": 1,
  "email": "user@example.com",
  "name": "John Doe",
  "created_at": "2025-10-31T10:00:00.000Z"
}
```

</details>

<details>
<summary><b>2️⃣ Login</b></summary>

```bash
POST http://localhost:3000/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

</details>

<details>
<summary><b>3️⃣ Create Post (Protected)</b></summary>

```bash
POST http://localhost:3000/posts
Authorization: Bearer {your_access_token}
Content-Type: application/json

{
  "title": "My First Post",
  "content": "This is the content of my first post"
}
```

**Response:**
```json
{
  "id": 1,
  "title": "My First Post",
  "content": "This is the content of my first post",
  "userId": 1,
  "created_at": "2025-10-31T10:00:00.000Z"
}
```

</details>

---

## 🔐 Authentication Flow

```mermaid
graph LR
    A[User Register] --> B[Password Hashed]
    B --> C[User Saved]
    C --> D[User Login]
    D --> E[Credentials Validated]
    E --> F[JWT Token Generated]
    F --> G[Token Sent to Client]
    G --> H[Client Stores Token]
    H --> I[Access Protected Routes]
    I --> J[Send Token in Header]
    J --> K[Server Validates Token]
    K --> L[Access Granted]
```

**Step by Step:**

1. 🔹 User register dengan email, password, dan name
2. 🔹 Password di-hash menggunakan bcrypt
3. 🔹 User login dengan email dan password
4. 🔹 Server validate credentials dan return JWT token
5. 🔹 Client menyimpan token
6. 🔹 Untuk akses protected routes, client kirim token di header:
   ```
   Authorization: Bearer {token}
   ```
7. 🔹 Server validate token menggunakan JWT Guard
8. 🔹 Jika valid, request diteruskan ke controller

---

## 🗄️ Database Schema

### Users Table

```sql
+------------+-------------+------+-----+-------------------+----------------+
| Field      | Type        | Null | Key | Default           | Extra          |
+------------+-------------+------+-----+-------------------+----------------+
| id         | int         | NO   | PRI | NULL              | auto_increment |
| email      | varchar(255)| NO   | UNI | NULL              |                |
| password   | varchar(255)| NO   |     | NULL              |                |
| name       | varchar(255)| NO   |     | NULL              |                |
| created_at | datetime    | NO   |     | CURRENT_TIMESTAMP |                |
| updated_at | datetime    | NO   |     | CURRENT_TIMESTAMP |                |
+------------+-------------+------+-----+-------------------+----------------+
```

### Posts Table

```sql
+------------+-------------+------+-----+-------------------+----------------+
| Field      | Type        | Null | Key | Default           | Extra          |
+------------+-------------+------+-----+-------------------+----------------+
| id         | int         | NO   | PRI | NULL              | auto_increment |
| title      | varchar(255)| NO   |     | NULL              |                |
| content    | text        | NO   |     | NULL              |                |
| userId     | int         | NO   | MUL | NULL              |                |
| created_at | datetime    | NO   |     | CURRENT_TIMESTAMP |                |
| updated_at | datetime    | NO   |     | CURRENT_TIMESTAMP |                |
+------------+-------------+------+-----+-------------------+----------------+
```

**Relationship:** `One User` ↔️ `Many Posts` (One-to-Many)

---

## 🛠️ Tech Stack

<div align="center">

| Technology | Version | Purpose |
|------------|---------|---------|
| ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white) | 10.x | Framework |
| ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) | 5.x | Language |
| ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) | 8.x | Database |
| ![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=flat&logo=typeorm&logoColor=white) | 0.3.x | ORM |
| ![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white) | 10.x | Auth |
| ![Jest](https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white) | Latest | Testing |

</div>

---

## 🚦 Running the Application

```bash
# Development mode
npm run start:dev

# Production build
npm run build

# Production mode
npm run start:prod
```

🌐 Server akan berjalan di `http://localhost:3000`

---

## 📚 Additional Resources

<div align="center">

[![NestJS Docs](https://img.shields.io/badge/NestJS-Documentation-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://docs.nestjs.com/)
[![TypeORM Docs](https://img.shields.io/badge/TypeORM-Documentation-FE0803?style=for-the-badge&logo=typeorm&logoColor=white)](https://typeorm.io/)
[![JWT Docs](https://img.shields.io/badge/JWT-Documentation-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

</div>

---

## 👨‍💻 Author

<div align="center">

Dibuat dengan ❤️ menggunakan NestJS

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com)

</div>

---

## 📄 License

<div align="center">

MIT License - feel free to use this project for learning purposes

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

---

<div align="center">

### ⭐ Don't forget to star this repository if you find it helpful!

**Made with ❤️ by [Your Name]**

</div>