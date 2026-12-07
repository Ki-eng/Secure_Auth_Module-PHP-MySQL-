# Secure Auth Module (PHP + MySQL)

A reusable registration and login module for PHP applications, built with security as the focus. It handles the common attack paths (SQL injection, XSS, CSRF, brute-force login, session hijacking) and is designed to be dropped into other projects.

## Features

- User registration with server-side validation
- Login and logout using `password_hash()` and `password_verify()`
- CSRF tokens on every form (logout is a POST form, not a link)
- Session hardening: ID regenerated on login, HttpOnly and SameSite cookies, strict mode, 30-minute idle timeout
- Brute-force protection: 5 failed attempts per email and IP locks login for 15 minutes
- Role-based access control (`admin` and `staff`) with a reusable `require_role()` helper
- Admin page to view users and change roles
- PDO prepared statements and output escaping on all queries and pages

## Tech stack

PHP 8+, MySQL/MariaDB, PDO, HTML/CSS. No frameworks.

## Setup

1. Clone the repository into your web root (for example `C:\xampp\htdocs\auth-module`).
2. Start Apache and MySQL.
3. Import `schema.sql` using phpMyAdmin or the MySQL CLI.
4. Copy `config.php` and enter your database details.
5. Open `http://localhost/auth-module/register.php` and create an account.
6. To create an admin, run:
   ```sql
   UPDATE users SET role = 'admin' WHERE email = 'you@example.com';
   ```

## Screenshots
|![Register](https://github.com/Ki-eng/Secure_Auth_Module-PHP-MySQL-/blob/5bbe14856f350fc9f550fdbd7deff3f4c9c44d70/screenshots/1.png) |![Register-username-error](https://github.com/Ki-eng/Secure_Auth_Module-PHP-MySQL-/blob/8aaee3f76b3a06c016642f0d9e9e8d97842f62e1/screenshots/1a.png)-|![Register-email-error](https://github.com/Ki-eng/Secure_Auth_Module-PHP-MySQL-/blob/8aaee3f76b3a06c016642f0d9e9e8d97842f62e1/screenshots/1b.png)|![Register-password-error](https://github.com/Ki-eng/Secure_Auth_Module-PHP-MySQL-/blob/8aaee3f76b3a06c016642f0d9e9e8d97842f62e1/screenshots/1c.png)| |![Login-error](https://github.com/Ki-eng/Secure_Auth_Module-PHP-MySQL-/blob/f9d608501cd368ee6245ed506f3b08234588ab7e/screenshots/2.png)|![Login](https://github.com/Ki-eng/Secure_Auth_Module-PHP-MySQL-/blob/f9d608501cd368ee6245ed506f3b08234588ab7e/screenshots/2a.png)|![Login](https://github.com/Ki-eng/Secure_Auth_Module-PHP-MySQL-/blob/f9d608501cd368ee6245ed506f3b08234588ab7e/screenshots/2b.png)|![Sessio-expired](https://github.com/Ki-eng/Secure_Auth_Module-PHP-MySQL-/blob/f9d608501cd368ee6245ed506f3b08234588ab7e/screenshots/4.png)|
## Project structure

```
auth-module/
├── config.example.php   Example DB settings (copy to config.php, which is gitignored)
├── db.php               PDO connection
├── helpers.php          Sessions, escaping, CSRF, require_login(), require_role()
├── register.php         Registration
├── login.php            Login with lockout
├── logout.php           Logout (POST + CSRF)
├── dashboard.php        Protected page
├── admin.php            Admin-only user management
├── schema.sql           Database tables
└── css/auth.css
```

## Using it in another project

```php
require 'db.php';
require 'helpers.php';

require_login();          // any logged-in user
require_role('admin');    // admins only
```

## Security measures

| Threat | How it is handled |
|---|---|
| Plain-text password leaks | Passwords stored only as `password_hash()` hashes |
| SQL injection | PDO prepared statements, emulated prepares disabled |
| XSS | All output passes through `e()` (`htmlspecialchars`) |
| CSRF | Per-session token checked with `hash_equals()` on every POST |
| Session fixation | `session_regenerate_id(true)` after login, strict session mode |
| Session theft | HttpOnly, SameSite and (on HTTPS) Secure cookie flags |
| Brute-force guessing | Failed attempts logged; 5 failures per email and IP lock login for 15 minutes |
| Account enumeration | Same error message for wrong email and wrong password |
| Privilege escalation | Roles checked server-side on every protected page; admins cannot change their own role |
| Abandoned sessions | 30-minute idle timeout enforced on the server |

## Known limitations and future work

- The lockout is per email and IP, so an attacker using many IPs can still try more guesses. A production system would add server-level rate limiting.
- No password reset or email verification yet.
- No two-factor authentication.
- Login attempts are never purged automatically, so a cleanup job should delete old rows.

## What I learned

In this, I have learned why hashing differs from encryption and how CSRF works. Why the lockout is keyed on email and IP together.

## Author

[Kiran Saleem]
