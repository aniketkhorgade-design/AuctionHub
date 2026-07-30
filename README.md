# 🛒 Online Auction System

A full-stack web application designed to manage online auctions, developed using **Spring Boot**, **MySQL**, and **HTML/CSS/JavaScript**. The platform provides secure authentication, role-based user access, auction management, bidding functionality, and bid tracking in an efficient and user-friendly environment.

---

## 🚀 Features

- 🔐 Secure authentication for Admin, Seller, and Bidder accounts
- 👨‍💼 Admin dashboard to manage auctions by extending or closing them
- 🛍️ Seller portal to create, update, and manage auction listings
- 💰 Bidder interface for placing bids and viewing previous bid history
- ⏳ Automatic auction expiration with winner selection logic
- 📊 Role-based authorization to ensure secure access and maintain data integrity

---

## 🛠️ Tech Stack

| Layer | Technology |
|--------|------------|
| Backend | Java, Spring Boot |
| Database | MySQL with Spring Data JPA (Hibernate) |
| Frontend | HTML, CSS, JavaScript |
| Security | BCrypt Password Encoding |
| Tools | Git, GitHub, IntelliJ IDEA / VS Code |

---

## 📁 Project Structure

```text
src/
├── main/
│   ├── java/com/auction/
│   │   ├── controller/
│   │   ├── model/
│   │   ├── repository/
│   │   └── service/
│   │
│   └── resources/
│       ├── static/
│       │   ├── html/
│       │   ├── css/
│       └── application.properties
```

---

## ⚙️ Installation & Setup

1. Clone the repository

```bash
git clone https://github.com/aniketkhorgade-design/AuctionHub.git
```

2. Update the **application.properties** file with your MySQL database configuration.

3. Start the Spring Boot application using Maven:

```bash
mvn spring-boot:run
```

or execute the project directly from your preferred IDE.

4. Open the application in your browser:

```text
http://localhost:8080/html/login.html
```

---

## 🧪 Sample Admin Credentials

```text
Username: admin
Password: 1234
```

---

## 📌 Future Enhancements

- ✅ Email notifications for auction winners
- ✅ Pagination support for auction listings
- ✅ Real-time bidding using WebSocket
- ✅ Responsive design for mobile devices

---

## 🙌 Author

**Aniket Khorgade**
