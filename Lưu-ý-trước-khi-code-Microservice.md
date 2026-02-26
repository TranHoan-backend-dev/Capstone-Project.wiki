# **I. Lưu ý trước khi code**

1. Các services sau sẽ được triển khai:

- Auth service: Quản lý nghiệp vụ phân quyền, xác thực
- Notification service: Bộ điều phối thông báo hệ thống
- Customer Service: Quản lý thông tin khách hàng
- Email Service: Module gửi mail. Chạy bằng lệnh nx run email-service:serve
- Construction Service: Quản lý tài liệu công trình nước sạch
- Organization Service: Quản lý nhân viên hệ thống
- Infrastructure Service: Quản lý vật tư công trình nước sạch

2. Cổng của các component:
- Eureka: 9000, 9001, 9002
- API gateway: 8000
- Keycloak: 8080
- Next.js: 3000
- Auth: 9003
- Construction: 9004
- Customer: 9005
- Device: 9006
- Notification: 9007
- Organization: 9008
- Image: 9009 (Xử lý việc upload ảnh lên GCS)

3. Khi đi qua api gateway, tiền tố /api/v1 của các service được thay thế bằng tiền tố như sau:
- Auth: /auth
- Construction: /construction
- Customer: /customer
- Device: /d
- Notification: /n
- Organization: /org

# **II. Cách Tạo Multi-Module Gradle**

## **1. Tạo service con**

Đối với spring boot thì chạy lệnh sau:

```bash
nx generate @nxrocks/nx-spring-boot:project tên_service
```

---

## **2. Kiểm tra các file sau khi tạo project**

Các file cần kiểm tra:
- apps/settings.gradle
- &lt;tên service vừa tạo&gt;/project.json

Kiểm tra 2 trường sau, chúng phải trùng khớp tên với nhau thì mới build được:

apps/settings.gradle:

```bash
include 'tên service'
```

&lt;tên service vừa tạo&gt;/project.json

```json
{
  "name": "tên service"
}
```

Thêm đoạn code sau vào project.json của service:

```json
"targets": {
    "run": {
      "executor": "@nxrocks/nx-spring-boot:run"
    },
    "build": {
      "executor": "@nxrocks/nx-spring-boot:build"
    },
    "typecheck": {
      "executor": "nx:noop"
    },
    "lint": {
      "executor": "nx:noop"
    },
    "test": {
      "executor": "nx:run-commands",
      "options": {
        "command": "./gradlew test",
        "cwd": "/apps/tên_service"
      }
    }
  }
```

---

## **3. Cách build và chạy dự án**

**Dùng lệnh sau để build:**

```bash
nx build tên_service
```

hoặc đối với spring boot:

```bash
nx run tên_service:build
```

**Chạy dự án:**

```bash
nx run tên_service:run
```

hoặc

```bash
// phải cd về thư mục chứa gradlew trước
.\gradlew tên_service:bootRun
```

---

## **4. Cách thêm plugin mới cho nx**

Dùng lệnh sau:

```bash
nx add @tên_plugin
```

Tên plugin là gì thì có thể lên trang sau để tra cứu <https://nx.dev/docs/plugin-registry#_top>

# III. Design Pattern

Hiện tại service đang được áp dụng 2 **Design Pattern** chính:
- Layer Pattern
- Clean Architecture

## 1. Layer Pattern (Layer Architecture)
Kiến trúc này sẽ chia source code thành các package chính:
- Controller: Đảm nhận việc điều phối logic nghiệp vụ
- DTO: định nghĩa các request, response, nhằm giấu đi thiết kế entity và giao tiếp giữa API và hệ thống bên ngoài
- Repository: Các class truy vấn DB
- Service: Các class chứa logic nghiệp vụ chính
- Model: Chứa các entity ánh xạ dữ liệu tới DB

Kiến trúc này áp dụng nếu như nghiệp vụ của service không quá phức tạp, ít workflow

## 2. Clean Architecture
Dự án áp dụng **Clean Architecture** với định hướng **Modular Monolith**, được tổ chức thành các tầng độc lập rõ ràng nhằm đảm bảo:

- Tách biệt giữa nghiệp vụ và hạ tầng kỹ thuật
- Dễ dàng mở rộng, bảo trì và kiểm thử
- Có khả năng tách dần thành microservices nếu cần về sau

---

## **2.1. Giải thích từng tầng**

### 🔶 `adapter/` – Interface Adapter
- Là entrypoint chính của ứng dụng: nhận request từ client qua `REST` hoặc `WebSocket`.
- Chỉ có nhiệm vụ gọi đúng `UseCase`, không chứa logic nghiệp vụ.

### 🔶 `application/` – Application Layer
- Là nơi orchestration các hành vi nghiệp vụ.
- Các `UseCase` phối hợp domain.
- Không phụ thuộc Spring hay bất kỳ hạ tầng nào.

### 🔶 `domain/` – Domain Layer
- Là trung tâm của kiến trúc.
- Chia thành các package tương ứng với các nhóm đối tượng trong DB
- Chứa:
    - `model/`: Entity, Value Object, Enum
    - `service/`: Domain Service
    - `event/`: Các sự kiện nghiệp vụ (nếu có)
- **Không phụ thuộc bất kỳ tầng nào khác.**

### 🔶 `infrastructure/` – Infrastructure Layer
- Là nơi triển khai các hành vi kỹ thuật:
    - Kết nối CSDL
    - Gửi email, xử lý file Excel, sinh QR code
    - Xác thực JWT, OAuth2, cấu hình Spring Security
- Service ở đây khác với service của domain ở chỗ, nó là dịch vụ bên ngoài

---

## **2.2. Ưu điểm của kiến trúc này**

- **Tách biệt rõ ràng nghiệp vụ và hạ tầng**
- **Dễ test**, vì logic nghiệp vụ không phụ thuộc framework
- **Mở rộng dễ**: thêm API mới chỉ cần tạo controller → gọi lại UseCase
- **Khả năng scale tốt**: dễ trích xuất feature sang microservice khi cần

**Ghi chú**

- Mỗi `domain/*` là một **bounded context**, được tổ chức độc lập và có thể tái sử dụng.
- Mỗi tầng **chỉ phụ thuộc vào tầng trong**, không có phụ thuộc ngược.

