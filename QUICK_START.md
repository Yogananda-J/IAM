# BuildSmart IAM Service - Quick Start Guide

## 🚀 Quick Setup (5 minutes)

### 1. Prerequisites
- Java 21+
- Maven 3.6+
- MySQL 8.0+

### 2. Database Setup
```bash
# Create database
mysql -u root -p -e "CREATE DATABASE buildsmart_iam;"

# Run schema
mysql -u root -p buildsmart_iam < database-schema.sql
```

### 3. Configuration
```bash
# Copy environment file
cp .env.example .env

# Edit .env with your credentials
nano .env
```

### 4. Run Application
```bash
# Build and run
mvn clean install
mvn spring-boot:run
```

### 5. Test Application
- **Swagger UI**: http://localhost:8081/api/v1/swagger-ui.html
- **Health Check**: http://localhost:8081/api/v1/actuator/health

## 🧪 Quick Testing

### Default Admin User
- **Email**: admin@buildsmart.com
- **Password**: admin123

### Test with cURL
```bash
# Login as admin
curl -X POST http://localhost:8081/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@buildsmart.com","password":"admin123"}'

# Register new user
curl -X POST http://localhost:8081/api/v1/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","phone":"+1234567890","password":"Password123","role":"PROJECT_MANAGER"}'
```

## 📁 Project Structure
```
BuildSmart-IAM/
├── src/main/java/com/buildsmart/iam/
│   ├── config/          # Configuration classes
│   ├── controller/      # REST Controllers
│   ├── service/         # Business logic
│   ├── repository/      # Data access layer
│   ├── entity/          # JPA Entities
│   ├── dto/             # Data Transfer Objects
│   ├── security/        # Security configurations
│   ├── exception/       # Custom exceptions
│   └── audit/           # Audit logging
├── src/main/resources/
│   └── application.yml  # Application configuration
├── database-schema.sql  # MySQL database schema
├── TESTING_GUIDE.md     # Comprehensive testing guide
├── BuildSmart-IAM-Postman-Collection.json
└── README.md
```

## 🔧 Key Features Implemented

✅ **User Authentication**
- User registration with BCrypt password encryption
- JWT token-based authentication
- Role-based access control (RBAC)

✅ **User Management**
- Profile management
- Admin user management
- Role assignment and status management

✅ **Security Features**
- Password reset functionality
- Audit logging system
- Comprehensive error handling

✅ **API Documentation**
- Swagger/OpenAPI 3.0 documentation
- Interactive API testing
- Postman collection included

✅ **Production Ready**
- Clean architecture
- Comprehensive validation
- Exception handling
- Scheduled tasks for cleanup

## 🎯 Next Steps

1. **Review Testing Guide**: See `TESTING_GUIDE.md` for comprehensive testing
2. **Import Postman Collection**: Use `BuildSmart-IAM-Postman-Collection.json`
3. **Explore Swagger UI**: Interactive API documentation at `/swagger-ui.html`
4. **Customize Configuration**: Update `application.yml` for your environment

## 📞 Support

For detailed documentation and troubleshooting, refer to:
- `README.md` - Complete project documentation
- `TESTING_GUIDE.md` - Comprehensive testing instructions

---

**BuildSmart IAM Service** - Production-ready identity and access management for construction project management.
