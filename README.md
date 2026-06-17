# Food Ordering Web Application

A full-featured online food ordering system built with core PHP and MySQL. It includes a customer-facing storefront, an admin panel for managing the business, and a dedicated delivery boy panel for order fulfillment.

## Features

**Customer Site**
- Browse dishes by category, view dish details and ratings
- Add to cart, apply coupon codes, and checkout
- Online payment via Paytm payment gateway
- Wallet system with referral credit
- Order history with downloadable PDF invoices
- User registration, login, profile management, and password recovery
- Contact us form with email notifications (SMTP)

**Admin Panel** (`/admin`)
- Dashboard with sales overview
- Manage categories, dishes, and banners
- Manage coupon codes and site settings (minimum cart value, website open/close toggle, referral amount)
- Manage delivery boys and assign orders
- View and update order status
- Manage wallet top-ups and contact form submissions

**Delivery Boy Panel** (`/delivery_boy`)
- Login for delivery staff
- View assigned orders and update delivery status

## Tech Stack

- **Backend:** PHP (procedural, mysqli)
- **Database:** MySQL / MariaDB
- **Frontend:** HTML, CSS, Bootstrap, jQuery
- **PDF Generation:** mpdf, setasign/fpdi (via Composer, already vendored in `/vendor`)
- **Email:** PHPMailer (in `/smtp`)
- **Payment Gateway:** Paytm (config in `/lib/config_paytm.php`)
- **URL Rewriting:** Apache `mod_rewrite` (`.htaccess`)

## Requirements

- PHP 7.4 or higher with the `mysqli` extension enabled
- MySQL or MariaDB
- Apache web server with `mod_rewrite` enabled (e.g. via XAMPP/WAMP/LAMP)
- A Paytm merchant account (for live payments) — test credentials work out of the box in `TEST` mode

## Project Structure

```
food_ordering/
├── admin/              # Admin panel (dashboard, category/dish/banner/coupon/order management)
├── delivery_boy/       # Delivery boy login and order panel
├── assets/             # Frontend CSS/JS/images for the customer site
├── database/           # online_food.sql - database schema and seed data
├── design/             # Design/mockup reference files
├── front_html/         # Static HTML reference templates
├── lib/                # Paytm payment gateway integration files
├── media/               # Uploaded dish and banner images
├── smtp/                # PHPMailer library for sending emails
├── vendor/              # Composer dependencies (mpdf, fpdi, etc.)
├── constant.inc.php     # Site name and image path constants
├── database.inc.php     # Database connection settings
├── function.inc.php     # Shared helper functions
├── header.php / footer.php
├── index.php             # Homepage
├── shop.php, cart.php, checkout.php   # Shopping flow
├── login_register.php, profile.php    # Account management
├── order_history.php, order_detail.php, download_invoice.php
├── wallet.php           # Wallet balance and transactions
└── pgRedirect.php / pgResponse.php    # Paytm payment redirect/response handlers
```

## Setup Instructions

1. **Clone or copy the project** into your web server's document root (e.g. `htdocs/food_ordering` for XAMPP).

2. **Create the database**
   - Create a MySQL database named `online_food`.
   - Import the schema and seed data from `database/online_food.sql`.

3. **Configure the database connection**
   Edit `database.inc.php` with your MySQL credentials:
   ```php
   $con = mysqli_connect('localhost', 'root', '', 'online_food');
   ```

4. **Configure site paths**
   Edit `constant.inc.php` and update `FRONT_SITE_PATH` to match your local URL, e.g.:
   ```php
   define('FRONT_SITE_PATH', 'http://localhost/food_ordering/');
   ```

5. **Configure the Paytm payment gateway** (optional, for online payments)
   Edit `lib/config_paytm.php` and replace the placeholder values with your Paytm merchant key, MID, and website name. Keep `PAYTM_ENVIRONMENT` set to `TEST` until you're ready to go live.

6. **Configure outgoing email** (optional, for contact form / notifications)
   Update the SMTP credentials used in the mail-sending code (search for PHPMailer usage, e.g. in `contact_us_submit.php`) with your SMTP host, username, and password.

7. **Start your server** and visit the project URL in a browser.

## Default Admin Login

| Field    | Value |
|----------|-------|
| Username | `admin` |
| Password | `admin` |

Access the admin panel at `/admin/login.php`.

> **Security note:** The default admin password is stored in plain text in the seed data. Change it immediately before deploying to a public or production environment, and consider hashing passwords (e.g. with `password_hash()`) rather than storing them in plain text.

## Database

The schema (`database/online_food.sql`) includes the following tables: `admin`, `banner`, `category`, `contact_us`, `coupon_code`, `delivery_boy`, `dish`, `dish_cart`, `dish_details`, `order_detail`, `order_master`, `order_status`, `rating`, `setting`, and `user`, and `wallet`.

## Notes

- This project uses classic PHP includes rather than a framework or MVC structure.
- `.htaccess` rewrites clean URLs (e.g. `/page/id`) to their underlying `.php` files, so `mod_rewrite` must be enabled on your Apache server.
- The `vendor/` directory is already populated, so running `composer install` is not required unless you modify dependencies.
