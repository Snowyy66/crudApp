# 🚀 Fullstack CRUD Application

A simple and clean Full Stack CRUD (Create, Read, Update, Delete) application built using **Spring Boot**, **React**, and **MySQL**.

---

## 🧠 Tech Stack

### 🔹 Backend
- Spring Boot
- Spring Data JPA
- REST APIs

### 🔹 Frontend
- React.js
- Axios

### 🔹 Database
- MySQL

---

## ⚙️ Features

- ➕ Create new records  
- 📄 View all records  
- ✏️ Update existing records  
- ❌ Delete records  
- 🔗 REST API integration between frontend and backend  

---

## 📁 Project Structure
crudApp/
├── fullstack-backend-master/
│   ├── src/main/java/com/codewitharjun/fullstackbackend/
│   │   ├── controller/
│   │   │   └── UserController.java
│   │   ├── exception/
│   │   │   ├── UserNotFoundAdvice.java
│   │   │   └── UserNotFoundException.java
│   │   ├── model/
│   │   │   └── User.java
│   │   ├── repository/
│   │   │   └── UserRepository.java
│   │   └── FullstackBackendApplication.java
│   ├── src/main/resources/
│   │   └── application.properties
│   ├── src/test/java/
│   └── pom.xml
├── fullstack-frontend-master/
│   ├── public/
│   ├── src/
│   │   ├── layout/
│   │   │   └── Navbar.js
│   │   ├── pages/
│   │   │   └── Home.js
│   │   ├── users/
│   │   │   ├── AddUser.js
│   │   │   ├── EditUser.js
│   │   │   └── ViewUser.js
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
└── README.md
