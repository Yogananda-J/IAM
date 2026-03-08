# BuildSmart IAM Service

Identity and Access Management service for BuildSmart Construction Project Planning & Site Operations Management System.

## Tech Stack

- **Backend**: Spring Boot 3.2.0, Java 21, Maven
- **Security**: Spring Security, JWT Authentication, BCrypt
- **Database**: MySQL 8.0
- **Documentation**: Swagger/OpenAPI 3.0
- **Architecture**: REST API, Role-Based Access Control (RBAC)

## System Roles

- **ADMIN**: Full system access
- **PROJECT_MANAGER**: Project management access
- **SITE_ENGINEER**: Site operations access
- **SAFETY_OFFICER**: Safety management access
- **VENDOR**: Vendor-specific access
- **FINANCE_OFFICER**: Financial access

## Features

1. User Registration & Login
2. JWT Authentication
3. Role-Based Access Control
4. Password Encryption (BCrypt)
5. Forgot Password
6. Audit Logging
7. Admin User Management
8. Swagger Documentation

## Project Structure

```
src/main/java/com/buildsmart/iam/
├── config/          # Configuration classes
├── controller/      # REST Controllers
├── service/         # Business logic
├── repository/      # Data access layer
├── entity/          # JPA Entities
├── dto/             # Data Transfer Objects
├── security/        # Security configurations
├── exception/       # Custom exceptions
└── audit/           # Audit logging

src/main/resources/
├── application.yml  # Application configuration
└── static/          # Static resources
```

## Database Setup

1. Create MySQL database:
```sql
CREATE DATABASE buildsmart_iam;
```

2. Run the schema:
```bash
mysql -u root -p buildsmart_iam < database-schema.sql
```

## Running the Application

1. Update database credentials in `application.yml`
2. Run the application:
```bash
mvn spring-boot:run
```

3. Access Swagger UI: http://localhost:8081/api/v1/swagger-ui.html

## Default Admin User

- **Email**: admin@buildsmart.com
- **Password**: admin123

## API Endpoints

### Authentication
- `POST /api/v1/auth/signup` - User registration
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/forgot-password` - Forgot password
- `POST /api/v1/auth/reset-password` - Reset password

### User Management (Admin only)
- `GET /api/v1/admin/users` - Get all users
- `GET /api/v1/admin/users/{id}` - Get user by ID
- `PUT /api/v1/admin/users/{id}` - Update user
- `DELETE /api/v1/admin/users/{id}` - Delete user

### Audit Logs
- `GET /api/v1/admin/audit-logs` - Get audit logs

## Testing

Use Swagger UI or Postman to test the APIs.

## Environment Variables

- `JWT_SECRET`: JWT secret key
- `JWT_EXPIRATION`: Token expiration time (ms)
- `EMAIL_USERNAME`: Email for password reset
- `EMAIL_PASSWORD`: Email password for password reset
