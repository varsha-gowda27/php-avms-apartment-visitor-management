# Apartment Visitor Management System (AVMS)

A PHP and MySQL web application for recording and managing visitors to an apartment complex. An admin logs in, registers visitors against apartments, searches them, and generates reports.

## Features

- Admin login and profile page
- Visitor entry: record visitor name, contact, apartment visited, reason, and time
- Visitor management: view and update visitor records
- Apartment management: add and remove apartments
- Search visitors
- Reports: view visitor reports by date range

## Tech stack

- PHP
- MySQL (via MySQLi and PDO)
- HTML, CSS, JavaScript, Bootstrap-based admin template
- XAMPP (Apache and MySQL) for local development

## Project structure

| Path | Purpose |
|---|---|
| `index.php` | Admin login page |
| `visitor-entry.php` | Add a new visitor |
| `visitor-mgmt.php` | Manage visitors |
| `remove-apartment.php` | Remove an apartment |
| `search-result.php` | Visitor search |
| `report.php`, `view-report.php` | Reports |
| `profile.php` | Admin profile |
| `includes/` | Database connection files |
| `Database/avms_db.sql` | Database schema and sample admin |

## Setup (XAMPP on Windows)

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL** in the XAMPP Control Panel.
   - If port 80 or 3306 is already in use, change the port in XAMPP's config, or stop the program that is using it (for example, a MySQL Windows service).
2. Copy this project folder to `C:\xampp\htdocs\avms`.
3. Open phpMyAdmin (`http://localhost/phpmyadmin`, or add your Apache port, for example `:8080`).
4. Create a database named exactly **`avms_db`**.
5. Select `avms_db`, choose **Import**, and import `Database/avms_db.sql`.
6. Check `includes/dbconn.php`. The defaults are:
   - host `localhost`, user `root`, empty password, database `avms_db`
7. Open `http://localhost/avms/` (add your Apache port if it is not 80, for example `http://localhost:8080/avms/`).

### Demo login

- Username: `admin`
- Password: `admin123`

These are demo credentials from the original project. Change them before using this anywhere real.

## Known limitations

This is a learning project and is **not safe to deploy as-is**:

- **SQL injection:** the login query is built by concatenating user input into the SQL string. It should use prepared statements.
- **Weak password hashing:** passwords are stored as MD5. A modern project should use `password_hash()` and `password_verify()`.
- **Default credentials and empty database password:** fine for local XAMPP only.
- No CSRF protection and limited input validation.

Fixing these would be a good next step: switch the login to PDO prepared statements and replace MD5 with `password_hash()`.

## Screenshots

Add screenshots of the login page, dashboard, and visitor entry here.

