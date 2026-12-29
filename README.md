# Book'RUS Bookstore

A PHP and MySQL bookstore web application for browsing books, managing shopping carts, and recording orders.

## Features

- Customer registration, login, book browsing and search.
- Shopping cart and checkout form; payment method is recorded, rather than processed by a confirmed payment gateway.
- Order history and customer contact form.
- Admin pages for products, orders, users and contacts.
- A book resale form prototype; the current form fields and database queries still need alignment.

## Technology

PHP, MySQL/MariaDB, HTML, CSS and JavaScript.

## Run locally

1. Install PHP with the mysqli extension and MySQL/MariaDB.
2. Create a local database using the schema in `Book'RUS_bookstore/bookstore.sql`. Review any sample records before importing; use synthetic data and your own accounts.
3. Configure `Book'RUS_bookstore/config.php` for that local database. Do not reuse committed demonstration credentials.
4. From the repository root, start the development server:

   ```sh
   php -S localhost:8000 -t "Book'RUS_bookstore"
   ```

5. Open `http://localhost:8000/home.php`.

Use this project for local learning, not a production commerce site. Review credential storage, input validation, queries, authorization and the payment flow before any deployment.

## Structure

All PHP pages are in `Book'RUS_bookstore/`: `home.php`, `shop.php`, `cart.php`, `checkout.php`, `orders.php` and the `admin_*` pages. Styles, scripts and sample assets are in its `css/`, `js/`, `images/` and `uploaded_img/` folders.
