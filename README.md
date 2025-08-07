# 📮 Spring Boot Feedback API

A **clean, minimal REST API** to:
- ✅ Submit feedback (`POST /feedback`)
- ✅ View all feedback (`GET /feedback`)

Built using **Java 21, Spring Boot 3.5.4, Maven 3.9.11, and PostgreSQL 14**.

---

## 🛠️ Tech Stack
- Java 21
- Spring Boot 3.5.4
- Spring Data JPA
- PostgreSQL 14
- Maven 3.9.11
- JUnit (with Mockito)
- cURL for API testing
---
## 🛠️ How to Run
```bash
mvn spring-boot:run
```

## 🧪 Running Tests
```bash
mvn test
```

## ✅ API Endpoints

### ➡️ Submit Feedback
- **Endpoint:** `POST /feedback`
- **Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "This is a feedback message."
}
```
- **Using cURL:**
```bash
curl -X POST http://localhost:8080/feedback \
-H "Content-Type: application/json" \
-d '{"name":"John Doe","email":"john@example.com","message":"This is a feedback message."}'
```

### ➡️ Retrieve All Feedback
- **Endpoint:** `GET /feedback`
- **Using cURL:**
```bash
curl http://localhost:8080/feedback
```

## 🗄️ Database
- PostgreSQL with `feedbackdb` database
- Uses `spring.jpa.hibernate.ddl-auto=update` to auto-create the table.

---