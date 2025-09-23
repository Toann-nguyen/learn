# 👤 User Module – Laravel Project

Tài liệu mô tả cấu trúc và luồng hoạt động của **User Module** trong hệ thống.
---

## 📌 Model: `User.php`

| Thành phần        | Mục đích | Chức năng |
|-------------------|----------|-----------|
| **Đại diện DB**   | Tương ứng với bảng `users` | CRUD dữ liệu User |
| **Relationships** | Kết nối với bảng khác | `hasMany(UserActivityLog)`, `belongsToMany(Permission)` |
| **Scopes**        | Query ngắn gọn | `scopeActive()`, `scopeByRole()` |
| **Config**        | Bảo mật & định dạng | `$fillable`, `$hidden`, `$casts` |

---

## 📌 Middleware  

| Middleware         | Mục đích | Chức năng |
|--------------------|----------|-----------|
| `CheckUserStatus`  | Kiểm tra user có bị deactive/locked | Nếu bị khóa → block request |
| `CheckUserRole`    | Kiểm tra quyền user theo role | Ví dụ: chỉ `admin` mới tạo user |

🔀 **Flow Middleware:**  

---
Request → Auth:sanctum → CheckUserStatus → CheckUserRole → Controller
---


---

## 📌 Service Layer: `UserService.php`

| Thành phần        | Mục đích | Chức năng |
|-------------------|----------|-----------|
| **Business Logic**| Xử lý nghiệp vụ tách khỏi Controller | Không chứa logic trong Controller |
| **CRUD**          | Quản lý User | Create, Update, Delete, Restore |
| **Upload**        | Xử lý file avatar | Validate + Lưu storage |
| **Filters/Search**| Tìm kiếm & lọc dữ liệu | Theo tên, role, status |
| **Error Handling**| Trả lỗi chuẩn | Gọn, dễ debug |

---

## 📌 Resources  

| Resource               | Mục đích | Chức năng |
|------------------------|----------|-----------|
| **UserResource**       | Transform dữ liệu User | Ẩn `password`, format ngày, avatar URL |
| **UserCollection**     | Gói nhiều `UserResource` | Thêm `meta`, `links` cho pagination |

💡 **Khi dùng?**
- `UserResource`: Trả về 1 user hoặc danh sách đơn giản.  
- `UserCollection`: Trả về danh sách **có phân trang** kèm meta/link.

---

## 📌 Form Requests  

| Request Class          | Mục đích | Chức năng |
|------------------------|----------|-----------|
| `StoreUserRequest`     | Validate khi tạo User | Tách logic validate khỏi Controller |
| `UpdateUserRequest`    | Validate khi update User | Giữ code Controller gọn gàng |

---

## 📌 Controller: `UserController.php`

| Thành phần   | Mục đích | Chức năng |
|--------------|----------|-----------|
| **Nhiệm vụ** | Nhận request, gọi Service, trả response | Không chứa business logic |
| **Nguyên tắc** | Chỉ điều phối flow | Mọi logic xử lý ở Service/Model |

---

## 📌 Luồng hoạt động (Flow)

Request → Middleware → Controller → Service → Model → Database
↓
Response ← Resource ← Controller ← Service ← Model ← Database


---

### 📝 Use Case 1: Tạo User mới

1. **Request:** `POST /api/v1/users`  
2. **Middleware:**  
   - `auth:sanctum`  
   - `check.user.status`  
   - `check.user.role:admin`  
3. **Controller:** `UserController@store`  
4. **Form Request:** `StoreUserRequest` (validate)  
5. **Service:** `UserService@createUser` (business logic)  
6. **Model:** `User::create()` (lưu DB)  
7. **Resource:** `UserResource` (transform response)  
8. **Response:** JSON user data  

---

### 📝 Use Case 2: Lấy danh sách User

1. **Request:** `GET /api/users?search=john&role_id=1`  
2. **Middleware:**  
   - `auth:sanctum`  
   - `check.user.status`  
3. **Controller:** `UserController@index`  
4. **Service:** `UserService@getAllUsers(filters)`  
5. **Model:** Query filters + pagination  
6. **Resource:** `UserCollection`  
7. **Response:** JSON user list (paginated)  

---

## 📌 Dependency Injection (DI)

Ví dụ trong `UserController`:

```php
public function __construct(UserService $userService)
{
    $this->userService = $userService;

    // Apply middleware
    $this->middleware('auth:sanctum');
    $this->middleware('check.user.status');
    $this->middleware('check.user.role:admin,manager')
         ->except(['show', 'index']);
}
```
## 📌 Kiến trúc tổng quan

```mermaid
flowchart TD
    A[Request] --> B[Middleware]
    B --> C[Controller]
    C --> D[Service]
    D --> E[Model]
    E --> F[(Database)]
    
    F --> E
    E --> D
    D --> C
    C --> G[Resource]
    G --> H[Response]

📌 Use Case: Tạo User mới

sequenceDiagram
    participant Client
    participant Middleware
    participant Controller
    participant FormRequest
    participant Service
    participant Model
    participant Resource
    participant DB

    Client->>Middleware: POST /api/v1/users
    Middleware->>Controller: Request hợp lệ
    Controller->>FormRequest: Validate input
    FormRequest-->>Controller: Data OK
    Controller->>Service: createUser()
    Service->>Model: User::create()
    Model->>DB: INSERT INTO users
    DB-->>Model: Success
    Model-->>Service: User instance
    Service-->>Controller: User data
    Controller->>Resource: Transform response
    Resource-->>Client: JSON User data

📌 Use Case: Lấy danh sách User

sequenceDiagram
    participant Client
    participant Middleware
    participant Controller
    participant Service
    participant Model
    participant Resource
    participant DB

    Client->>Middleware: GET /api/users?search=john&role=admin
    Middleware->>Controller: Request hợp lệ
    Controller->>Service: getAllUsers(filters)
    Service->>Model: Query users + pagination
    Model->>DB: SELECT ... WHERE name LIKE 'john'
    DB-->>Model: Result set
    Model-->>Service: User Collection
    Service-->>Controller: Users data
    Controller->>Resource: UserCollection transform
    Resource-->>Client: JSON paginated list

📌 Dependency Injection (DI)

classDiagram
    class UserController {
        -UserService userService
        +__construct(UserService $userService)
        +store()
        +index()
        +show()
    }

    class UserService {
        +createUser()
        +getAllUsers()
        +updateUser()
        +deleteUser()
    }

    class User {
        +fillable
        +scopes
        +relationships
    }

    UserController --> UserService
    UserService --> User
    User --> DB

```
Model
Muc dich: Dai dien cho bang User trong database
Chuc nang: Dinh nghia realtionships (quan he) voi cac bang khac
Tao scopes de query de dang
Cau hinh fillable , hidden, casts

Middleware
CheckUserStatus: kiem tra user co bi decative khong
CheckUserRole: Kiem tra quyen cua use theo role
Luong (Flow): Request -> Middleware (auth + permissions) -> Controller.

Service Layer (Services) (UserService.php)
Muc dich: Xu ly business logic , tachh biet khoi Controller
Chuc nang: Xu ly CRUD operations
Upload file avatar
Filter va search
Error handling

Resources (UserResource.php)
Muc dich: Tranform data truoc khi tra ve response
Chuc nang: An sensitive data
Format du lieu (ngay thang , URL,..)
Lazy loading relationships

Form Requests
StorUserRequest/UpdateUserRequest: validate input data
Muc dich: Tach validation logic khoi Controller

Controller (UserController.php)
Muc dich: Nhan request, goi Service, tra ve response
Nguyen tac: Chi dieu phoi luong , khong chua business logic

Request → Middleware → Controller → Service → Model → Database
↓
Response ← Resource ← Controller ← Service ← Model ← Database

\*\*Luong hoat dong
1.Tao User moi

Request -> POST/api/V1/users
Middleware: auth:sanctum -> check.user.status -> check.user.role:admin
Controller: UserController@store
Form Request: StoreUserRequest validate data
Services: UserService@createUser xu ly business logic
Model: User::create() luu database
Resource: UserReSource transform response
Response: JSON voi user data

2.Lay danh sach User
Request -> GET/api/users?search=john&role_id = 1
Middleware: auth:sanctum -> check.user.status


Controller: UserController@index
Service: UserService@getAllUsers voi filters
Model: User quey filters va pagination
Resource: UserCollection transform response
Response: JSON voi paginated user list

-- Tai sao khi co Resource roi ma lai co them Collection nua

UserResource khi list don gian
UserCollection khi muon them meta/phan trang/links

--

\*\* Ki thuat them Dependency Injection (DI)
public function \_\_construct(UserService $userService)
{
$this->userService = $userService;

        // Apply middleware
        $this->middleware('auth:sanctum');
        $this->middleware('check.user.status');
        $this->middleware('check.user.role:admin,manager')->except(['show', 'index']);
    }

--mock end rules()
