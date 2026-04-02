\#  Finance Data Processing Backend



\##  Overview

This project is a Spring Boot backend system designed for managing financial records with role-based access control and JWT authentication.



Finance dashboard backend where different users (Admin, Analyst, Viewer) interact with financial data based on their permissions.



\---



\##  Tech Stack



\- Java (Spring Boot)

\- Spring Security (JWT Authentication)

\- Oracle Database

\- Spring Data JPA (Hibernate)

\- Maven

\- Swagger (OpenAPI)

\- Junit


\---



\##  Features



\###  User \& Role Management

\- Users have roles:

&#x20; - ROLE\_ADMIN

&#x20; - ROLE\_ANALYST

&#x20; - ROLE\_VIEWER

\- Role-based access enforced using Spring Security



\---



\###  Authentication

\- JWT-based authentication

\- Secure login API

\- Token required for protected APIs



\---



\###  Financial Records

\- Create, Read, Update, Delete (CRUD)

\- Fields:

&#x20; - Amount

&#x20; - Type (income / expense)

&#x20; - Category

&#x20; - Date

&#x20; - Notes

&#x20; - Isdeleted



\---



\###  Dashboard APIs

\- Total Income

\- Total Expense

\- Net Balance



\---



\###  Access Control



| Role     | Permissions |

|----------|------------|

| ADMIN    | Full access (CRUD + Users) |

| ANALYST  | View records + dashboard |

| VIEWER   | View dashboard only |



\---



\##  Project Structure

com.finance

│

├── controller → REST APIs

├── service → Business logic

├── repository → Database layer

├── entity → JPA entities

├── security → JWT + Security config

├── config → Swagger configuration

===

\---



\##  Setup Instructions



\### 1. Clone the repository

```bash

git clone

cd finance-backend

2\. Configure Database (Oracle)



Update application.properties:



spring.datasource.url=jdbc:oracle:thin:@localhost:1521:xe

spring.datasource.username=your\_username

spring.datasource.password=your\_password



spring.jpa.hibernate.ddl-auto=update

spring.jpa.show-sql=true

3\. Run Application

mvn spring-boot:run



API Documentation (Swagger)



Open:



http://localhost:8080/swagger-ui/index.html



Authentication Flow

Call:

POST /auth/login

Get JWT token

Click Authorize in Swagger

Enter:

Bearer <token>

Access secured APIs



&#x20;API Endpoints

Auth APIs

POST /auth/login

POST /auth/register

User APIs

PUT /users/{id}/status
PUT /users/{id}/role
GET /users
POST /users
GET /users/{id}

POST /auth/register


&#x20;Record APIs

GET    /records

POST   /records

PUT    /records/{id}

DELETE /records/{id}

GET    /records/type

GET    /records/date-range

&#x20;Dashboard APIs

GET /dashboard/summary

&#x20;Testing

Use Swagger UI

Or Postman

Add header:

Authorization: Bearer <token>





