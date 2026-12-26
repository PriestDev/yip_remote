# YIP Remote

A PHP storefront with a product catalogue, shopping cart, checkout and order history in MySQL. The admin area includes product, order and user management. Smarty renders the pages and a custom PHP entry point handles routing.

## Run locally with XAMPP

Use PHP 8.2 with PDO MySQL, Composer, MySQL and Apache with URL rewriting enabled. Keep this demo on a local machine with test data.

1. Clone the repository into your XAMPP `htdocs` directory as `yip_remote`.
2. From the project root, install dependencies and create the local environment file.

```sh
composer install --no-scripts
php -r "if (!file_exists('.env')) copy('.env.example', '.env');"
```

The Composer post-autoload configuration calls `artisan`, which is absent from this checkout. The `--no-scripts` flag skips that step. [public/index.php](public/index.php) loads the application directly.

**Create an empty database** in MySQL or phpMyAdmin.

```sql
CREATE DATABASE ecommerce_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

**Set the database values** in `.env` for your local MySQL user.

```dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecommerce_db
DB_USERNAME=your_local_user
DB_PASSWORD=your_local_password
```

**Start Apache and MySQL**, then open [the storefront](http://localhost/yip_remote/public/). If you use a different folder, adjust `RewriteBase` in [public/.htaccess](public/.htaccess) to match. PHP needs write access to `resources/templates_c/` for compiled templates.

## What happens on the first request

[DatabaseSetup.php](app/Helpers/DatabaseSetup.php) creates the users, products, orders and order items tables. It adds sample products when the catalogue is empty and seeds an administrator when none exists. Replace default credentials before sharing an instance.

If you used an earlier manual schema, compare it with the helper first. The [user model](app/Models/User.php) expects a `password` column containing a hash. Creating tables with `IF NOT EXISTS` leaves an existing schema unchanged.

## Check the checkout flow

Register a test user, open a product, add it to the cart and place a test order. Check the confirmation page, the saved order items and the remaining stock.

| Area | Code |
| --- | --- |
| URL matching and request dispatch | [public/index.php](public/index.php) |
| Cart operations | [CartController](app/Http/Controllers/CartController.php) |
| Order creation and stock updates | [CheckoutController](app/Http/Controllers/CheckoutController.php) |
| Storefront and admin views | [Smarty templates](resources/templates/) |
| Database connection | [DatabaseService](app/Services/DatabaseService.php) |

[Project documentation](PROJECT_DOCUMENTATION.html) provides more background on the implementation.
