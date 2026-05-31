# Travel & Tourism Management System

## 📌 Project Overview

The Travel & Tourism Management System is a PHP and MySQL-based web application designed to help users explore travel destinations, view tour packages, and submit travel enquiries online. The system also includes an administrative panel for managing categories, destinations, packages, users, and customer enquiries.

This project provides a simple and user-friendly interface for travel agencies to showcase their services and manage bookings efficiently.

---

## 🚀 Features

### User Module

* View travel categories and destinations
* Browse tour packages
* Package details page with images and descriptions
* Submit travel enquiries
* Responsive website interface
* Easy navigation through categories and subcategories

### Admin Module

* Secure admin login
* Add, update, and delete categories
* Manage subcategories
* Add, update, and delete travel packages
* Manage users
* View customer enquiries
* Update enquiry status

---

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* Bootstrap
* JavaScript
* jQuery

### Backend

* PHP

### Database

* MySQL

### Server

* XAMPP / WAMP / LAMP

---

## 📂 Project Structure

```text
travel/
│
├── Admin/
│   ├── addcategory.php
│   ├── addpackage.php
│   ├── addsubcategory.php
│   ├── adduser.php
│   ├── viewcategory.php
│   ├── viewpackage.php
│   ├── viewsubcategory.php
│   ├── viewenquiry.php
│   ├── updatecategory.php
│   ├── updatepackage.php
│   ├── updatesubcategory.php
│   ├── loginform.php
│   └── logout.php
│
├── css/
├── images/
├── js/
│
├── index.php
├── category.php
├── subcat.php
├── detail.php
├── enquiry.php
├── function.php
└── top.php
```

---

## ⚙️ Installation & Setup

### 1. Clone or Download the Project

```bash
git clone https://github.com/your-username/travel-management-system.git
```

Or copy the project folder into:

```text
htdocs/
```

of your XAMPP installation.

---

### 2. Create Database

Open phpMyAdmin and create a database:

```sql
travel
```

---

### 3. Import Database

Import the provided SQL file into MySQL.

```text
travel.sql
```

---

### 4. Configure Database Connection

Open:

```php
function.php
```

Update credentials if needed:

```php
$cn=mysqli_connect(
    "localhost",
    "root",
    "",
    "travel"
);
```

---

### 5. Start Server

Start:

* Apache
* MySQL

using XAMPP Control Panel.

---

### 6. Run Project

Open browser and visit:

```text
http://localhost/travel/travel/index.php
```

---

## 📸 Screens Available

* Home Page
* About Us Section
* Travel Categories
* Tour Packages
* Package Details
* Enquiry Form
* Admin Dashboard
* Package Management
* Customer Enquiry Management

---

## 🗄️ Database Tables

The system uses tables similar to:

* category
* subcategory
* package
* enquiry
* user

---

## 🔐 Admin Functions

* Manage Categories
* Manage Subcategories
* Manage Packages
* Manage Users
* View and Update Enquiries
* Monitor Website Content

---

## 🎯 Future Enhancements

* User Registration & Login
* Online Booking System
* Payment Gateway Integration
* Email Notifications
* Package Reviews & Ratings
* Search and Filter Functionality
* Mobile Application Support

---

## 👨‍💻 Author

**Tanish Negi**

B.Tech Computer Science & Engineering

### Project Type

Academic Mini Project / Travel Management System

---

## 📄 License

This project is developed for educational and learning purposes. Feel free to modify and enhance it according to your requirements.
