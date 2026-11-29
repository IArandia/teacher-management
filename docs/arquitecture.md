# Technical Architecture — Teacher Management System

## 1. Overview

Teacher Management System is a console-based application developed in Java. It allows users to manage teacher information and stores the data in a PostgreSQL database.

The application follows a **Layered Architecture** to separate responsibilities and organize the different components of the system.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Java | Application development |
| JDBC | Database connectivity and SQL execution |
| PostgreSQL | Relational database management system |
| PostgreSQL JDBC Driver | Enables communication between Java and PostgreSQL |

## 3. Architecture Pattern

The application follows a Layered Architecture composed of the following components:

### 3.1 Presentation Layer

Responsible for interacting with the user through the console.

**Main component:**
- `App`: Handles user interaction and communicates with the service layer.

### 3.2 Service Layer

Responsible for application operations and business logic related to teacher management.

**Main component:**
- `TeacherService`: Handles teacher-related operations and business rules.

### 3.3 Repository Layer

Responsible for data access and communication with the database.

**Main component:**
- `TeacherRepository`: Handles database operations related to teacher data using JDBC.

### 3.4 Database

PostgreSQL is used to persist application data.

The database contains the following tables:
- `Teacher`
- `School`

## 4. Domain Model

The application includes the following domain entities:

- `Teacher`: Represents a teacher and contains their information.
- `School`: Represents a school and its information.

These entities are used by the application components to represent the main concepts of the system.

## 5. Persistence Technology

The application uses JDBC (Java Database Connectivity) to communicate with PostgreSQL.

JDBC provides the API required to establish database connections, execute SQL statements and retrieve query results.

The PostgreSQL JDBC Driver is used to enable communication between the Java application and the PostgreSQL database.

## 6. Connection Management

The application will use a **connection-per-operation** strategy.

A database connection will be established when a data access operation is required and closed when the operation is completed.

This approach was selected because the application is a small console-based system with no current requirement for handling multiple concurrent users.

It also keeps connection management simple and allows explicit control over database resources through JDBC.

## 7. Component Interaction

The main communication flow is:

1. The user interacts with the application through the Presentation Layer.
2. The Presentation Layer sends requests to the Service Layer.
3. The Service Layer applies the relevant business logic and requests data operations from the Repository Layer.
4. The Repository Layer uses JDBC to execute SQL statements against PostgreSQL.
5. The operation result is returned through the layers to the Presentation Layer.

## 8. Architecture Diagram

The component interaction and architectural organization are represented in the architecture diagram.