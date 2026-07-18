<div align="center">

# Hotel Booking Platform

A full-stack hotel management and room-booking application built with Java, Spring Boot, React and PostgreSQL.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

</div>

## Overview

Hotel Booking Platform is a portfolio project that demonstrates the development of a complete business application: domain modelling, REST API design, authentication, relational persistence and client-server integration.

Customers can browse rooms, register, sign in, select available dates, create bookings and complete a payment workflow. Staff-facing functionality provides access to customers, employees, reviews, payments and analytical information.

## Key Features

- User registration and JWT-based authentication
- Customer and staff roles
- Room catalogue with prices and room details
- Booking creation with check-in and check-out dates
- Validation of unavailable dates and overlapping reservations
- Payment workflow connected to a newly created booking
- Customer, staff, payment and review management
- Revenue and payment analytics by period
- REST API documented with OpenAPI / Swagger
- React client integrated with the Spring Boot backend

## Architecture

```mermaid
flowchart LR
    U[User] --> R[React Client]
    R -->|HTTP / JSON| C[Spring MVC Controllers]
    C --> S[Service Layer]
    S --> J[Spring Data JPA]
    J --> P[(PostgreSQL)]
    C --> A[Spring Security + JWT]
```

The backend follows a layered structure:

```text
Controller -> Service -> Repository -> PostgreSQL
```

## Tech Stack

### Backend

- Java 21
- Spring Boot 3.5
- Spring Web / Spring MVC
- Spring Data JPA and Hibernate
- Spring Security and JWT
- Springdoc OpenAPI
- Maven
- Lombok

### Frontend

- React
- React Router
- JavaScript
- REST API integration
- Vite-based project structure

### Data

- PostgreSQL
- JPA entity relationships
- Booking availability and date-range validation

## Main Domain Areas

- Rooms
- Customers
- Bookings
- Payments
- Reviews
- Staff
- Analytics

## Project Structure

```text
Hotel/
├── src/main/java/             # Spring Boot backend
├── src/main/resources/        # Application and database configuration
├── hotel-frontend/src/        # React client
├── pom.xml                    # Maven configuration
└── README.md
```

## Getting Started

### Requirements

- JDK 21
- Maven 3.9+
- Node.js 18+
- PostgreSQL 15+

### 1. Clone the repository

```bash
git clone https://github.com/Alexsh206/Hotel.git
cd Hotel
```

### 2. Prepare PostgreSQL

Create a database named `hotel_db`, then update the local database username and password in:

```text
src/main/resources/application.yml
```

Do not commit real production credentials. For deployment, move secrets to environment variables.

### 3. Run the backend

```bash
mvn spring-boot:run
```

The API starts at:

```text
http://localhost:8080
```

### 4. Run the frontend

```bash
cd hotel-frontend
npm install
npm run dev
```

### 5. Open API documentation

```text
http://localhost:8080/swagger-ui/index.html
```

## Companion Monitoring Project

Infrastructure monitoring and observability for the hotel domain are implemented in a separate repository:

[Hotel Monitoring Platform](https://github.com/Alexsh206/hotel-monitor)

It adds Docker Compose, Prometheus, Grafana, Spring Boot Actuator and RabbitMQ-based infrastructure components.

## Project Status

This is an educational portfolio project under active improvement. Planned improvements include automated tests, environment-based configuration, CI/CD and production deployment.

## Author

**Oleksii Shaidiuk**  
Java Backend Developer  
[GitHub](https://github.com/Alexsh206) · [LinkedIn](https://www.linkedin.com/in/%D0%BE%D0%BB%D0%B5%D0%BA%D1%81%D1%96%D0%B9-%D1%88%D0%B0%D0%B9%D0%B4%D1%8E%D0%BA-2531a6329/)
