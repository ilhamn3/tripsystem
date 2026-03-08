# TripSystem

TripSystem is a **tour and travel management system** built using **Java Spring Boot**.  
It helps manage core travel operations such as bookings, users, vehicles, guide schedules, payments, and customer feedback in a structured web-based system.

---

## Features

- User management
- Booking management
- Payment management
- Vehicle management
- Vehicle assignment management
- Guide schedule management
- Feedback management
- JSP-based web views
- Modular feature-based project structure

---

## Tech Stack

- **Java 17**
- **Spring Boot**
- **Spring Web**
- **Spring Data JPA**
- **MySQL**
- **JSP / JSTL**
- **Maven**
- **Tomcat Embed Jasper**
- **JavaScript**

---

## Project Structure

```text
tripsystem
├── .mvn/
├── out/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── tripsystem/
│   │   │               ├── TripSystemApplication.java
│   │   │               └── features/
│   │   │                   ├── booking_management/
│   │   │                   ├── feedback_management/
│   │   │                   ├── guide_schedule_management/
│   │   │                   ├── payment_management/
│   │   │                   ├── user_management/
│   │   │                   ├── vehicle_assigment_management/
│   │   │                   └── vehicle_management/
│   │   ├── resources/
│   │   └── webapp/
│   │       ├── WEB-INF/
│   │       │   └── views/
│   │       └── js/
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── tripsystem/
├── web/
├── web2/
├── web3/
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
