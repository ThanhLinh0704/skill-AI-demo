# 🤖 Skill AI Demo — Spring Boot

Dự án minh họa cách sử dụng hệ thống **Skill AI** để hướng dẫn AI viết code Spring Boot theo đúng chuẩn, nhất quán và có thể kiểm soát được.

---

## 📌 Mục lục

- [Skill AI là gì?](#-skill-ai-là-gì)
- [Cấu trúc thư mục Skill](#-cấu-trúc-thư-mục-skill)
- [Cách Skill AI hoạt động](#-cách-skill-ai-hoạt-động)
- [Danh sách Skills](#-danh-sách-skills)
- [Cách viết một Skill mới](#-cách-viết-một-skill-mới)
- [Ví dụ thực tế](#-ví-dụ-thực-tế)
- [Chạy dự án](#-chạy-dự-án)

---

## 🧠 Skill AI là gì?

**Skill AI** là hệ thống file hướng dẫn giúp AI (ví dụ: Antigravity, Copilot, Cursor...) hiểu được **quy tắc riêng của dự án** và áp dụng chúng mỗi khi sinh code.

Thay vì phải nhắc đi nhắc lại kiểu như:
> *"nhớ dùng port 3307 nha"*, *"controller không được có business logic nha"*...

→ Bạn chỉ cần viết một lần vào file Skill, AI sẽ tự đọc và tuân theo **mọi lần**.

---

## 📁 Cấu trúc thư mục Skill

```
skill-AI-demo/
├── AGENTS.md                   ← Quy tắc điều phối AI (bắt buộc đọc trước)
└── .skills/
    └── spring/
        ├── _INDEX.md           ← Bảng tra cứu skill theo từ khóa
        ├── project/
        │   └── SKILL.md        ← Skill cấu trúc project
        ├── crud/
        │   └── SKILL.md        ← Skill CRUD chuẩn
        ├── validation/
        │   └── SKILL.md        ← Skill validation
        ├── exception/
        │   └── SKILL.md        ← Skill xử lý ngoại lệ
        ├── database/
        │   └── SKILL.md        ← Skill kết nối MySQL
        ├── swagger/
        │   └── SKILL.md        ← Skill Swagger / OpenAPI
        └── security/
            └── SKILL.md        ← Skill bảo mật
```

---

## ⚙️ Cách Skill AI hoạt động

```
Bạn gõ yêu cầu
     │
     ▼
AI đọc AGENTS.md
     │
     ▼
AI đọc .skills/spring/_INDEX.md
     │  (so khớp từ khóa trong yêu cầu)
     ▼
AI load tất cả SKILL.md phù hợp
     │
     ▼
AI áp dụng STRICT rules khi viết code
```

### Bảng tra cứu từ khóa (`_INDEX.md`)

| Từ khóa trong yêu cầu | Skill được load |
|---|---|
| `project`, `spring boot` | `spring-project` |
| `api`, `crud` | `spring-crud` |
| `validation`, `validate` | `spring-validation` |
| `exception`, `error` | `spring-exception` |
| `mysql`, `database` | `spring-database` |
| `swagger`, `openapi` | `spring-swagger` |
| `login`, `security` | `spring-security` |

> 💡 Nếu yêu cầu khớp **nhiều từ khóa**, AI sẽ load **tất cả** skills liên quan.

---

## 📚 Danh sách Skills

### 1. `spring-project` — Cấu trúc dự án
**Kích hoạt khi:** yêu cầu chứa `project`, `spring boot`

**Quy tắc áp dụng:**
- Dùng Maven structure
- Bắt buộc có `pom.xml` với các dependency: `web`, `data-jpa`, `mysql-connector-j`
- Bắt buộc có `application.properties` với database config

---

### 2. `spring-crud` — CRUD API
**Kích hoạt khi:** yêu cầu chứa `api`, `crud`

**Quy tắc áp dụng:**
- Entity phải có `@Entity`
- Repository dùng `JpaRepository`
- Service dùng `@Service`
- Controller dùng `@RestController`
- ❌ Không có business logic trong Controller
- ✅ Luôn dùng constructor injection

---

### 3. `spring-validation` — Validation
**Kích hoạt khi:** yêu cầu chứa `validation`, `validate`

**Quy tắc áp dụng:**
- Controller phải dùng `@Valid` trên request body
- Tất cả request DTO phải có annotation validation:
  - `@NotBlank` — không được để trống chuỗi
  - `@NotNull` — không được null
  - `@Size` — giới hạn độ dài

---

### 4. `spring-exception` — Exception Handling
**Kích hoạt khi:** yêu cầu chứa `exception`, `error`

**Quy tắc áp dụng:**
- Tạo `GlobalExceptionHandler` với `@ControllerAdvice`
- Response lỗi phải theo cấu trúc chuẩn:
```json
{
  "message": "Product not found with id: 99",
  "status": 404,
  "timestamp": "2026-04-18T22:00:00"
}
```
- ❌ Không bao giờ trả về raw exception stack trace

---

### 5. `spring-database` — Kết nối MySQL
**Kích hoạt khi:** yêu cầu chứa `mysql`, `database`

**Quy tắc áp dụng:**
- Dùng MySQL, **bắt buộc port 3307**
- Bắt buộc có cấu hình JPA (`ddl-auto`, `show-sql`)

```properties
spring.datasource.url=jdbc:mysql://localhost:3307/clean-architecture
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### 6. `spring-swagger` — Swagger / OpenAPI
**Kích hoạt khi:** yêu cầu chứa `swagger`, `openapi`, `api docs`

**Quy tắc áp dụng:**
- Thêm dependency `springdoc-openapi-starter-webmvc-ui:2.5.0`
- Controller phải có `@Tag`
- Mỗi endpoint phải có `@Operation`
- Swagger UI truy cập tại: `http://localhost:8080/swagger-ui.html`

---

### 7. `spring-security` — Bảo mật
**Kích hoạt khi:** yêu cầu chứa `login`, `security`

**Quy tắc áp dụng:**
- Validate username/password
- Hash password bằng BCrypt
- ❌ Tuyệt đối không lưu mật khẩu dạng plain text

---

## ✍️ Cách viết một Skill mới

Tạo thư mục và file theo cấu trúc:

```
.skills/spring/<tên-skill>/SKILL.md
```

**Template:**

```markdown
# Skill: <Tên skill>

## Rules
- Quy tắc 1
- Quy tắc 2

## Config / Example
(Code mẫu nếu có)

## STRICT
- Điều bắt buộc tuyệt đối 1
- Điều bắt buộc tuyệt đối 2
```

Sau đó **đăng ký từ khóa** trong `_INDEX.md`:

```markdown
# Tên nhóm
<từ-khóa> → <tên-skill>
```

> ✅ Vậy là xong! AI sẽ tự động đọc skill mới này khi gặp từ khóa phù hợp.

---

## 💡 Ví dụ thực tế

### Yêu cầu:
> *"Create Product API with validation, exception handling and swagger"*

### AI sẽ làm:
1. Đọc `AGENTS.md` → biết phải đọc `_INDEX.md`
2. Đọc `_INDEX.md` → khớp từ khóa:
   - `api` → load `spring-crud`
   - `validation` → load `spring-validation`
   - `exception` → load `spring-exception`
   - `swagger` → load `spring-swagger`
3. Áp dụng tất cả rules → sinh code đúng chuẩn:
   - `@Valid` trên request body ✅
   - `@NotBlank`, `@Size` trên DTO ✅
   - `GlobalExceptionHandler` với JSON chuẩn ✅
   - `@Tag`, `@Operation` trên controller ✅
   - Constructor injection ✅
   - Không có business logic trong controller ✅

---

## 🚀 Chạy dự án

### Yêu cầu
- Java 17+
- Maven
- MySQL (chạy trên port **3307**)

### Tạo database

```sql
CREATE DATABASE `clean-architecture`;
```

### Cấu hình `application.properties`

```properties
server.port=8080
spring.datasource.url=jdbc:mysql://localhost:3307/clean-architecture
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Chạy ứng dụng

```bash
mvn spring-boot:run
```

### Truy cập

| URL | Mô tả |
|---|---|
| `http://localhost:8080/swagger-ui.html` | Swagger UI — thử API trực tiếp |
| `http://localhost:8080/v3/api-docs` | OpenAPI JSON spec |
| `http://localhost:8080/api/products` | Product API |

---

## 📋 API Endpoints

| Method | Endpoint | Mô tả |
|---|---|---|
| `POST` | `/api/products` | Tạo sản phẩm mới |
| `GET` | `/api/products` | Lấy tất cả sản phẩm |
| `GET` | `/api/products/{id}` | Lấy sản phẩm theo ID |
| `PUT` | `/api/products/{id}` | Cập nhật sản phẩm |
| `DELETE` | `/api/products/{id}` | Xóa sản phẩm |

### Ví dụ request (POST /api/products)

```json
{
  "name": "Laptop Dell XPS 15",
  "description": "Laptop cao cấp cho lập trình viên",
  "price": 35000000,
  "stock": 10
}
```

### Ví dụ response lỗi validation

```json
{
  "message": "Name must not be blank, Price must be a positive value",
  "status": 400,
  "timestamp": "2026-04-18T23:00:00"
}
```

---

*Được tạo và quản lý bằng hệ thống Skill AI — mọi thay đổi về quy tắc chỉ cần sửa file SKILL.md tương ứng.*
