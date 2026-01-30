This README is designed for backend engineers or system administrators managing the Laravel API and the Web Admin Dashboard.

````markdown
# 🏗️ LetsGoRide - Laravel API & Admin Dashboard

This is the backend engine for **LetsGoRide**. It handles 14+ modules including user management, trip logic, payment processing, and real-time broadcasts.

## 📋 System Architecture

- **Core Framework:** Laravel 11
- **Database:** MySQL
- **Auth:** Laravel Passport (OAuth2)
- **Admin Panel:** Laravel Filament / Custom Web Admin

## 🔧 Unified Backend Implementation

We have moved away from separate Customer/Driver login silos to a **Unified Backend Architecture**. This simplifies mobile development and improves performance.

### Key Controllers:

1. **Unified Login:** `Modules/AuthManagement/Http/Controllers/Api/AuthController.php`
2. **Complete Profile:** `Modules/UserManagement/Http/Controllers/Api/User/UserProfileController.php`
3. **Capability Check:** `Modules/UserManagement/Http/Controllers/Api/User/UserCapabilitiesController.php`

## 🛣️ API Endpoints (New Unified Routes)

| Method | Endpoint                 | Description                                           |
| :----- | :----------------------- | :---------------------------------------------------- |
| `POST` | `/api/auth/login`        | Validates credentials and returns roles & token.      |
| `GET`  | `/api/user/profile`      | Returns full User + Customer + Driver + Vehicle JSON. |
| `GET`  | `/api/user/capabilities` | Checks permissions and vehicle approval status.       |

## 🧪 Testing with Postman

A detailed testing guide is available in `POSTMAN_TESTING_GUIDE.md`.

1. Ensure `php artisan serve` is running.
2. Use the **LetsGoRide Unified App** collection.
3. Verify the `Authorization: Bearer {token}` header for protected routes.

## ⚙️ Installation

1. **Clone & Install:**
   ```bash
   composer install
   php artisan migrate --seed
   php artisan passport:install
   ```
````
