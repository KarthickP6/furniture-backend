# 🛋️ Furniture Backend API

Spring Boot REST API for furniture e-commerce application with **Google OAuth 2.0** integration, **JWT authentication**, and comprehensive user management system.

## ✨ Features

- ✅ **Google OAuth 2.0** - Secure authentication with Google
- ✅ **JWT Tokens** - 24-hour token-based security
- ✅ **User Management** - Automatic user registration and tracking
- ✅ **RESTful API** - Well-designed REST endpoints
- ✅ **PostgreSQL** - Reliable database integration
- ✅ **Auto User Storage** - Users saved automatically on first Google login
- ✅ **Login Tracking** - Registration and last login timestamps
- ✅ **BCrypt Security** - Passwords securely hashed

## 🛠️ Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Language | Java | 17 LTS |
| Framework | Spring Boot | 3.2.5 |
| Database | PostgreSQL | 14+ |
| Authentication | OAuth2, JWT (JJWT) | 0.11.5 |
| Build Tool | Maven | 3.8+ |
| API Style | REST | OpenAPI |

## 📋 Prerequisites

- Java 17 or higher
- Maven 3.8+
- PostgreSQL 12+
- Git

## 🚀 Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/furniture-backend.git
cd furniture-backend
```

### 2. Configure Database

Edit `src/main/resources/application.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/furniture_db
    username: postgres
    password: your_password
    driver-class-name: org.postgresql.Driver
  
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: YOUR_GOOGLE_CLIENT_ID
            client-secret: YOUR_GOOGLE_CLIENT_SECRET
            scope:
              - email
              - profile
```

### 3. Build & Run

```bash
# Clean build
mvn clean install

# Run development server
mvn spring-boot:run

# Build production JAR
mvn clean package
```

Server starts on: **http://localhost:8080**

## 📡 API Endpoints

### Authentication

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/auth/signup` | POST | ❌ | Create new local user |
| `/auth/login` | POST | ❌ | Local login with email/password |
| `/oauth2/authorization/google` | GET | ❌ | Initiate Google OAuth flow |

### User Management

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/auth/users` | GET | ✅ JWT | Get all registered users |
| `/auth/me` | GET | ✅ JWT | Get current user profile |

### Request/Response Examples

**POST /auth/login**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "email": "user@example.com",
  "name": "John Doe"
}
```

**GET /auth/users** (with JWT token)
```bash
curl -X GET http://localhost:8080/auth/users \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

Response:
```json
[
  {
    "id": 1,
    "email": "john@gmail.com",
    "name": "John Doe",
    "picture": "https://...",
    "provider": "GOOGLE",
    "createdAt": "2026-02-24T20:30:00",
    "lastLogin": "2026-02-24T21:10:00"
  }
]
```

## 📊 Database Schema

### Users Table

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255),
    name VARCHAR(255),
    picture VARCHAR(255),
    provider VARCHAR(50),
    created_at TIMESTAMP,
    last_login TIMESTAMP
);
```

**Columns:**
- `id` - Unique identifier
- `email` - User email (unique)
- `password` - Hashed password (NULL for OAuth users)
- `name` - User name (from Google profile)
- `picture` - Profile picture URL
- `provider` - "GOOGLE" or "LOCAL"
- `created_at` - Registration timestamp
- `last_login` - Last login timestamp

## 🔐 Security

### Password Security
- Passwords hashed with **BCrypt**
- OAuth users have NULL passwords
- Passwords never stored in plain text

### Token Security
- JWT tokens with **HS256** algorithm
- 24-hour expiration time
- Tokens validated on every protected request

### OAuth2 Security
- Secure redirect flow with Google
- Limited scope: email, profile only
- No sensitive data in URLs

### API Security
- CORS configured for localhost:3000
- All protected endpoints require valid JWT
- JPA parameterized queries prevent SQL injection

## 📚 Project Structure

```
src/
├── main/
│   ├── java/com/meenatchi/furniture/
│   │   ├── FurnitureApplication.java      # Main Spring Boot application
│   │   ├── User.java                      # User entity
│   │   ├── UserRepository.java            # Database queries
│   │   ├── UserAuthController.java        # API endpoints
│   │   ├── SecurityConfig.java            # OAuth2 & JWT configuration
│   │   └── JwtService.java                # JWT token handling
│   └── resources/
│       └── application.yml                # Application configuration
└── test/
    └── java/...                           # Test files
```

## 🔧 Configuration

### application.yml

```yaml
spring:
  application:
    name: furniture-backend
  
  datasource:
    url: jdbc:postgresql://localhost:5432/furniture_db
    username: postgres
    password: test
    driver-class-name: org.postgresql.Driver
  
  jpa:
    hibernate:
      ddl-auto: update
    database-platform: org.hibernate.dialect.PostgreSQLDialect
  
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: YOUR_CLIENT_ID
            client-secret: YOUR_CLIENT_SECRET
            scope:
              - email
              - profile

server:
  port: 8080
```

## 🧪 Testing

### Test OAuth Login

```bash
# Start server
mvn spring-boot:run

# In browser: http://localhost:8080/oauth2/authorization/google

# Or test API
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123"}'
```

## 🐛 Troubleshooting

### Database Connection Failed
- Verify PostgreSQL is running
- Check credentials in `application.yml`
- Ensure database exists

### OAuth Not Working
- Verify Google OAuth credentials
- Check redirect URI matches in Google Console
- Ensure correct scopes configured

### Build Failures
- Clear Maven cache: `mvn clean`
- Check Java version: `java -version` (must be 17+)
- Update Maven: `mvn -v` (3.8+)

### Port 8080 Already in Use
```bash
# Find process using port 8080
lsof -i :8080

# Or use different port in application.yml
server:
  port: 9090
```

## 📖 Documentation

Complete documentation available in `docs/` folder:

- **API_REFERENCE.md** - Detailed API documentation
- **OAUTH_USER_STORAGE_GUIDE.md** - OAuth implementation guide
- **ARCHITECTURE_DIAGRAMS.md** - System architecture and flows
- **QUICK_START.md** - Quick setup guide
- **QUICK_REFERENCE.md** - Copy-paste commands

## 🚀 Deployment

### Build for Production

```bash
mvn clean package -DskipTests
```

JAR file: `target/furniture-backend-0.0.1-SNAPSHOT.jar`

### Run Production

```bash
java -jar furniture-backend-0.0.1-SNAPSHOT.jar
```

### Docker (Optional)

```dockerfile
FROM openjdk:17-jdk-slim
COPY target/furniture-backend-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

## 📝 Git Workflow

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/furniture-backend.git

# Create feature branch
git checkout -b feature/your-feature

# Make changes and commit
git add .
git commit -m "Add: your feature description"

# Push to GitHub
git push origin feature/your-feature

# Create Pull Request on GitHub
```

## 🎓 Learning Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Security OAuth2](https://spring.io/projects/spring-security-oauth)
- [JWT.io](https://jwt.io)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)

## 📞 Support

For issues and questions:
1. Check `docs/` folder for guides
2. Review API_REFERENCE.md for endpoint details
3. Check application logs for error messages
4. Open an issue on GitHub

## 📄 License

This project is licensed under the **MIT License** - see LICENSE file for details.

## 👨‍💻 Author

Created with ❤️ for furniture e-commerce

---

**Status:** ✅ Production Ready  
**Last Updated:** February 24, 2026  
**Version:** 1.0.0

