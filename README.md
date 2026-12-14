# College Management System

A desktop-based College Management System developed using **Java Swing and MySQL** to simplify and organize essential college administration and academic activities.

## Project Overview

The College Management System is designed to manage important college operations through a user-friendly desktop application. It provides a centralized platform for maintaining student and faculty records, managing subjects, tracking attendance, recording marks, and generating academic reports.

The application uses Java Swing for its graphical user interface and MySQL for database management, with XAMPP and phpMyAdmin for local database administration.

## Features

- **Student Management**
  - Add and manage student records.
  - View and maintain student information.

- **Faculty Management**
  - Manage faculty profiles and information.
  - Maintain faculty-related records.

- **Subject Management**
  - Add and manage subjects.
  - Assign subjects to faculty members.

- **Attendance Management**
  - Record student attendance.
  - View attendance reports.

- **Marks Management**
  - Enter and manage examination marks.
  - Generate student marksheets and academic reports.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java | Application development |
| Java Swing | Graphical User Interface |
| MySQL | Relational database |
| JDBC | Java database connectivity |
| XAMPP | Local server and MySQL environment |
| phpMyAdmin | Database administration |
| IntelliJ IDEA | Development environment |

## Project Structure

```text
College-Management-System/
│
├── assets/
├── database/
│   └── collegedata.sql
│
├── jar files/
│   ├── mysql-connector-java-5.1.38.jar
│   └── rs2xml.jar
│
├── src/
├── Students Profile pic/
├── Faculities Profile pic/
├── D Y PATIL LOGO.jpeg
├── .gitignore
└── README.md
```

## Prerequisites

Make sure the following software is installed:

- Java Development Kit (JDK)
- XAMPP Control Panel
- IntelliJ IDEA (or another Java IDE)

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/nikitajadhav-01/College-Management-System.git
```

### 2. Open the Project

Open the cloned project folder in IntelliJ IDEA.

### 3. Configure XAMPP

1. Open XAMPP Control Panel.
2. Start the **Apache** and **MySQL** services.
3. Open phpMyAdmin:

   `http://localhost/phpmyadmin`

### 4. Import the Database

1. Create the database required by the application.
2. Select the database in phpMyAdmin.
3. Open the Import tab.
4. Choose `database/collegedata.sql`.
5. Click Import to execute the SQL file.

### 5. Configure Database Connectivity

Update the database connection settings in the Java source code according to your local MySQL configuration.

Example JDBC connection format:

```java
String url = "jdbc:mysql://localhost:3306/your_database_name";
String username = "root";
String password = "";
```

Update the database name, username, and password according to your XAMPP/MySQL configuration.

### 6. Add Required Dependencies

Add the following JAR files from the `jar files/` directory to the project dependencies:

- `mysql-connector-java-5.1.38.jar`
- `rs2xml.jar`

### 7. Run the Application

Build the project and run its main application class from your Java IDE.

## Database

The application uses MySQL to store college-related information, including student, faculty, subject, attendance, and academic records.

A sample SQL database file is included in the repository for setup and testing.

## Future Enhancements

- Role-based authentication and access control.
- Improved dashboard and user interface.
- Advanced academic analytics and reporting.
- Enhanced validation and error handling.
- Additional administrative features.

## Author

**Nikita Jadhav**

GitHub: [nikitajadhav-01](https://github.com/nikitajadhav-01)

---

If you find this project useful, feel free to ⭐ the repository.