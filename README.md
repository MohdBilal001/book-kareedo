# 📚 Book Kareedo — Online Book Store

<div align="center">

**A full-featured Java EE web application for browsing, ordering, and managing books online.**

</div>

---

## 📖 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [Getting Started](#-getting-started)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 About the Project

**Book Kareedo** is a Java EE-based Online Book Store web application that allows users to register, browse books by category, add them to a cart, place orders, and manage their profiles. Admins can add and manage the book inventory.

Built using classic enterprise Java technologies — **JSP**, **Java Beans**, **EJB**, and **Oracle Database** — this project demonstrates a complete end-to-end web application architecture.

---

## ✨ Features

### 👤 User Side
- 🔐 User Registration & Login / Logout
- 📚 Browse Books by Category
- 🔍 Search / Query Books
- 🛒 Add to Cart & Place Orders
- 📦 View Order History & Order Items
- 👤 Update Profile / Change Password
- ❌ Cancel / Delete Orders

### 🛠️ Admin Side
- ➕ Add New Books to the Store
- 📋 List All Available Books

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, JSP (JavaServer Pages) |
| Backend | Java Beans, EJB (Enterprise JavaBeans) |
| Database | Oracle Database XE |
| App Server | Apache Tomcat 9.x |
| EJB Server | WebLogic (for Order module) |
| Build Tool | Ant (`build.xml`) |
| Language | Java 8 |

---

## 📁 Project Structure

```
Online Book Store/
│
├── 📄 login.html              # Login page
├── 📄 register.html           # Registration page
├── 📄 home.jsp                # Home page after login
├── 📄 browsebooks.jsp         # Browse books by category
├── 📄 querybooks.jsp          # Search books
├── 📄 listbooks.jsp           # List all books
├── 📄 addbook.jsp             # Admin - Add new book
├── 📄 orderitems.jsp          # View items in an order
├── 📄 ordershistory.jsp       # View past orders
├── 📄 deleteorder.jsp         # Cancel an order
├── 📄 changeprofile.html      # Profile update form
├── 📄 changeprofile.jsp       # Profile update logic
├── 📄 logout.jsp              # Logout handler
│
├── 📁 WEB-INF/
│   ├── web.xml                # Web deployment descriptor
│   ├── 📁 classes/obs/
│   │   ├── User.java          # User Bean
│   │   ├── Cart.java          # Shopping Cart Bean
│   │   ├── Customer.java      # Customer Bean
│   │   └── Item.java          # Item Bean
│   └── 📁 lib/
│       └── order_client.jar   # EJB client library
│
├── 📁 order/                  # EJB Module (WebLogic)
│   ├── OrderBean.java         # EJB Order Bean
│   ├── Order.java             # Order Remote Interface
│   ├── OrderHome.java         # EJB Home Interface
│   ├── build.xml              # Ant build script
│   └── ejb-jar.xml            # EJB deployment descriptor
│
└── 📄 tables.txt              # Oracle DB setup SQL script
```

---

## 🗄️ Database Schema

```sql
-- Users Table
CREATE TABLE users (
    userid  NUMBER(5) PRIMARY KEY,
    uname   VARCHAR2(20) NOT NULL UNIQUE,
    pwd     VARCHAR2(10),
    email   VARCHAR2(30) UNIQUE,
    address VARCHAR2(100),
    phone   VARCHAR2(20)
);

-- Books Table
CREATE TABLE books (
    isbn   NUMBER(10) PRIMARY KEY,
    title  VARCHAR2(30),
    author VARCHAR2(50),
    pub    VARCHAR2(10),
    cat    VARCHAR2(5),
    price  NUMBER(5)
);

-- Orders Table
CREATE TABLE orders (
    ordid    NUMBER(5) PRIMARY KEY,
    userid   NUMBER(5) REFERENCES users(userid),
    orddate  DATE,
    totamt   NUMBER(6),
    status   CHAR(1)
);

-- Order Items Table
CREATE TABLE orderitem (
    ordid  NUMBER(5) REFERENCES orders(ordid),
    isbn   NUMBER(10) REFERENCES books(isbn),
    price  NUMBER(5),
    qty    NUMBER(3),
    PRIMARY KEY (ordid, isbn)
);
```

---

## 🚀 Getting Started

### Prerequisites

- Java JDK 8+
- Apache Tomcat 9.x
- Oracle Database XE
- Oracle JDBC Driver (`ojdbc8.jar`)
- IntelliJ IDEA Ultimate (recommended)

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/MohdBilal001/book-kareedo.git
cd book-kareedo
```

**2. Set up Oracle Database**
```sql
-- Run tables.txt in Oracle SQL Developer
-- Creates user, tables, and inserts sample data
```

**3. Add JDBC Driver**

Place `ojdbc8.jar` inside `WEB-INF/lib/`

**4. Configure DB Connection**

Update connection string in Java files if needed:
```java
Connection con = DriverManager.getConnection(
    "jdbc:oracle:thin:@localhost:1521:XE", "obs", "obs"
);
```

**5. Deploy on Tomcat**

- Open in IntelliJ IDEA → Configure Tomcat → Deploy
- Or copy the project to `tomcat/webapps/` folder

**6. Access the App**
```
http://localhost:8080/book-kareedo/login.html
```

### Default Login Credentials

| Username | Password |
|----------|----------|
| `scott`  | `tiger`  |
| `mike`   | `tyson`  |

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 👨‍💻 Author

**Mohd Bilal**
- GitHub: [@MohdBilal001](https://github.com/MohdBilal001)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">
  Made with ❤️ by <a href="https://github.com/MohdBilal001">Mohd Bilal</a>
</div>
