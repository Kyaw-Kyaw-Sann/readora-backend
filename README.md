# Readora Backend

Readora Backend is the Spring Boot REST API for the Readora digital-library platform. It serves the React Native mobile application and the Next.js landing/admin website while remaining the authority for authentication, authorization, subscriptions, recommendations, book access, and media-management rules.

The API supports PDF books, audiobooks, reading and listening progress, favorites, reviews, rule-based recommendations, mock premium subscriptions, and a protected administration area.

> **Related Links:** [Case Study](https://kyawkyawhsan.vercel.app/projects/readora) · [Mobile Repo](https://github.com/Kyaw-Kyaw-Sann/readora) · [Web & Admin Repo](https://github.com/Kyaw-Kyaw-Sann/readora-web)

## Preview

| Landing Page | Admin Dashboard |
| --- | --- |
| ![Readora Landing](https://kyawkyawhsan.vercel.app/images/projects/readora/ss1.png) | ![Readora Admin Dashboard](https://kyawkyawhsan.vercel.app/images/projects/readora/ss2.png) |

## Features

### Authentication and accounts

- Local registration and login
- Google sign-in token verification
- JWT access tokens and refresh tokens
- Email verification and resend flow
- Forgot-password and reset-password flow
- Profile and reading-interest management
- Role-based access with `USER` and `ADMIN`

### Library experience

- Public book discovery with search, filters, sorting, and pagination
- FREE and PREMIUM book-access rules
- PDF, audio, or combined book content
- Favorites and personal library
- Reading and listening progress
- Ratings and reviews
- Rule-based personalized recommendations

### Administration

- Dashboard statistics
- Category management
- Book creation, editing, publishing, and archiving
- Cloudinary cover, PDF, and audio uploads
- User, review, and subscription administration
- Search, filters, and pagination for admin lists

### Subscriptions

- Mock monthly and yearly subscriptions
- Active, expired, and cancelled lifecycle states
- Premium access granted only by an effective active subscription

> Payments are simulated for portfolio/demo purposes. This project does not process real payments.

## Tech stack

- Java 21
- Spring Boot 4.1
- Spring Web MVC
- Spring Security
- Spring Data JPA and Hibernate
- PostgreSQL
- Maven Wrapper
- JWT with JJWT
- Bean Validation
- Spring Mail
- SpringDoc OpenAPI / Swagger UI
- Cloudinary
- Google API Client
- Lombok

## Prerequisites

Install or prepare the following before running the API:

- [Java Development Kit 21](https://adoptium.net/)
- PostgreSQL
- A Cloudinary account
- SMTP credentials for verification and password-reset email
- A Google OAuth client ID
- Git

Maven does not need to be installed when using the included Maven Wrapper. The provided `run-backend.ps1` helper currently calls `mvn`, so that specific helper requires Maven to be available on `PATH`.

## Clone the repository

```bash
git clone https://github.com/Kyaw-Kyaw-Sann/readora-backend.git
cd readora-backend
```

## Database setup

Create a PostgreSQL database for Readora. For example:

```sql
CREATE DATABASE readora;
```

The application currently uses:

```properties
spring.jpa.hibernate.ddl-auto=update
```

Hibernate therefore creates or updates the required tables when the application starts. The database itself must already exist, and the configured database user must have permission to use it.

## Environment configuration

Create a `.env` file in the repository root:

```env
DB_URL=jdbc:postgresql://localhost:5432/readora
DB_USERNAME=postgres
DB_PASSWORD=your_database_password

JWT_SECRET=your_base64_encoded_jwt_secret

MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_USERNAME=your_mail_username
MAIL_PASSWORD=your_mail_password

GOOGLE_CLIENT_ID=your_google_oauth_client_id

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Important notes:

- Never commit `.env`; it is already ignored by Git.
- `JWT_SECRET` must be a strong Base64-encoded secret suitable for HMAC token signing.
- Use application-specific credentials for SMTP and Cloudinary.
- `.env` is loaded by the provided PowerShell helper. If you run Maven directly, export these variables in your shell or configure them in your IDE first.

## Run on Windows

### Option 1: Existing PowerShell helper

The helper loads variables from `.env` and starts Spring Boot:

```powershell
.\run-backend.ps1
```

This option requires `mvn` to be installed and available on `PATH`.

### Option 2: Maven Wrapper

Set the environment variables in your terminal or IDE, then run:

```powershell
.\mvnw.cmd spring-boot:run
```

## Run on macOS or Linux

Load `.env` into the current shell and start the application with the Maven Wrapper:

```bash
set -a
source .env
set +a
./mvnw spring-boot:run
```

The API starts at:

```text
http://localhost:8080
```

## Build and test

Windows:

```powershell
.\mvnw.cmd clean test
.\mvnw.cmd clean package
```

macOS or Linux:

```bash
./mvnw clean test
./mvnw clean package
```

After packaging, run the generated application from `target`:

```bash
java -jar target/readora-backend-0.0.1-SNAPSHOT.jar
```

Required environment variables must also be available when running the packaged JAR.

## API documentation

With the application running, open:

- Swagger UI: [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)
- OpenAPI JSON: [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs)

Swagger UI persists the bearer token during the browser session. Use the **Authorize** button and provide a valid access token when testing protected endpoints.

## API conventions

Most endpoints return a common envelope:

```json
{
  "success": true,
  "message": "Request completed successfully",
  "data": {}
}
```

Paginated endpoints return page metadata with their content:

```json
{
  "content": [],
  "last": true,
  "page": 0,
  "size": 20,
  "totalElements": 0,
  "totalPages": 0
}
```

Authentication uses:

```http
Authorization: Bearer <access-token>
```

General access rules:

- `/api/auth/**` and OpenAPI routes are public.
- `/api/admin/**` requires an authenticated user with the `ADMIN` role.
- Other protected user routes require a valid JWT and may require verified email.
- PREMIUM is a subscription state, not a role.

## Important endpoints

### Authentication

```text
POST /api/auth/register
POST /api/auth/login
POST /api/auth/google
POST /api/auth/refresh
POST /api/auth/logout
```

### Public books and categories

```text
GET /api/books
GET /api/books/{id}
GET /api/books/free
GET /api/books/premium
GET /api/books/new
GET /api/books/popular
GET /api/categories
```

### Admin

```text
GET  /api/admin/dashboard
GET  /api/admin/books
POST /api/admin/books
PUT  /api/admin/books/{id}
PUT  /api/admin/books/{id}/publish
PUT  /api/admin/books/{id}/archive
GET  /api/admin/users
GET  /api/admin/reviews
GET  /api/admin/subscriptions
```

Use Swagger UI for the complete and current endpoint list, request bodies, query parameters, and response schemas.

## Book media uploads

Book creation and editing use `multipart/form-data`:

| Part | Content type | Required |
| --- | --- | --- |
| `request` | `application/json` | Yes |
| `cover` | `image/*` | No |
| `pdf` | `application/pdf` | No |
| `audio` | `audio/*` | No |

Configured limits:

| Upload | Maximum size |
| --- | ---: |
| Cover | 10 MB |
| PDF | 100 MB |
| Audio | 200 MB |
| Complete multipart request | 350 MB |

The multipart boundary must be generated by the HTTP client. Do not manually define the multipart `Content-Type` header when using browser `FormData`.

## Project structure

```text
src/main/java/com/readora/backend/
├── common/       # Shared API and pagination responses
├── config/       # Application, Cloudinary, Google, and OpenAPI configuration
├── controller/   # REST controllers
├── dto/          # Request and response records
├── entity/       # JPA entities
├── enums/        # Domain enum values
├── exception/    # Domain exceptions and global handling
├── mapper/       # Static entity/DTO mappers
├── repository/   # Spring Data repositories
├── security/     # JWT authentication and authorization
├── service/      # Application and domain services
└── utils/        # Shared utility code

src/main/resources/
└── application.properties
```

## Troubleshooting

### The application cannot connect to PostgreSQL

- Confirm PostgreSQL is running.
- Confirm the database in `DB_URL` exists.
- Confirm the username, password, host, and port are correct.
- Confirm the database user has permission to create and update tables.

### The application reports unresolved placeholders

The required environment variables were not loaded. Use `run-backend.ps1`, export the `.env` variables before starting Maven, or add them to your IDE run configuration.

### JWT authentication fails

- Confirm `JWT_SECRET` is valid Base64.
- Existing tokens become invalid if the secret changes.
- Obtain a new access token from the login endpoint.

### Email verification or password reset fails

- Confirm SMTP host, port, username, and password.
- Confirm the provider allows SMTP access and STARTTLS.
- Check the application log for the underlying mail error.

### Cloudinary uploads fail

- Confirm all three Cloudinary variables are correct.
- Check that the file type and size are supported.
- Ensure the Cloudinary account has sufficient storage and transformation quota.

### Port 8080 is already in use

Stop the existing process or change `server.port` in `application.properties` before starting another instance.

## Related clients

- **Mobile App:** [Readora Mobile](https://github.com/Kyaw-Kyaw-Sann/readora)
- **Web & Admin:** [Readora Web](https://github.com/Kyaw-Kyaw-Sann/readora-web) (`NEXT_PUBLIC_API_URL=http://localhost:8080`)

## Current scope

Readora is a portfolio/demo platform. It intentionally excludes real payment processing, refunds, machine-learning recommendations, DRM, offline media, social/chat features, microservices, and Kubernetes. Recommendations are rule-based, and subscription payments are mock-only.
