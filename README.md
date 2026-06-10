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
