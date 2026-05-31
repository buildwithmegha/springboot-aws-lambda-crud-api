# 🚀 Spring Boot AWS Lambda CRUD API

A serverless REST API built using **Spring Boot 3**, **AWS Lambda**, and **Amazon API Gateway**.

This project demonstrates how a traditional Spring Boot application can be deployed in a serverless architecture on AWS. The application exposes CRUD endpoints for managing course information and is integrated with AWS Lambda through API Gateway.

---

# 📌 Project Overview

The application provides REST APIs to perform CRUD operations on course data.

### Features

- Create Course
- Get Course By ID
- Get All Courses
- Update Course
- Delete Course
- AWS Lambda Deployment
- API Gateway Integration
- CloudWatch Monitoring

---

# 🏗️ Architecture

![Architecture Diagram](doc/architecture.png)

## Request Flow

```text
Client (Postman / Browser)
           │
           ▼
   Amazon API Gateway
           │
           ▼
      AWS Lambda
           │
           ▼
 Spring Boot Application
           │
           ▼
 Controller → Service Layer
           │
           ▼
      JSON Response
```

---

# 🛠️ Technology Stack

| Technology | Purpose |
|------------|----------|
| Java 17 | Programming Language |
| Spring Boot 3 | Backend Framework |
| AWS Lambda | Serverless Compute |
| Amazon API Gateway | API Exposure |
| AWS CloudWatch | Logging & Monitoring |
| Maven | Build Tool |
| Postman | API Testing |

---

# 📂 Project Structure

```text
src
├── main
│   ├── java
│   │   └── org.example
│   │       ├── Application.java
│   │       ├── StreamLambdaHandler.java
│   │       ├── controller
│   │       ├── dto
│   │       └── service
│   │
│   └── resources
│       └── application.properties
│
├── test
│   └── java
│       └── org.example
│           └── StreamLambdaHandlerTest.java
│
doc
├── architecture.png
└── screenshots
    ├── lambda-overview.png
    ├── lambda-configuration.png
    ├── api-gateway.png
    ├── postman-get.png
    ├── postman-post.png
    └── cloudwatch.png
```

---

# 🔗 API Endpoints

## Get Course By ID

```http
GET /courses/103
```

### Sample Response

```json
{
  "id": "103",
  "name": "hibernate",
  "price": 200
}
```

---

## Create Course

```http
POST /courses
```

### Sample Request

```json
{
  "id": "104",
  "name": "Spring Boot",
  "price": 500
}
```

---

## Update Course

```http
PUT /courses/103
```

---

## Delete Course

```http
DELETE /courses/103
```

---

# ☁️ AWS Services Used

## AWS Lambda

- Hosted the Spring Boot application
- Executed CRUD operations
- Processed incoming API requests

## Amazon API Gateway

- Exposed REST endpoints
- Integrated with AWS Lambda
- Routed HTTP requests

## AWS CloudWatch

- Captured Lambda execution logs
- Used for monitoring and debugging

---

# 📸 Deployment Evidence

## Architecture Diagram

![Architecture](doc/architecture.png)

---

## AWS Lambda Overview

![Lambda Overview](doc/screenshots/lambda-overview.png)

---

## Lambda Configuration

![Lambda Configuration](doc/screenshots/lambda-configuration.png)

---

## API Gateway Configuration

![API Gateway](doc/screenshots/api-gateway.png)

---

## GET API Response

![GET API Response](doc/screenshots/postman-get.png)

---

## POST API Response

![POST API Response](doc/screenshots/postman-post.png)

---

## CloudWatch Logs

![CloudWatch Logs](doc/screenshots/cloudwatch.png)

---

# ⚙️ Build Project

```bash
mvn clean package
```

Generated deployment artifact:

```text
target/aws-lambda-example-1.0-SNAPSHOT.zip
```

---

# 🚀 Deployment Steps

1. Build the Spring Boot application using Maven.
2. Generate Lambda deployment ZIP package.
3. Upload ZIP package to AWS Lambda.
4. Configure Lambda Handler.
5. Create API Gateway REST API.
6. Integrate API Gateway with Lambda.
7. Deploy API Gateway stage.
8. Test APIs using Postman.
9. Verify execution through CloudWatch Logs.

---

# 📈 Learning Outcomes

- Serverless Architecture
- AWS Lambda Deployment
- API Gateway Integration
- Spring Boot on AWS
- REST API Development
- CloudWatch Monitoring
- Maven Packaging

---

# 🔮 Future Enhancements

- DynamoDB Integration
- Amazon RDS Integration
- JWT Authentication
- Docker Containerization
- CI/CD using GitHub Actions
- Terraform Infrastructure as Code
