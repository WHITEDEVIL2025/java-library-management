# College Library Management System

## Overview
This project is a College Library Management System built using Java, Spring Boot, JDBC, JSON, and JavaScript. It provides a web-based interface for managing books and users in a college library.

## Features
- **Book Management**: Add, update, delete, and retrieve book information.
- **User Management**: Add, update, delete, and retrieve user information.
- **RESTful API**: The application exposes RESTful endpoints for book and user management.
- **Database Integration**: Utilizes JDBC for database connectivity and Spring Data JPA for data access.

## Project Structure
```
library-management-system
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── college
│   │   │           └── library
│   │   │               ├── LibraryManagementApplication.java
│   │   │               ├── config
│   │   │               │   └── DataSourceConfig.java
│   │   │               ├── controller
│   │   │               │   ├── BookController.java
│   │   │               │   └── UserController.java
│   │   │               ├── service
│   │   │               │   ├── BookService.java
│   │   │               │   └── UserService.java
│   │   │               ├── repository
│   │   │               │   ├── BookRepository.java
│   │   │               │   └── UserRepository.java
│   │   │               ├── model
│   │   │               │   ├── Book.java
│   │   │               │   └── User.java
│   │   │               └── dto
│   │   │                   └── BookDto.java
│   │   └── resources
│   │       ├── application.yml
│   │       ├── schema.sql
│   │       ├── data.sql
│   │       └── static
│   │           ├── index.html
│   │           ├── js
│   │           │   └── app.js
│   │           └── css
│   │               └── style.css
│   └── test
│       └── java
│           └── com
│               └── college
│                   └── library
│                       └── LibraryManagementApplicationTests.java
├── pom.xml
├── .gitignore
└── README.md
```

## Setup Instructions
1. **Clone the Repository**: 
   ```
   git clone <repository-url>
   cd library-management-system
   ```

2. **Build the Project**: 
   Use Maven to build the project.
   ```
   mvn clean install
   ```

3. **Run the Application**: 
   Start the Spring Boot application.
   ```
   mvn spring-boot:run
   ```

4. **Access the Application**: 
   Open your web browser and navigate to `http://localhost:8080`.

## Usage
- Use the provided RESTful API endpoints to manage books and users.
- The frontend is served from the `static` directory, allowing for easy access to the web interface.

## Contributing
Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## License
This project is licensed under the MIT License.