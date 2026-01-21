# Attendance Management System

A comprehensive attendance management system for educational institutions built with Java Servlets, JSP, and MySQL.

## Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [Database Schema](#database-schema)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [License](#license)

## Features

- **Admin Portal**: Manage courses, students, teachers, and generate reports
- **Teacher Portal**: Mark attendance and view class reports
- **Responsive Design**: Works on desktop and mobile devices
- **Database Integration**: Uses MySQL for persistent data storage
- **In-Memory Fallback**: Maintains functionality when database is unavailable

## System Architecture

The system follows a classic 3-tier architecture:

### Presentation Layer
- JSP pages for dynamic content rendering
- HTML, CSS, JavaScript for user interface
- Responsive design using Flexbox
- AJAX for asynchronous operations

### Business Logic Layer
- Java Servlets for request handling
- Custom DAO (Data Access Object) classes
- Model classes representing entities
- Session management for authentication

### Data Layer
- MySQL database for persistent storage
- In-memory data structures as fallback
- Connection pooling for efficient database access

### Security Features
- Session-based authentication
- Input validation and sanitization
- Secure password handling

## Technology Stack

- Java Servlets & JSP
- MySQL Database
- HTML, CSS, JavaScript
- Maven for build management
- Jetty for embedded server

## Installation

1. Clone the repository
2. Import the database schema from `database.sql`
3. Update database connection details in the code if needed
4. Build the project with Maven: `mvn clean install`
5. Run with: `mvn jetty:run`

## Database Schema

The system uses the following tables:

- `admins` - Stores admin user credentials and information
- `teachers` - Stores teacher information and credentials
- `students` - Stores student records
- `courses` - Stores course information
- `subjects` - Stores subject details
- `attendance` - Tracks attendance records
- `schedule` - Stores class schedules

The database schema is defined in the `database.sql` file.

## Usage

Access the application at `http://localhost:8084/AttendanceSystem/`

### Main Endpoints

- `/` - Main landing page
- `/register` - Registration page (supports `page` parameter for different roles)
- `/login` - Login endpoint
- `/logout` - Logout endpoint
- `/dashboard` - Role-specific dashboard
- `/attendance` - Attendance management
- `/report` - Reports section

### Registration Options

- Admin Registration: `/register?page=adminRegister`
- Teacher Registration: `/register?page=teacherRegister`

### Key Features

- Admins can log in via the admin portal to manage courses and students
- Teachers can log in to mark attendance and view reports
- Register as admin or teacher to get started

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   ├── controller/     # Servlet controllers
│   │   ├── dao/           # Data Access Objects
│   │   ├── model/         # Entity models
│   │   └── util/          # Utility classes
│   └── webapp/            # Web resources
│       ├── admin/         # Admin pages
│       │   ├── addCourse.jsp
│       │   ├── addStudent.jsp
│       │   ├── addSubject.jsp
│       │   ├── adminLogin.jsp
│       │   ├── adminRegister.jsp
│       │   ├── attendanceViewDashboard.jsp
│       │   ├── dailyReport.jsp
│       │   ├── dashboard.jsp
│       │   ├── dayWiseForm.jsp
│       │   ├── editCourse.jsp
│       │   ├── editStudent.jsp
│       │   ├── editSubject.jsp
│       │   ├── monthlyReport.jsp
│       │   ├── pdfInfo.jsp
│       │   ├── reportDashboard.jsp
│       │   ├── scheduleDashboard.jsp
│       │   ├── studentListDashboard.jsp
│       │   ├── studentReport.jsp
│       │   ├── subjectWiseForm.jsp
│       │   ├── viewCourses.jsp
│       │   ├── viewDailyReport.jsp
│       │   ├── viewDayWise.jsp
│       │   ├── viewMonthlyReport.jsp
│       │   ├── viewScheduleByCourse.jsp
│       │   ├── viewScheduleBySubject.jsp
│       │   ├── viewScheduleByTeacher.jsp
│       │   ├── viewStudentReport.jsp
│       │   ├── viewStudents.jsp
│       │   ├── viewStudentsByCourse.jsp
│       │   ├── viewSubjectWise.jsp
│       │   └── viewSubjects.jsp
│       ├── teacher/       # Teacher pages
│       │   ├── dashboard.jsp
│       │   ├── markAttendance.jsp
│       │   ├── teacherLogin.jsp
│       │   └── teacherRegister.jsp
│       ├── diagnostic.html
│       ├── index.html
│       ├── redirect.html
│       └── testRegister.html
│       └── WEB-INF/
│           └── web.xml
```
## Author

Nilesh Kulkarni

**Email:** [knilesh996@gmail.com](mailto:knilesh996@gmail.com)

**GitHub:** [Nilesh Kulkarni](https://github.com/Nileshkulkarniy)

**Facebook:** [Nilesh Kulkarni](https://facebook.com/Nileshkulkarniy)

**Instagram:** [Nilesh Kulkarni](https://instagram.com/NileshKulkarniy)

**Twitter:** [Nilesh Kulkarni](https://twitter.com/NileshKulkarniy)

**LinkedIn:** [Nilesh Kulkarni](https://linkedin.com/in/NileshKulkarniy)


## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.