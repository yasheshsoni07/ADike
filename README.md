# ADike — Online Shoe Store (PHP + MySQL)

A classic **PHP & MySQL** e-commerce web application (**ADike.com**) featuring a customer storefront for browsing athletic footwear by category, shopping cart and checkout workflows, customer accounts, and an admin dashboard for inventory and order management.

## Features

### Customer Storefront
- **Product Catalog & Categories**: Browse featured products (`index.php`, `home.php`), Basketball (`product.php`), Football (`football.php`), and Running (`running.php`) shoes, with individual product detail views (`details.php`).
- **Authentication & Accounts**: Customer registration, login, and profile editing (`function/customer_signup.php`, `function/login.php`, `function/edit_customer.php`, `account.php`).
- **Shopping Cart & Checkout**: Add/remove items (`cart.php`, `function/addcart.php`, `function/remove.php`), order summary (`summary.php`), and Cash-on-Delivery / PayPal checkout flows (`cash.php`, `payment.php`, `function/cash.php`, `function/paypal.php`, `function/success.php`).
- **Information Pages**: About Us (`aboutus.php`), FAQs (`faqs.php`), Privacy Policy (`privacy.php`), and Contact Us (`contactus.php`).

### Admin Panel (`admin/`)
- **Admin Authentication**: Admin sign-in and session management (`admin/index.php`, `admin/admin_index.php`, `function/admin_login.php`).
- **Catalog & Stock Control**: Manage products across categories (`admin_product.php`, `admin_feature.php`, `admin_football.php`, `admin_running.php`) and adjust inventory (`stockin.php`, `stockout.php`).
- **Orders, Transactions & Customers**: View, confirm, or cancel orders (`order.php`, `confirm.php`, `cancel.php`), inspect transactions and printable receipts (`transaction.php`, `receipt.php`), view registered customers (`customer.php`), and read contact messages (`message.php`).

## Tech Stack

- **Backend**: PHP (`mysqli`)
- **Database**: MySQL (`alphaware` schema in `db/alphaware.sql`)
- **Frontend**: HTML, CSS, Bootstrap, jQuery, Highcharts (`chart/`)

## Project Structure

```text
onl shoe/
├── index.php / home.php       # Landing & logged-in storefront
├── product.php / football.php / running.php   # Category pages
├── details.php / cart.php / summary.php       # Product details, cart & summary
├── payment.php / cash.php / account.php       # Checkout & customer account
├── aboutus.php / contactus.php / faqs.php / privacy.php
├── admin/                     # Admin dashboard, products, stock, orders & receipts
├── db/
│   ├── alphaware.sql          # MySQL schema and seed product/stock/admin data
│   └── dbconn.php             # MySQLi database connection
├── function/                  # PHP handlers for auth, cart, checkout & sessions
├── css/ / js/ / jscript/ / javascripts/ / facefiles/ / font/
├── chart/                     # Highcharts scripts
├── img/ / images/ / photo/    # Storefront and product images
└── video/                     # Storefront commercial video
```

## Database Schema (`db/alphaware.sql`)

The `alphaware` database includes the following tables:
- `admin` — Admin credentials (seeded default: `admin` / `admin`)
- `customer` — Registered customer profiles
- `product` — Footwear catalog (`product_name`, `product_price`, `product_size`, `product_image`, `brand`, `category`)
- `stock` — Inventory quantities linked by `product_id`
- `transaction` & `transaction_detail` — Customer orders and line items
- `contact` — Submitted contact form messages

## Local Setup (XAMPP / WAMP)

1. **Copy the project** into your web server root (e.g., `C:\xampp\htdocs\adike\`).
2. **Start Apache and MySQL** in the XAMPP/WAMP Control Panel.
3. **Import the database**:
   - Open `http://localhost/phpmyadmin`.
   - Create a database named `alphaware`.
   - Import `db/alphaware.sql` into `alphaware`.
4. **Verify database credentials** in `db/dbconn.php`:
   ```php
   $conn = new mysqli('localhost', 'root', '', 'alphaware');
   ```
   Update the host, username, or password if your local MySQL setup differs.
5. **Run the app**:
   - Storefront: `http://localhost/adike/index.php`
   - Admin panel: `http://localhost/adike/admin/`

> **Security Note:** The seeded `alphaware.sql` dump is intended for local development/demo use—change the default admin credentials and update `dbconn.php` before deploying to any public environment.
