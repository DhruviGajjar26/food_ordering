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
# Online Food Ordering System

A comprehensive PHP and MySQL-based web application for online food ordering, featuring a customer-facing frontend store, a robust Admin Control Panel, and a Delivery Boy dashboard. 

---

## 🚀 Features

### 👤 Customer Frontend
* **Interactive Homepage:** Modern slider banner sections with admin-configured slides.
* **Smart Menu:** Filter dishes dynamically by Category, Veg/Non-Veg types, and real-time search.
* **Shopping Cart & Checkout:** Easy add-to-cart operations with dynamically calculated prices, coupon code integration, and minimum order value verification.
* **Multiple Payment Options:** Support for Cash on Delivery (COD), Paytm Integration, and an in-app Wallet.
* **Wallet & Referral System:** Integrated wallet for user transactions and a referral program rewarding users with wallet balance.
* **Interactive Ratings & Feedback:** Review and rate ordered dishes.
* **Invoice Generation:** Automatic PDF invoice generation using the `mPDF` library.
* **Authentication & Security:** Secure registration/login system with SMTP-based email/OTP verification.

### 🛡️ Admin Dashboard
* **Dish & Menu Management:** Dynamic CRUD for dishes and categories. Support for multiple options/attributes (e.g., Full/Half portions) and pricing.
* **Order Management:** Monitor all incoming orders, assign delivery boys, update order statuses (Pending, Cooking, On the Way, Delivered, Canceled), and track payment status.
* **Coupon & Promotion Management:** Generate flat or percentage-based discount coupons with minimum cart value requirements and expiry dates.
* **Delivery Boy Management:** Add and manage delivery partners, monitor their statuses, and assign deliveries.
* **System Settings:** 
  * Configure minimum cart values and custom warnings.
  * Turn on maintenance mode / close the website with a custom notification message.
  * Define wallet amounts awarded during signup and referrals.

### 🚴 Delivery Boy Portal
* **Assigned Deliveries:** Quick view of orders assigned by the admin.
* **Status Updates:** Update delivery progress from *On the Way* to *Delivered*.

---

## 🛠️ Tech Stack & Dependencies

* **Backend:** PHP (Procedural/OOP), MySQL
* **Frontend:** HTML5, CSS3, JavaScript, jQuery, Bootstrap, Owl Carousel, FontAwesome, Animate.css
* **Utilities/Libraries:**
  * **mPDF:** PDF Invoice generation.
  * **PHPMailer (SMTP):** Sending verification emails and invoices.
  * **Paytm:** Payment gateway redirection and callback management.

---

## 📁 Project Directory Structure

```text
food_ordering/
├── admin/                    # Admin Dashboard Files
│   ├── assets/               # CSS, JS, and Images for Admin UI
│   ├── category.php          # Category CRUD management
│   ├── dish.php              # Dish CRUD management
│   ├── index.php             # Admin Dashboard landing page
│   ├── order.php             # Order management & assignment
│   └── setting.php           # Global site configuration panel
├── assets/                   # Main frontend styles, scripts, and libraries
│   ├── css/                  # Bootstrap, owl.carousel, animate, main styles
│   └── js/                   # jQuery, bootstrap, main custom scripts
├── database/                 # SQL Database dumps
│   └── online_food.sql       # Pre-configured schema and initial data
├── delivery_boy/             # Delivery Boy portal
│   └── index.php             # Delivery boy dashboard
├── media/                    # Upload directory for banners and dishes
│   ├── banner/               # Promotional slider banners
│   └── dish/                 # Dish images
├── smtp/                     # PHPMailer configuration files
├── constant.inc.php          # Domain paths and global constants
├── database.inc.php          # MySQL Database connection setup
├── function.inc.php          # Core utility and helper functions
├── shop.php                  # Shop menu page (Veg/Non-Veg & search)
├── cart.php                  # Shopping cart overview page
├── checkout.php              # Order placement and checkout page
└── wallet.php                # Customer wallet page
```

---

## ⚙️ Installation & Local Setup

Follow these steps to run the application on your local machine:

### 1. Prerequisites
Ensure you have a local web server environment installed:
* [XAMPP](https://www.apachefriends.org/index.html) or [WAMP](https://www.wampserver.com/en/) (PHP 7.4+ and MySQL).
* Composer (optional, if you want to update vendor libraries).

### 2. Database Configuration
1. Start your **Apache** and **MySQL** servers in XAMPP/WAMP.
2. Open your browser and navigate to `http://localhost/phpmyadmin/`.
3. Create a new database named `online_food`.
4. Import the SQL file from: `./database/online_food.sql`.

### 3. Setup Project Files
1. Copy or clone this project folder into your server's root directory:
   * **XAMPP:** `C:/xampp/htdocs/food_ordering/`
   * **WAMP:** `C:/wamp64/www/food_ordering/`
2. Open `./database.inc.php` and verify/adjust your MySQL login details:
   ```php
   $con = mysqli_connect('localhost', 'root', '', 'online_food');
   ```
3. Open `./constant.inc.php` and update the `FRONT_SITE_PATH` and image path constants to match your server's address structure:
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
### 4. Running the App
* Visit the customer frontend at: `http://localhost/food_ordering/`
* Visit the Admin panel at: `http://localhost/food_ordering/admin/login.php`
  * **Default Credentials:**
    * **Username:** `admin`
    * **Password:** `admin`
* Visit the Delivery Boy portal at: `http://localhost/food_ordering/delivery_boy/login.php`
  * **Default Credentials:** Check the `delivery_boy` table in the database.

---

## 🔒 Security & Optimization Notes
* Keep database credentials secure and update them when moving the project to production.
* Replace test credentials in the SMTP configurations (`function.inc.php` or `smtp/` configs) with active server settings.
* Enable Paytm production keys in `pgRedirect.php` when deploying live.
"Add README" 
"Add README" 
