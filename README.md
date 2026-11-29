# Reading Room Booking System (Laravel 12)

A beginner-friendly college project: a web application to manage reading room **users**, **seats** and **bookings** with full CRUD, search/filters, pagination, validation, and administrator login.

**Stack:** PHP 8.2+, Laravel 12, MySQL, Blade, Bootstrap 5 (loaded from a CDN, so an internet connection is needed to see the styling), Eloquent ORM.

> **Honest note:** this project was written and checked with PHP syntax linting only. Laravel and Composer packages could not be installed in the environment where it was generated, so the application has **not been run or tested end-to-end**. Follow the setup steps below and, if something fails, see *Common errors*.

---

## Features
- Dashboard: total users, total seats, active seats, total bookings, recent bookings.
- Users: add / list / edit / delete (with confirmation), unique email, search by name, email or phone.
- Seats: add / list / edit / delete. Types: Standard, Premium, Quiet Zone. Status: Active, Inactive. Search by seat number. A seat that has bookings cannot be deleted (set it to Inactive instead).
- Bookings: add / list / edit / cancel / delete. Statuses: Pending, Confirmed, Cancelled, Completed.
  - Overlapping bookings for the **same seat on the same date** are rejected.
  - Different seats can be booked at the same time; back-to-back bookings (10:00-11:00 then 11:00-12:00) are allowed.
  - Cancelled and Completed bookings are ignored by the overlap check.
  - End time must be later than start time. New bookings cannot be in the past.
  - Search by user name or seat number; filter by date and status.
- Login / logout using Laravel authentication; passwords are hashed (bcrypt). All management pages need an **administrator** account.

## 1. Requirements
- **XAMPP** with PHP **8.2 or newer** (Apache + MySQL).
- **Composer** (https://getcomposer.org/download/). On Windows use the installer and select the XAMPP PHP when asked.
- Required PHP extensions (enabled by default in XAMPP): `openssl`, `pdo_mysql`, `mbstring`, `tokenizer`, `xml`, `ctype`, `json`, `fileinfo`, `curl`.
- Check with: `php -v` and `composer -V`.
  If `php` is not recognised on Windows, add `C:\xampp\php` to your PATH (or run `C:\xampp\php\php.exe` instead of `php`).

## 2. Create the MySQL database (phpMyAdmin)
1. Start **Apache** and **MySQL** in the XAMPP Control Panel.
2. Open http://localhost/phpmyadmin
3. Click **New**, enter the database name `reading_room_booking`, choose collation `utf8mb4_unicode_ci`, click **Create**.

## 3. Set up the project
Open Command Prompt / VS Code terminal inside the `reading-room-booking` folder:

```bash
composer install
copy .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```
(On macOS/Linux use `cp .env.example .env` instead of `copy`.)

**If `copy .env.example .env` does not work on Windows:**
- Command Prompt: `type .env.example > .env`
- PowerShell: `Copy-Item .env.example .env`
- Or in VS Code: right-click `.env.example` -> Copy, Paste, then rename the copy to exactly `.env`.
- Or in File Explorer: enable *View -> File name extensions*, copy the file and rename it to `.env`.

### Configure `.env`
The defaults match a standard XAMPP install. Only change these if yours differ:
```
DB_DATABASE=reading_room_booking
DB_USERNAME=root
DB_PASSWORD=
APP_TIMEZONE=UTC      # set your own timezone, e.g. Asia/Kolkata, so "today" is correct
```
Run `php artisan key:generate` **after** creating `.env` (it fills in `APP_KEY`).

## 4. Open the app
Visit **http://localhost:8000** (or http://127.0.0.1:8000). You will be sent to the login page.

## 5. Demo credentials
| Role | Email | Password |
|------|-------|----------|
| Administrator | `admin@readingroom.test` | `Admin@12345` |
| Student (cannot log in to the admin panel) | `alice@student.test`, `bob@student.test`, `carol@student.test`, `david@student.test` | `Student@12345` |

Students exist as records you can book seats for. Only administrators can sign in. Change the demo passwords before using this anywhere real.

Seed data: 1 admin, 4 students, 15 seats (R-01 to R-15, R-08 is Inactive), and 7 sample bookings. To reset everything: `php artisan migrate:fresh --seed`.

## 6. Project structure (main files)
```
app/Models/            User.php, Seat.php, Booking.php
app/Http/Controllers/  AuthController, DashboardController, UserController, SeatController, BookingController
app/Http/Middleware/   AdminOnly.php   (the "admin" route middleware)
database/migrations/   users, seats, bookings tables
database/seeders/      DatabaseSeeder.php
resources/views/       layouts/app, auth/login, dashboard, users/, seats/, bookings/, components/
routes/web.php
```
Reusable Blade components (`resources/views/components`): `x-input`, `x-select`, `x-delete-form`, `x-status-badge`, `x-empty-state`. Each module's create/edit pages share a `_form.blade.php` partial.

## 7. Common errors and solutions
| Problem | Solution |
|---|---|
| `php` / `composer` is not recognized | Add `C:\xampp\php` and Composer to PATH, then open a **new** terminal. |
| `Failed opening required '.../vendor/autoload.php'` | Run `composer install` first. |
| `Your requirements could not be resolved ... php >= 8.2` | Install/upgrade to PHP 8.2+ (newer XAMPP). |
| `No application encryption key has been specified` | Make sure `.env` exists, then run `php artisan key:generate`. |
| `could not find driver` | In `C:\xampp\php\php.ini` enable `extension=pdo_mysql` (remove the `;`), restart Apache/terminal. |
| `SQLSTATE[HY000] [1049] Unknown database` | Create the `reading_room_booking` database (step 2) and check `DB_DATABASE` in `.env`. |
| `SQLSTATE[HY000] [1045] Access denied for user` | Check `DB_USERNAME` / `DB_PASSWORD` in `.env`. |
| `SQLSTATE[HY000] [2002] connection refused` | Start MySQL in the XAMPP Control Panel; check `DB_HOST` / `DB_PORT` (XAMPP may use 3307). |
| `Base table or view already exists` | Run `php artisan migrate:fresh --seed` (this erases all data). |
| Changed `.env` but nothing changed | Run `php artisan config:clear`. |
| Port 8000 already in use | `php artisan serve --port=8001`, then open http://localhost:8001. |
| `419 Page Expired` | Reload the page and try again (the CSRF token expired). |
| Page has no styling | Bootstrap loads from a CDN - check your internet connection. |
| `Permission denied` on `storage` or `bootstrap/cache` (Linux/macOS) | `chmod -R 775 storage bootstrap/cache` |
| "Cannot delete" a user or seat | By design: it has bookings. Delete or reassign the bookings first (seats can be set to Inactive). |
| `403` after logging in | Only users with the `admin` role can use the system. |
