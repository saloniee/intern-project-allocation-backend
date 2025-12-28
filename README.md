# Intern Project Allocation Backend

A Spring Boot backend application for managing project allocation to mentors,
secured with JWT authentication and role-based authorization.

This project demonstrates real-world backend development practices including
REST APIs, security, database integration, and clean layered architecture.

---

## 🚀 Tech Stack

- Java 21
- Spring Boot 3.5.4
- Spring Security (JWT Authentication)
- Spring Data JPA
- MySQL
- Maven
- Postman (API testing & documentation)
- Git & GitHub

---

## 🔐 Authentication & Authorization

- JWT-based authentication
- Role-based authorization
  - **ADMIN**: Create, delete, and allocate projects
  - **MENTOR**: View assigned projects
- Secured APIs require a valid Bearer token

---

## 📌 Features

- User login with JWT token generation
- Role-based API access
- Create, view, update, and delete projects
- Allocate projects to mentors with validation rules
- Exception handling with meaningful messages
- Clean layered architecture (Controller, Service, Repository, DTO, Entity)

---

## 🧪 API Testing (Postman)

All APIs can be tested using the **Postman collection** included in this repository.

📂 Location:
postman/Intern_Project_Allocation.postman_collection.json

### Steps to test:
1. Import the Postman collection
2. Call Login API to get JWT token
3. Copy the token
4. Paste it in Authorization → Bearer Token
5. Test secured APIs

---

## ⚙️ How to Run the Application

1. Clone the repository
```bash
git clone https://github.com/saloniee/intern-project-allocation-backend.git
```

Configure MySQL details in application.properties

Run the application

```bash
mvn spring-boot:run
```

Application runs on:
http://localhost:8765/

## 👩‍💻 Author

**Saloni Takwale**  
Java Backend Developer  
GitHub: https://github.com/saloniee
