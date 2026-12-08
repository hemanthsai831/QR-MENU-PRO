# 🍽️ QR Menu Pro – Smart Restaurant Management System

## 📌 Project Overview

**QR Menu Pro** is a web-based restaurant management application designed to simplify the food ordering process using QR code technology.

Instead of using traditional paper menus, customers can scan a QR code placed on their restaurant table to view the digital menu, select food items, add them to their cart, place orders, and receive their bills.

The application also helps restaurant staff manage menu items, prices, and customer orders efficiently.

## ✨ Features

- **QR Code Scanning:** Customers can access the digital menu by scanning a table QR code.
- **Digital Menu:** Displays available food items with names, prices, and details.
- **Add to Cart:** Customers can select food items and add them to their cart.
- **Quantity Management:** Increase or decrease the quantity of selected items.
- **Order Placement:** Customers can place orders through the application.
- **Bill Generation:** Automatically calculates the total amount based on selected items.
- **Menu Management:** Restaurant staff can manage food items and their prices.
- **Database Integration:** Stores menu details and order information securely.
- **Responsive Design:** Provides a user-friendly interface across different devices.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the application |
| CSS3 | Styling and responsive design |
| JavaScript | Cart management, quantity updates, and calculations |
| PHP | Backend processing and server-side validation |
| MySQL | Database management |

## ⚙️ System Workflow

1. The restaurant generates a QR code for each table.
2. Customers scan the QR code using their smartphones.
3. The digital menu opens in the browser.
4. Customers browse food items and select their preferred dishes.
5. Selected items are added to the shopping cart.
6. Customers confirm and place their orders.
7. PHP processes the order and validates the information.
8. MySQL stores the order details.
9. The application calculates and displays the final bill.

## 📂 Project Structure

```text
QR-Menu-Pro/
│
├── index.php
├── menu.php
├── cart.php
├── order.php
├── bill.php
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── images/
│   └── food-images/
│
├── database/
│   └── qr_menu.sql
│
└── README.md
```

*Note: Update the folder structure according to your actual project files.*

## 🚀 Installation and Setup

### Prerequisites

- XAMPP Server
- PHP
- MySQL
- Web Browser
- Code Editor (VS Code recommended)

### Steps to Run the Project

**1. Clone the Repository**

```bash
git clone https://github.com/your-username/QR-Menu-Pro.git
```

**2. Move the Project**

Copy the project folder into the XAMPP `htdocs` directory.

**3. Start XAMPP**

Start the following services:
- Apache
- MySQL

**4. Create the Database**

- Open `http://localhost/phpmyadmin`
- Create a database named `qr_menu`.
- Import the SQL file from the database folder.

**5. Configure Database Connection**

Update your PHP database connection file with your local MySQL credentials.

**6. Run the Application**

Open your browser and visit:

```text
http://localhost/QR-Menu-Pro/
```

## 🎯 Objectives

- To reduce the usage of traditional paper menus.
- To make restaurant ordering faster and easier.
- To provide a digital menu accessible through QR codes.
- To simplify order management and bill generation.
- To improve the overall customer experience.

## 🔮 Future Enhancements

- Online payment gateway integration.
- Admin dashboard with sales analytics.
- Real-time order tracking.
- Customer feedback and ratings.
- Email and SMS order notifications.
- Multiple restaurant support.

## 👨‍💻 Project Information

**Project Name:** QR Menu Pro

**Project Type:** Web-Based Application

**Domain:** Web Development / Restaurant Management

**Purpose:** Digital Menu and Online Food Ordering System

## 🤝 Contribution

Contributions, suggestions, and improvements are welcome. Feel free to fork this repository and submit a pull request.

## 📄 License

This project is developed for educational and learning purposes.
