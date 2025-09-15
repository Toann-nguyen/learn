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
