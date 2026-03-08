# BuildSmart IAM Service - Testing Guide

This guide provides comprehensive testing instructions for the BuildSmart IAM Service using both Swagger UI and Postman.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Database Setup](#database-setup)
3. [Application Setup](#application-setup)
4. [Testing with Swagger UI](#testing-with-swagger-ui)
5. [Testing with Postman](#testing-with-postman)
6. [API Endpoints Reference](#api-endpoints-reference)
7. [Test Scenarios](#test-scenarios)
8. [Troubleshooting](#troubleshooting)

## Prerequisites

- Java 21 or higher
- Maven 3.6 or higher
- MySQL 8.0 or higher
- Postman (optional, for manual testing)
- Modern web browser (for Swagger UI)

## Database Setup

1. **Create MySQL Database:**
```sql
CREATE DATABASE buildsmart_iam CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. **Run Schema Script:**
```bash
mysql -u root -p buildsmart_iam < database-schema.sql
```

3. **Verify Database:**
```sql
USE buildsmart_iam;
SHOW TABLES;
SELECT * FROM users;
```

## Application Setup

1. **Update Configuration:**
   Edit `src/main/resources/application.yml`:
   ```yaml
   spring:
     datasource:
       url: jdbc:mysql://localhost:3306/buildsmart_iam?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
       username: your_mysql_username
       password: your_mysql_password
   
   jwt:
     secret: your_very_secure_secret_key_at_least_32_characters_long
     expiration: 86400000 # 24 hours
   ```

2. **Build and Run:**
```bash
mvn clean install
mvn spring-boot:run
```

3. **Verify Application:**
   - Application should start on port 8081
   - Access Swagger UI: http://localhost:8081/api/v1/swagger-ui.html
   - Health check: http://localhost:8081/api/v1/actuator/health

## Testing with Swagger UI

### Access Swagger UI

Open your browser and navigate to: http://localhost:8081/api/v1/swagger-ui.html

### Authentication Setup

1. Click the **Authorize** button at the top right
2. Enter "Bearer" followed by your JWT token (e.g., "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...")
3. Click **Authorize** and **Close**

### Test Scenarios in Swagger

#### 1. User Registration (No Auth Required)

**Endpoint:** `POST /api/v1/auth/signup`

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "phone": "+1234567890",
  "password": "Password123",
  "role": "PROJECT_MANAGER"
}
```

**Expected Response (201):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "userId": 2,
    "name": "John Doe",
    "email": "john.doe@example.com",
    "phone": "+1234567890",
    "role": "PROJECT_MANAGER",
    "status": "ACTIVE"
  }
}
```

#### 2. User Login (No Auth Required)

**Endpoint:** `POST /api/v1/auth/login`

**Request Body:**
```json
{
  "email": "john.doe@example.com",
  "password": "Password123"
}
```

**Expected Response (200):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "expiresIn": 86400,
  "name": "John Doe",
  "email": "john.doe@example.com",
  "phone": "+1234567890",
  "role": "PROJECT_MANAGER"
}
```

#### 3. Get Current User Profile (Auth Required)

**Endpoint:** `GET /api/v1/users/profile`

**Authorization:** Bearer {token_from_login}

**Expected Response (200):**
```json
{
  "success": true,
  "message": "Profile retrieved successfully",
  "data": {
    "userId": 2,
    "name": "John Doe",
    "email": "john.doe@example.com",
    "phone": "+1234567890",
    "role": "PROJECT_MANAGER",
    "status": "ACTIVE",
    "createdAt": "2024-01-15T10:30:00",
    "updatedAt": "2024-01-15T10:30:00"
  }
}
```

#### 4. Admin: Get All Users (Admin Only)

**Endpoint:** `GET /api/v1/admin/users`

**Authorization:** Bearer {admin_token}

**Expected Response (200):**
```json
{
  "success": true,
  "message": "Users retrieved successfully",
  "data": [
    {
      "userId": 1,
      "name": "System Administrator",
      "email": "admin@buildsmart.com",
      "phone": "+1234567890",
      "role": "ADMIN",
      "status": "ACTIVE"
    },
    {
      "userId": 2,
      "name": "John Doe",
      "email": "john.doe@example.com",
      "phone": "+1234567890",
      "role": "PROJECT_MANAGER",
      "status": "ACTIVE"
    }
  ]
}
```

## Testing with Postman

### Import Collection

1. Download the Postman collection: `BuildSmart-IAM-Postman-Collection.json`
2. Open Postman
3. Click **Import** > **Upload Files**
4. Select the collection file
5. The collection will be imported with all endpoints

### Environment Setup

1. Create a new environment: **BuildSmart IAM**
2. Add the following variables:
   - `base_url`: `http://localhost:8081/api/v1`
   - `jwt_token`: (will be set during login)
   - `admin_token`: (will be set during admin login)

### Postman Test Sequence

#### 1. Admin Login

**Request:**
- **Method:** POST
- **URL:** `{{base_url}}/auth/login`
- **Headers:** Content-Type: application/json
- **Body:**
```json
{
  "email": "admin@buildsmart.com",
  "password": "admin123"
}
```

**Tests Script:**
```javascript
if (pm.response.code === 200) {
    const response = pm.response.json();
    pm.environment.set("admin_token", response.token);
    console.log("Admin token set: " + response.token);
}
```

#### 2. User Registration

**Request:**
- **Method:** POST
- **URL:** `{{base_url}}/auth/signup`
- **Headers:** Content-Type: application/json
- **Body:**
```json
{
  "name": "Sarah Engineer",
  "email": "sarah.engineer@example.com",
  "phone": "+1234567891",
  "password": "Password123",
  "role": "SITE_ENGINEER"
}
```

#### 3. User Login

**Request:**
- **Method:** POST
- **URL:** `{{base_url}}/auth/login`
- **Headers:** Content-Type: application/json
- **Body:**
```json
{
  "email": "sarah.engineer@example.com",
  "password": "Password123"
}
```

**Tests Script:**
```javascript
if (pm.response.code === 200) {
    const response = pm.response.json();
    pm.environment.set("jwt_token", response.token);
    console.log("User token set: " + response.token);
}
```

#### 4. Get User Profile

**Request:**
- **Method:** GET
- **URL:** `{{base_url}}/users/profile`
- **Headers:** 
  - Content-Type: application/json
  - Authorization: Bearer {{jwt_token}}

#### 5. Forgot Password

**Request:**
- **Method:** POST
- **URL:** `{{base_url}}/auth/forgot-password`
- **Headers:** Content-Type: application/json
- **Body:**
```json
{
  "email": "sarah.engineer@example.com"
}
```

#### 6. Admin: Get All Users

**Request:**
- **Method:** GET
- **URL:** `{{base_url}}/admin/users`
- **Headers:** 
  - Content-Type: application/json
  - Authorization: Bearer {{admin_token}}

## API Endpoints Reference

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/auth/signup` | Register new user | No |
| POST | `/auth/login` | User login | No |
| POST | `/auth/forgot-password` | Request password reset | No |
| POST | `/auth/reset-password` | Reset password | No |
| GET | `/auth/validate-reset-token/{token}` | Validate reset token | No |

### User Management Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/users/profile` | Get current user profile | Yes |
| PUT | `/users/profile` | Update current user profile | Yes |
| GET | `/users/check-role/{role}` | Check user role | Yes |

### Admin Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/admin/users` | Get all users | ADMIN |
| GET | `/admin/users/{userId}` | Get user by ID | ADMIN |
| PUT | `/admin/users/{userId}` | Update user | ADMIN |
| DELETE | `/admin/users/{userId}` | Delete user | ADMIN |
| GET | `/admin/users/role/{role}` | Get users by role | ADMIN |

### Audit Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/admin/audit/logs` | Get all audit logs | ADMIN |
| GET | `/admin/audit/logs/user/{userId}` | Get logs by user | ADMIN |
| GET | `/admin/audit/logs/action/{action}` | Get logs by action | ADMIN |
| GET | `/admin/audit/logs/date-range` | Get logs by date range | ADMIN |

## Test Scenarios

### Positive Test Cases

1. **User Registration**
   - Valid user data
   - All role types
   - Email uniqueness

2. **User Login**
   - Valid credentials
   - All user roles
   - Token generation

3. **Profile Management**
   - Get own profile
   - Update own profile
   - Role checking

4. **Admin Operations**
   - List all users
   - Update user details
   - Delete users
   - View audit logs

5. **Password Reset**
   - Request reset
   - Validate token
   - Reset password

### Negative Test Cases

1. **Authentication Failures**
   - Invalid credentials
   - Non-existent user
   - Inactive account

2. **Authorization Failures**
   - Access admin endpoints without admin role
   - Access protected endpoints without token
   - Invalid/expired token

3. **Validation Errors**
   - Invalid email format
   - Weak password
   - Missing required fields

4. **Business Logic Errors**
   - Duplicate email registration
   - Invalid reset token
   - Password mismatch

### Performance Tests

1. **Load Testing**
   - Multiple concurrent logins
   - Bulk user creation
   - Large audit log retrieval

2. **Security Tests**
   - SQL injection attempts
   - XSS attempts
   - Token manipulation

## Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Check MySQL service is running
   - Verify database credentials in application.yml
   - Ensure database exists

2. **JWT Token Issues**
   - Check JWT secret is properly configured
   - Verify token expiration time
   - Check token format in Authorization header

3. **Email Service Issues**
   - Configure SMTP settings in application.yml
   - Check email credentials
   - Verify firewall settings

4. **CORS Issues**
   - Check frontend origin configuration
   - Verify CORS settings in SecurityConfig

### Debug Tips

1. **Enable Debug Logging:**
```yaml
logging:
  level:
    com.buildsmart.iam: DEBUG
    org.springframework.security: DEBUG
    org.hibernate.SQL: DEBUG
```

2. **Check Application Logs:**
```bash
tail -f logs/application.log
```

3. **Database Queries:**
```sql
-- Check users
SELECT * FROM users;

-- Check audit logs
SELECT * FROM audit_logs ORDER BY timestamp DESC LIMIT 10;

-- Check reset tokens
SELECT * FROM password_reset_tokens WHERE used = FALSE;
```

4. **Token Validation:**
   - Use JWT token decoder websites
   - Check token expiration
   - Verify token payload

## Security Testing Checklist

- [ ] Test SQL injection protection
- [ ] Test XSS protection
- [ ] Test CSRF protection
- [ ] Test authentication bypass
- [ ] Test authorization bypass
- [ ] Test token manipulation
- [ ] Test password strength validation
- [ ] Test rate limiting
- [ ] Test audit logging completeness
- [ ] Test error message information disclosure

## Performance Testing Checklist

- [ ] Test concurrent user registration
- [ ] Test concurrent user login
- [ ] Test large dataset retrieval
- [ ] Test memory usage under load
- [ ] Test response times
- [ ] Test database connection pooling
- [ ] Test token generation performance

## Conclusion

This comprehensive testing guide covers all aspects of the BuildSmart IAM Service. Follow the scenarios systematically to ensure the application works correctly in all situations.

For additional support or questions, refer to the main README.md file or contact the development team.
