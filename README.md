# Spring Boot Employee Management System

A Spring Boot based Employee Management System implementing CRUD operations with REST APIs, MySQL database integration, JPA/Hibernate, and Unit Testing using JUnit and Mockito.

---

## Features

- Create Employee
- Get All Employees
- Get Employee By ID
- Update Employee
- Delete Employee
- REST API Architecture
- MySQL Database Integration
- Spring Data JPA
- Unit Testing using JUnit 5
- Mockito Testing
- Maven Build Tool

---

## Technologies Used

- Java 21
- Spring Boot 3
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- JUnit 5
- Mockito
- VS Code

---

## Project Structure

```bash
src
 ├── main
 │    ├── java/com/demo
 │    │      ├── controller
 │    │      ├── entity
 │    │      ├── repository
 │    │      ├── service
 │    │      ├── exception
 │    │      └── DemotestEmployeeApplication.java
 │    └── resources
 │
 └── test
      └── java/com/demo
             ├── repository
             ├── service
             └── DemotestEmployeeApplicationTests.java
```

---

## API Endpoints

### Get All Employees

```http
GET /api/employees
```

### Get Employee By ID

```http
GET /api/employees/{id}
```

### Create Employee

```http
POST /api/employees
```

Sample JSON:

```json
{
  "name": "Vedika",
  "email": "vedika@gmail.com",
  "department": "IT"
}
```

### Update Employee

```http
PUT /api/employees/{id}
```

### Delete Employee

```http
DELETE /api/employees/{id}
```

---

## Database Configuration

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## How to Run the Project

### Clone Repository

```bash
git clone https://github.com/your-username/springboot-employee-management-testing.git
```

### Open Project

Open the project in VS Code or IntelliJ IDEA.

### Run Application

```bash
mvn spring-boot:run
```

Application will run on:

```bash
http://localhost:8085
```

---

## Running Tests

Run all tests:

```bash
mvn test
```

Expected output:

```bash
BUILD SUCCESS
```

---

## Unit Testing

This project uses:

- JUnit 5
- Mockito

Tested Layers:

- Service Layer
- Repository Layer

---

## Future Improvements

- Swagger Documentation
- Spring Security
- JWT Authentication
- Docker Integration
- Microservices Architecture

---

## Author

Vedika Bokade
