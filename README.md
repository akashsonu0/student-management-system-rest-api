# 🎓 Student Management System REST API

A Spring Boot REST API project for managing student records using CRUD operations. This project follows a clean layered architecture with Spring Boot, Spring Data JPA, MySQL, Bean Validation, Exception Handling, and Swagger OpenAPI documentation.

---

## 🚀 Features

* ➕ Create Student
* 📋 Get All Students
* 🔍 Get Student By ID
* ✏️ Update Student
* ❌ Delete Student
* ✅ Input Validation
* ⚠️ Global Exception Handling
* 📖 Swagger API Documentation
* 🗄️ MySQL Database Integration
* 🏗️ Layered Architecture (Controller → Service → Repository)

---

## 🛠️ Tech Stack

* Java 21
* Spring Boot
* Spring Web
* Spring Data JPA
* MySQL
* Hibernate
* Maven
* Lombok
* Bean Validation
* Swagger OpenAPI

---

## 📂 Project Structure

```text
src
└── main
    ├── java
    │   └── in.pwskills.akash
    │       ├── model
    │       ├── repo
    │       ├── service
    │       ├── restcontroller
    │       ├── exception
    │       ├── handler
    │       ├── Application.java
    │       └── ServletInitializer.java
    │
    └── resources
        └── application.properties
```

---

## 📌 REST API Endpoints

| Method | Endpoint                      | Description       |
| ------ | ----------------------------- | ----------------- |
| POST   | `/v1/api/student/create`      | Create Student    |
| GET    | `/v1/api/student/all`         | Get All Students  |
| GET    | `/v1/api/student/find/{id}`   | Get Student By ID |
| PUT    | `/v1/api/student/modify`      | Update Student    |
| DELETE | `/v1/api/student/remove/{id}` | Delete Student    |

---

## 🗄️ Database Configuration

Configure your MySQL database inside:

```properties
application.properties
```

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=your_password
```

---

## ▶️ Run the Project

Clone the repository

```bash
git clone https://github.com/akashsonu0/student-management-system-rest-api.git
```

Move into project directory

```bash
cd student-management-system-rest-api
```

Run the application

```bash
mvn spring-boot:run
```

Application will start on

```text
http://localhost:9999
```

---

## 📖 Swagger Documentation

Open your browser and visit

```text
http://localhost:9999/swagger-ui-custom.html
```

---

## 🧪 Sample JSON

```json
{
    "stdName": "Akash",
    "stdGen": "Male",
    "stdCourse": "Computer Science",
    "stdAddr": "Rohtak Haryana"
}
```

---

## ✨ Project Highlights

* Layered Architecture
* Clean REST API Design
* Validation using Jakarta Validation
* Global Exception Handling
* ResponseEntity Usage
* Swagger Documentation
* JPA Repository
* MySQL Integration

---

## 👨‍💻 Author

**Akash Sonu**

B.Tech CSE Student

Maharshi Dayanand University, Rohtak

GitHub: https://github.com/akashsonu0

LinkedIn: [www.linkedin.com/in/akash-sonu-99698628a](http://www.linkedin.com/in/akash-sonu-99698628a)
