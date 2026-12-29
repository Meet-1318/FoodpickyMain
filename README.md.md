# Foodpicky – Online Food Ordering System

Foodpicky is a PHP and MySQL-based online food ordering project. It provides a customer-facing website for browsing restaurants and dishes, registering and signing in, placing orders, and viewing order status. It also includes an admin area for managing users, restaurants, food categories, menu items, and orders.

> **Project purpose:** Educational use. The original project notes identify the project as developed by the GPW Team and state that it is not intended for commercial use. Retain appropriate attribution if you reuse or modify the project.

## Features

### Customer side
- User registration, login, and logout
- Browse restaurants and available dishes
- Place food orders
- View order history and order status
- Remove orders

### Admin side
- Admin dashboard
- Add, view, edit, and delete users
- Add, view, edit, and delete restaurants
- Add, view, edit, and delete food categories
- Add, view, edit, and delete menu items
- View and update customer orders

## Screenshots

The repository includes these screenshot/image files:

| Screenshot | File |
|---|---|
| Homepage | `homepage.png` |
| Restaurants | `restaurant.png` |
| Checkout | `checkout.png` |
| Food / dishes | `potoffood.png` |
| Additional project image | `ecommerce.png` |

To display them on this page, add them to the repository root (they are included in this project) and use:

```md
![Foodpicky homepage](homepage.png)
![Restaurant page](restaurant.png)
![Checkout page](checkout.png)
```

## Technologies used

- **Backend:** PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript, Bootstrap 4
- **Client-side interaction:** jQuery and AJAX
- **Local development environment:** XAMPP (or another PHP/MySQL stack)

## Requirements

- Windows, macOS, or Linux
- XAMPP, WAMP, MAMP, or LAMP
- A web browser
- PHP and MySQL/MariaDB compatible with the project

## Installation and setup

The following steps use XAMPP on Windows.

1. Install and open **XAMPP**.
2. Start **Apache** and **MySQL** from the XAMPP Control Panel.
3. Copy the `Foodpicky` project folder into XAMPP's `htdocs` directory. For example:

   ```text
   C:\xampp\htdocs\Foodpicky
   ```

4. Open phpMyAdmin:

   ```text
   http://localhost/phpmyadmin
   ```

5. Create a database named:

   ```text
   foodpicky_db
   ```

6. Select the `foodpicky_db` database, choose **Import**, select `Database/foodpicky_db.sql`, and run the import.
7. Check the database settings in `connection/connect.php`. The default local XAMPP configuration in this project is:

   ```php
   $servername = "localhost";
   $username = "root";
   $password = "";
   $dbname = "foodpicky_db";
   ```

   Change these values if your local MySQL setup uses a different username or password. Do not commit real production credentials to GitHub.

8. Open the website:

   ```text
   http://localhost/Foodpicky/
   ```

9. The admin area is located at:

   ```text
   http://localhost/Foodpicky/admin/
   ```

## Database

The SQL file is located at:

```text
Database/foodpicky_db.sql
```

It contains the database schema and any sample records bundled with the project. Import it into a database named `foodpicky_db` before running the website.

## Project structure

```text
Foodpicky/
├── admin/                 # Admin pages and management functions
├── connection/            # Database connection
├── Database/              # MySQL export
├── css/                   # Stylesheets
├── js/                    # JavaScript assets
├── images/                # Project image assets (if present)
├── index.php              # Website entry page
├── restaurants.php        # Restaurant listing
├── dishes.php             # Dish listing
├── login.php              # User login
├── registration.php       # User registration
├── checkout.php           # Checkout
├── your_orders.php        # Customer orders
└── README.md
```

*Some additional asset folders and files are included in the repository.*

## Important security notes

- Do not publish real passwords, API keys, private customer data, or production database credentials.
- The original README bundled with the project contains example admin credentials. They have intentionally not been repeated here. Review the admin authentication and database seed data, and change any default credentials before using the project.
- Use this project in a local development environment unless you have independently reviewed and secured it for deployment.

## Credits

The original `ReadMeFirst.txt` credits the project to **GPW Team (Genie Projects World)**. Please preserve the original attribution and follow the original project's usage terms when redistributing or modifying it.
