# School Management System

## Project Overview
School Management System is a Java-based backend application developed using Spring Boot. It is designed to manage school-related information such as students, classes, sections, subjects, and marks.

The application follows a layered architecture to separate API handling, business logic, and database operations.

## Technologies Used
- Java 17
- Spring Boot 3.3.0
- Spring Web
- Spring Data JPA
- Hibernate
- PostgreSQL
- H2 Database
- Maven
- Lombok
- Springdoc OpenAPI (Swagger)
- Jackson XML
- JUnit and Spring Boot Test

## Key Modules
- Student Management
- Class Management
- Section Management
- Subject Management
- Marks Management

## Project Architecture
- **Controller:** Handles incoming REST API requests.
- **Service:** Handles business logic.
- **DAO / Repository:** Handles data access operations.
- **Entity:** Represents database entities.
- **DTO:** Transfers data between application layers.
- **Configuration:** Contains application configuration.
- **Exception:** Handles application exceptions.

## Database Configuration
- Database: PostgreSQL
- Database Name: SchoolData
- PostgreSQL Port: 5432
- Application Port: 8080
- ORM: Hibernate
- Schema Management: `ddl-auto=update`

Configure your database credentials using environment variables before running the application. Do not commit passwords or other secrets to GitHub.

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/Parameswari28/School-Management-System.git
   ```

2. Open the project in IntelliJ IDEA or Eclipse.

3. Make sure Java 17 and PostgreSQL are installed.

4. Create the PostgreSQL database named `SchoolData`.

5. Configure the database username and password in `application.properties` using environment variables.

6. Run the application:

   ```bash
   ./mvnw spring-boot:run
   ```

   On Windows:

   ```bash
   mvnw.cmd spring-boot:run
   ```

## API Documentation
The project includes Springdoc OpenAPI for REST API documentation. Once the application is running, check:

`http://localhost:8080/swagger-ui/index.html`
