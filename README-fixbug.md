# Bug Fix: Laravel Sanctum Authentication

## 1. Routes

Trong file `routes/api.php`, thay vì viết sai như sau:

```php
Route::middleware(['auth.satum'])->group(function () {
    Route::get('/users', [UserController::class, 'index'])->name('users.index');
});
```

Bạn cần sửa thành:

```php
Route::middleware(['auth:sanctum'])->group(function () {
    Route::get('/users', [UserController::class, 'index'])->name('users.index');
});
```

> ⚠️ Nếu không hoạt động, có thể thử `auth:api`.

---

## 2. Cấu hình Sanctum

Trong file `config/sanctum.php`, thêm:

```php
'guard' => ['web', 'api'],
'prefix' => 'api',
```

---

## 3. Thêm Middleware vào Kernel

Trong file `App\Http\Kernel.php`, đảm bảo:

```php
protected $middlewareGroups = [
    'web' => [
        \App\Http\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \App\Http\Middleware\VerifyCsrfToken::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
    ],

    'api' => [
        // \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
        \Illuminate\Routing\Middleware\ThrottleRequests::class.':api',
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
    ],
];

protected $middlewareAliases = [
    'auth' => \App\Http\Middleware\Authenticate::class,
    'auth.basic' => \Illuminate\Auth\Middleware\AuthenticateWithBasicAuth::class,
    'auth.session' => \Illuminate\Session\Middleware\AuthenticateSession::class,
    'cache.headers' => \Illuminate\Http\Middleware\SetCacheHeaders::class,
    'can' => \Illuminate\Auth\Middleware\Authorize::class,
    'guest' => \App\Http\Middleware\RedirectIfAuthenticated::class,
    'password.confirm' => \Illuminate\Auth\Middleware\RequirePassword::class,
    'precognitive' => \Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests::class,
    'signed' => \App\Http\Middleware\ValidateSignature::class,
    'throttle' => \Illuminate\Routing\Middleware\ThrottleRequests::class,
    'verified' => \Illuminate\Auth\Middleware\EnsureEmailIsVerified::class,

    // 👇 middleware custom
    'auth.satum' => \App\Http\Middleware\AuthSatum::class,
];
```

---

## 4. Tạo Middleware `AuthSatum`

Trong `app/Http/Middleware/AuthSatum.php`:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Laravel\Sanctum\Sanctum;
use Symfony\Component\HttpFoundation\Response;

class AuthSatum
{
    public function handle(Request $request, Closure $next): Response
    {
        $token = $request->bearerToken();

        if (!$token) {
            return response()->json([
                'success' => false,
                'message' => 'Token not provided'
            ], 401);
        }

        // Tìm token trong bảng personal_access_tokens
        $model = Sanctum::personalAccessTokenModel();
        $accessToken = $model::findToken($token);

        if (!$accessToken) {
            return response()->json([
                'success' => false,
                'message' => 'Invalid token'
            ], 401);
        }

        // Gắn user vào request để các controller có thể dùng auth()->user()
        $user = $accessToken->tokenable;
        auth()->setUser($user);

        return $next($request);
    }
}
```

---

## Tham khảo

👉 [Laravel Sanctum middleware with SPA unauthenticated response](https://stackoverflow.com/questions/61160012/laravel-sanctum-authsanctum-middleware-with-angular-spa-unauthenticated-respons)
