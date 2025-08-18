# Indeks Proyek Laravel (Laravel 12)

Diperbarui otomatis: 2025-08-18

## Ringkasan Proyek
- **Path**: `.`
- **Composer name**: `laravel/laravel`
- **Deskripsi**: The skeleton application for the Laravel framework.
- **PHP (require)**: ^8.2
- **Laravel (require)**: ^12.0
- **Laravel (locked)**: v12.21.0 (berdasarkan `composer.lock`)
- **APP_NAME**: belum didefinisikan di `.env` (default `config/app.php` adalah "Laravel")

## Routing & Middleware
- **Entry routing**: `bootstrap/app.php`
  - `web`: `routes/web.php`
  - `commands`: `routes/console.php`
  - `health`: `/up`
  - Tambahan: `Route::middleware('web')->group(base_path('routes/admin.php'));`
- **Jumlah definisi route** (deteksi via grep):
  - `routes/admin.php`: 33
  - `routes/web.php`: 13
- **Middleware alias** (bootstrap):
  - `update.online.status` → `App\Http\Middleware\UpdateUserOnlineStatus`
  - `guest` → `App\Http\Middleware\RedirectIfAuthenticated`

### routes/web.php (ringkas)
- GET `/` → `HomeController@index` (name: `home`)
- GET `/beranda` (auth) → `HomeController@dashboard` (name: `dashboard`)
- POST `/beranda` → redirect ke `home`
- GET `/live-chat` → `LiveChatController@index` (name: `live-chat`)
- POST `/live-chat` → redirect ke `live-chat`
- GET `/promo` → `PromoController@index` (name: `promo`)
- POST `/auth/login` → `AuthController@login` (name: `auth.login`)
- POST `/auth/register` → `AuthController@register` (name: `auth.register`)
- POST `/auth/logout` → `AuthController@logout` (name: `auth.logout`)
- POST `/live-chat/guest-start` → `LiveChatController@startGuestChat` (name: `live-chat.guest-start`)
- POST `/live-chat/auth-start` (auth) → `LiveChatController@startAuthChat` (name: `live-chat.auth-start`)
- POST `/live-chat/send-message` → `LiveChatController@sendMessage` (name: `live-chat.send-message`)
- GET `/live-chat/messages/{session_id}` → `LiveChatController@getMessages` (name: `live-chat.get-messages`)

### routes/admin.php (ringkas)
- Prefix `admin`, name prefix `admin.`
- Guest (guard: `admin`):
  - GET `/login` (name: `login`), POST `/login` (name: `login.submit`)
- Auth (middleware: `auth:admin`, `update.online.status`):
  - GET `/dashboard` (name: `dashboard`), POST `/logout` (name: `logout`)
  - Resource: `users`, `banners`, `games`, `providers`, `categories`, `promos` (promos: except `create, edit, show`)
  - PATCH tambahan: toggle status/visibility untuk masing-masing entity sesuai controller
  - Payment Methods: index/store/update/destroy/toggle/toggle-online
  - Chat: index/show/store/getUsers/startChat

## HTTP Layer
### Controllers
- `app/Http/Controllers/`
  - `AuthController.php`
  - `Controller.php` (base)
  - `HomeController.php`
  - `LiveChatController.php`
  - `PromoController.php`
- `app/Http/Controllers/Admin/`
  - `AuthController.php`
  - `BannerController.php`
  - `CategoryController.php`
  - `ChatController.php`
  - `DashboardController.php`
  - `GameController.php`
  - `PaymentMethodController.php`
  - `PromoController.php`
  - `ProviderController.php`
  - `SettingsController.php`
  - `UserController.php`

### Middleware
- `app/Http/Middleware/Authenticate.php`
- `app/Http/Middleware/RedirectIfAuthenticated.php`
- `app/Http/Middleware/UpdateUserOnlineStatus.php`

## Models
- `app/Models/Admin.php`
- `app/Models/Banner.php`
- `app/Models/Category.php`
- `app/Models/Chat.php`
- `app/Models/Game.php`
- `app/Models/Message.php`
- `app/Models/PaymentMethod.php`
- `app/Models/Promo.php`
- `app/Models/Provider.php`
- `app/Models/Setting.php`
- `app/Models/User.php`

## Events & Jobs & Console
- Events:
  - `app/Events/MessageSent.php`
- Jobs:
  - `app/Jobs/SendAdminMessage.php`
- Console:
  - Commands: `app/Console/Commands/UpdateOfflineUsers.php`
  - `routes/console.php`: mendaftarkan perintah `inspire`

## Database
### Migrations
- `0001_01_01_000000_create_users_table.php`
- `0001_01_01_000001_create_cache_table.php`
- `0001_01_01_000002_create_jobs_table.php`
- `2025_08_02_132315_create_admins_table.php`
- `2025_08_02_140107_modify_users_table_add_new_fields.php`
- `2025_08_02_153521_create_chats_table.php`
- `2025_08_02_153528_create_messages_table.php`
- `2025_08_02_153611_add_online_status_to_admins_and_users_tables.php`
- `2025_08_02_165241_create_banners_table.php`
- `2025_08_02_174109_update_banners_table_remove_unnecessary_fields.php`
- `2025_08_02_181040_create_settings_table.php`
- `2025_08_03_052646_create_providers_table.php`
- `2025_08_03_052651_create_categories_table.php`
- `2025_08_03_052655_create_games_table.php`
- `2025_08_03_062543_remove_type_from_games_table.php`
- `2025_08_03_064939_remove_unnecessary_fields_from_games_table.php`
- `2025_08_03_064944_remove_unnecessary_fields_from_providers_table.php`
- `2025_08_03_071149_remove_description_from_categories_table.php`
- `2025_08_03_093233_add_gif_banner_to_settings_table.php`
- `2025_08_03_124949_add_guest_fields_to_chats_table.php`
- `2025_08_03_125021_add_sender_fields_to_messages_table.php`
- `2025_08_03_130327_make_user_id_nullable_in_chats_table.php`
- `2025_08_03_131310_update_messages_table_make_sender_id_nullable.php`
- `2025_08_03_161347_fix_chats_status_enum_only.php`
- `2025_08_16_000001_create_promos_table.php`
- `2025_08_16_010001_add_title_to_promos_table.php`
- `2025_08_16_020001_create_payment_methods_table.php`
- `2025_08_16_020002_add_is_online_to_payment_methods_table.php`
- `2025_08_17_020500_add_balance_to_users_table.php`

### Seeders & Factories
- Seeders: `AdminSeeder.php`, `DatabaseSeeder.php`, `GameSeeder.php`, `SettingSeeder.php`
- Factories: `UserFactory.php`
- Dump SQL tersedia: `laravel.sql`

## Views (Blade)
- `resources/views/welcome.blade.php`
- `resources/views/layouts/`: `admin.blade.php`, `main.blade.php`
- `resources/views/components/`: `login-modal.blade.php`, `sidebar.blade.php`
- `resources/views/home/`: `dashboard.blade.php`, `games.blade.php`, `index.blade.php`
- `resources/views/live-chat/`: `index.blade.php`
- `resources/views/promo/`: `index.blade.php`
- `resources/views/admin/`
  - `auth/`: `login.blade.php`
  - `banners/`: `create.blade.php`, `edit.blade.php`, `index.blade.php`, `show.blade.php`
  - `categories/`: `create.blade.php`, `edit.blade.php`, `index.blade.php`
  - `chat/`: `index.blade.php`
  - `dashboard/`: `index.blade.php`
  - `games/`: `create.blade.php`, `edit.blade.php`, `index.blade.php`
  - `layouts/`: `app.blade.php`, `auth.blade.php`
  - `payment_methods/`: `index.blade.php`
  - `promos/`: `index.blade.php`
  - `providers/`: `create.blade.php`, `edit.blade.php`, `index.blade.php`
  - `settings/`: `index.blade.php`
  - `users/`: `create.blade.php`, `edit.blade.php`, `index.blade.php`, `show.blade.php`

## Aset Frontend & Build
- Vite config: `vite.config.js`
  - Input: `resources/css/app.css`, `resources/js/app.js`
  - Plugin: `laravel-vite-plugin`, `@tailwindcss/vite`
- NPM scripts (`package.json`): `dev`, `build`, `watch`, `build-admin`
- Dependencies: `laravel-echo`, `pusher-js`
- Dev deps: `vite`, `tailwindcss`, `laravel-vite-plugin`, `axios`, `postcss`, `autoprefixer`, `concurrently`
- Sumber aset:
  - CSS: `resources/css/app.css`
  - JS: `resources/js/app.js`, `resources/js/bootstrap.js`
- Public assets:
  - Gambar: `public/images/logoadmin.png`, `public/images/logo.png`, `public/images/jackpotplay.gif`
  - CSS publik: `public/css/custom.css`, `public/css/admin-chat-mobile.css`

## Konfigurasi Penting
- `config/auth.php`:
  - Guards: `web` (provider `users`), `admin` (provider `admins`)
  - Providers: `users` → `App\Models\User`, `admins` → `App\Models\Admin`
- Provider Aplikasi: `app/Providers/AppServiceProvider.php`

## Testing
- Struktur: `tests/Feature/ExampleTest.php`, `tests/Unit/ExampleTest.php`, `tests/TestCase.php`

## File & Utilitas Lain
- `artisan`, `phpunit.xml`, `.editorconfig`, `.gitattributes`, `.gitignore`

---
Catatan: Indeks ini dihasilkan otomatis dari struktur saat ini. Jika ada perubahan (file baru/rename/hapus), jalankan kembali proses pemindaian untuk memperbarui berkas ini.