Employee Management System

A secure, RESTful Employee Management System developed using Java 21 and Spring Boot. The application provides employee record management with CRUD operations, email-based OTP verification, authentication, and role-based authorization. It follows a layered architecture to maintain clean, modular, and maintainable code.

🚀 Technologies Used
- Programming Language: Java 21
- Backend Framework: Spring Boot, Spring MVC
- ORM & Persistence: Hibernate, Spring Data JPA
- Database: MySQL
- Security: Spring Security
- API Architecture: RESTful Web Services
- Build Tool: Maven
- API Testing: Postman

✨ Key Features
- Employee Management: Create, retrieve, update, and delete employee records.
- RESTful APIs: Implemented HTTP endpoints for employee operations.
- Email OTP Verification: Six-digit OTP-based registration verification.
- OTP Expiration: Five-minute OTP validity with expiration handling.
- Exception Handling: Custom exceptions for invalid, expired, and missing OTPs.
- Authentication: Secure password handling and user authentication.
- Role-Based Authorization: Separate access permissions for ADMIN and USER roles.
- Database Integration: Persistent employee data management using MySQL and Spring Data JPA.

🏗️ Project Architecture
The application follows the Controller-Service-Repository architecture:

- Controller Layer: Handles HTTP requests and API responses.
- Service Layer: Contains business logic and application operations.
- Repository Layer: Manages database interactions using Spring Data JPA.
- Database Layer: Stores employee and user information in MySQL.

📋 Employee Information
The application manages:

- Employee ID
- Name
- Salary
- Department
- Designation
- Joining Date

⚙️ Setup and Installation
1. Clone the repository:
   "git clone YOUR_REPOSITORY_URL"

2. Open the project in IntelliJ IDEA or Eclipse.

3. Configure your MySQL database and update the application configuration with your local credentials.

4. Build the project using Maven.

5. Run the Spring Boot application.

🔐 Security Note
Configure database credentials and email settings using environment variables. Never commit passwords, API keys, or other sensitive credentials to GitHub.

👩‍💻 Author
Shweta Dube
Java | Spring Boot | MySQL | REST APIs

Shweta Dube

Java | Spring Boot | MySQL | REST APIs
