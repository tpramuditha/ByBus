# 🚌 ByBus – Bus Booking Platform

**A Web-Based Bus Reservation and Management System**

ByBus is a web-based bus booking platform designed to simplify bus reservations and administrative operations. It allows passengers to search for available buses, view schedules, reserve seats, and track their booking history. Administrators can manage users, buses, timetables, and reservations through a centralized dashboard.

---

## ✨ Key Features

### 👤 Passenger Features

- User Registration and Login
- Secure User Authentication
- Search Buses by Departure and Destination
- View Available Bus Timetables
- Reserve Bus Seats
- View Previous Booking History
- Track Booking Status

### 🛠️ Administrator Features

- Admin Dashboard with System Statistics
- User Management
- Bus Management
- Timetable Management
- Booking Management
- Approve and Cancel Reservations
- Centralized Management Interface

### 🔐 Security Features

- Spring Security Authentication
- Role-Based Access Control
- Password Encryption
- Protected API Endpoints
- Separate Passenger and Administrator Access

---

## 🛠️ Technology Stack

| Component       | Technology               |
| --------------- | ------------------------ |
| Backend         | Java, Spring Boot        |
| Frontend        | HTML, CSS, JavaScript    |
| Database        | MySQL                    |
| Security        | Spring Security          |
| API             | REST API                 |
| Server          | Apache Tomcat (Embedded) |
| IDE             | IntelliJ IDEA            |
| Version Control | Git & GitHub             |

---

## 🏗️ System Architecture

The application follows a Three-Tier Architecture.

```text
        Presentation Layer
       (HTML, CSS, JavaScript)
                |
                | REST API
                |
        Application Layer
          (Spring Boot)
                |
         Spring Security
                |
                |
           Data Layer
             (MySQL)
```

**Architecture Layers:**

1. **Presentation Layer:** Handles user interactions and displays application interfaces.
2. **Application Layer:** Handles business logic, REST API operations, and authentication.
3. **Data Layer:** Stores and manages users, buses, timetables, and booking information.

---

## 🖥️ Application Screenshots

Add your actual application screenshots to a `screenshots` folder in the repository.

Suggested screenshots:

| Screenshot          | Description                    |
| ------------------- | ------------------------------ |
| Login               | User authentication interface  |
| Registration        | New user registration          |
| Passenger Dashboard | Passenger overview             |
| Bus Search          | Search available bus schedules |
| Booking History     | View previous reservations     |
| Admin Dashboard     | Administrative overview        |
| Manage Users        | User administration            |
| Manage Buses        | Bus administration             |
| Manage Timetables   | Schedule administration        |
| Manage Bookings     | Reservation administration     |

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Java JDK
- IntelliJ IDEA
- MySQL Server
- Maven
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/tpramuditha/By-Bus.git
```

### 2. Open the Project

Open the cloned project using IntelliJ IDEA.

### 3. Configure the Database

Create a MySQL database for the application.

```sql
CREATE DATABASE bybus;
```

Configure your database connection in the Spring Boot `application.properties` file.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bybus
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
```

Use the database settings and schema expected by your project.

### 4. Run the Application

Run the Spring Boot application from IntelliJ IDEA.

Alternatively, if the project uses the Maven wrapper:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

Open the application using the local URL configured by the project.

---

## 🚀 Future Improvements

- Online Payment Integration
- Real-Time Seat Availability
- Email and SMS Booking Notifications
- Live Bus Tracking
- Cloud Deployment
- Mobile Application Integration

---

⭐ **Thank you for visiting the ByBus project repository!**
