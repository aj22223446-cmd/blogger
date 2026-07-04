# Blog API

A RESTful Blog Application built with **Java**, **Spring Boot**, and **PostgreSQL**. This project allows users to register, authenticate, create blog posts, manage their content, and interact through comments.

## Project Overview

The Blog API is designed to provide a secure and scalable backend for a blogging platform. It follows a layered architecture using Spring Boot and exposes REST APIs for client applications.

## Features

- User registration
- User authentication (Login)
- Secure password encryption
- Create blog posts
- View all blog posts
- View a single blog post
- Update blog posts
- Delete blog posts
- Add comments to posts
- Manage user profiles
- Input validation
- Global exception handling
- PostgreSQL database integration

## Technologies Used

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- PostgreSQL
- Maven
- Hibernate
- Lombok
- Bean Validation
- IntelliJ IDEA
- Postman
- Git & GitHub

## Project Structure

```
blog-api
│
├── src
│   ├── main
│   │   ├── java
│   │   │   ├── controller
│   │   │   ├── service
│   │   │   ├── repository
│   │   │   ├── entity
│   │   │   ├── dto
│   │   │   ├── config
│   │   │   ├── security
│   │   │   ├── exception
│   │   │   └── BlogApplication.java
│   │   └── resources
│   │       └── application.properties
│   └── test
└── pom.xml
```

## Database

Database: **PostgreSQL**

Database Name:ecomerse_db

## Getting Started

### Clone the Repository

bash
git clone https://github.com/aj22223446-cmd/Java2_Group6_Blog

### Navigate into the Project

```bash
cd blog-api
```

### Configure Database

Edit `application.properties`.

```properties
spring.application.name=blog

spring.datasource.url=jdbc:postgresql://localhost:5432/ecommerce_db
spring.datasource.username=postgres
spring.datasource.password=jallow
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.properties.hibernate.format_sql=true
```

### Run the Application

Using IntelliJ IDEA:

- Open the project.
- Wait for Maven dependencies to download.
- Run `BlogApplication.java`.

Or use Maven:
bash
mvn spring-boot:run

The application will start on:

```
http://localhost:8080
```

## API Endpoints

### Authentication

| Method | Endpoint |
|---------|----------|
| POST | /api/auth/register |
| POST | /api/auth/login |

### Posts

| Method | Endpoint |
|---------|----------|
| GET | /api/posts |
| GET | /api/posts/{id} |
| POST | /api/posts |
| PUT | /api/posts/{id} |
| DELETE | /api/posts/{id} |

### Comments

| Method | Endpoint |
|---------|----------|
| POST | /api/posts/{id}/comments |
| GET | /api/posts/{id}/comments |
| DELETE | /api/comments/{id} |

## Testing

Use **Postman** to test the REST API endpoints.

## Future Improvements

- JWT Authentication
- Role-Based Access Control
- Image Uploads
- Categories and Tags
- Search and Filtering
- Pagination
- Email Verification
- Password Reset
- API Documentation with Swagger/OpenAPI
- Docker Support
- CI/CD Pipeline

## Contributors

This project is being developed by group 6 members.Computer Programming 2.

## License

This project is intended for educational purposes.
