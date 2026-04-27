# 🛍️ TrendiFy — Online Fashion Store

A full-stack e-commerce fashion store built with **React + Spring Boot + MySQL**.

---

## 📸 Screenshots

<table>
<tr>
<td align="center">

### 🛒 Products Page

Displays all available products

<img src="trendify-frontend/screenshots/products.png" width="400"/>

</td>
<td align="center">

### 👁️ Customer View

User-friendly browsing interface

<img src="trendify-frontend/screenshots/customerview.png" width="400"/>

</td>
</tr>

<tr>
<td align="center">

### 🛍️ Cart Page

Selected items with total price

<img src="trendify-frontend/screenshots/cart.png" width="400"/>

</td>
<td align="center">

### 🧾 Checkout Page

Enter details & place order

<img src="trendify-frontend/screenshots/checkout.png" width="400"/>

</td>
</tr>

<tr>
<td align="center">

### 🧑‍💼 Admin Dashboard

Overview of system activity

<img src="trendify-frontend/screenshots/admindashboard.png" width="400"/>

</td>
<td align="center">

### 📦 Product Management

Manage products easily

<img src="trendify-frontend/screenshots/adminproductmanagement.png" width="400"/>

</td>
</tr>

<tr>
<td align="center">

### 🏬 Inventory Management

Control stock levels

<img src="trendify-frontend/screenshots/admininventorymanagement.png" width="400"/>

</td>
<td align="center">

### 🛡️ Super Admin Dashboard

Full system control

<img src="trendify-frontend/screenshots/superadmindashboard.png" width="400"/>

</td>
</tr>

<tr>
<td align="center">

### 👥 Admin Management

Manage admin accounts

<img src="trendify-frontend/screenshots/superadmin-adminmanagement.png" width="400"/>

</td>
<td align="center">

### 📊 Analytics

View system insights

<img src="trendify-frontend/screenshots/superadmin-analytics.png" width="400"/>

</td>
</tr>

<tr>
<td align="center">

### 📂 Category Management

Manage categories

<img src="trendify-frontend/screenshots/superadmin-categorymanagement.png" width="400"/>

</td>
<td align="center">

### 📦 Order Management

Track all orders

<img src="trendify-frontend/screenshots/superadmin-ordermngment.png" width="400"/>

</td>
</tr>

<tr>
<td align="center">

### 👤 User Management

Manage platform users

<img src="trendify-frontend/screenshots/superadmin-usersmanagement.png" width="400"/>

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

Frontend: React 18, Bootstrap 5, React Router v6
Backend: Spring Boot 3.2, Java 17, Spring Data JPA
Database: MySQL
Auth: JWT (JSON Web Token)

---

## 👥 User Roles

Super Admin — Manage admins, categories, analytics
Admin — Manage products, images, orders, inventory
Customer — Browse, cart, checkout, order history

---

## 🚀 Getting Started

### 1. Clone

```bash
git clone https://github.com/Nishant200530/trendify.git
cd trendify
```

### 2. Database

```sql
CREATE DATABASE trendify_db;
```

### 3. Update application.properties

```properties
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

### 4. Run Backend

```bash
# Mac/Linux
cd trendify-backend && ./mvnw spring-boot:run

# Windows
cd trendify-backend && mvnw.cmd spring-boot:run
```

### 5. Run Frontend

```bash
cd trendify-frontend
npm install
npm start
```

---

## 🔑 Default Credentials

| Role        | Email                                                     | Password       |
| ----------- | --------------------------------------------------------- | -------------- |
| Super Admin | [superadmin@trendify.com](mailto:superadmin@trendify.com) | SuperAdmin@123 |
| Admin       | [admin@trendify.com](mailto:admin@trendify.com)           | Admin@123      |

---

## 👨‍💻 Author

**Nishant Mahajan**
