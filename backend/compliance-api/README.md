# compliance-api

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0.8-6DB33F?logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![MyBatis Plus](https://img.shields.io/badge/MyBatis--Plus-3.5.3-blue)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)

Central REST API for the RuleERU EU compliance platform.

## Service Responsibilities

- User authentication (JWT) and role-based authorization
- VAT declaration, payment, and refund processing
- EPR (Extended Producer Responsibility) registration and declarations
- HMRC MTD (Making Tax Digital) integration for UK tax filings
- EU VIES VAT number validation
- AI chatbot via Google Dialogflow
- Content moderation via Baidu API
- Product compliance and document management
- Work order and notification management

## Port

`8081`

## API Documentation

Swagger UI (Knife4j) available after startup:

```
http://localhost:8081/doc.html
```

## Key Controller Groups

| Controller | Base Path | Description |
|------------|-----------|-------------|
| UserController | `/user` | Auth and user management |
| TaxdeclarationController | `/taxdeclaration` | VAT tax declarations |
| TaxpaymentController | `/taxpayment` | Tax payment processing |
| TaxrefundController | `/taxrefund` | Refund requests |
| EprdeclarationController | `/eprdeclaration` | EPR declarations |
| VatdeclarationdetailsController | `/vatdeclarationdetails` | VAT detail records |
| WorkordersController | `/workorders` | Customer work orders |
| HMRCController | `/hmrc` | HMRC MTD integration |
| DialogflowController | `/dialogflow` | AI chatbot webhook |

## Prerequisites

- Java 17+
- Maven 3.8+
- MySQL 8.0+
- (Optional) Elasticsearch instance for search features

## Configuration

```bash
cp .env.example .env
# Edit .env with your credentials
```

Required environment variables (see `.env.example`):

| Variable | Description |
|----------|-------------|
| `DB_USERNAME` | MySQL username |
| `DB_PASSWORD` | MySQL password |
| `ENCRYPTION_KEY` | JWT signing key (32+ chars) |
| `GOOGLE_CLIENT_ID` | Google OAuth2 / Dialogflow client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth2 client secret |
| `BAIDU_API_KEY` | Baidu content moderation API key |
| `BAIDU_API_SECRET` | Baidu content moderation secret |
| `HMRC_CLIENT_ID` | HMRC MTD client ID |
| `HMRC_CLIENT_SECRET` | HMRC MTD client secret |

## Startup

```bash
export $(cat .env | xargs)
mvn spring-boot:run
```

## Build JAR

```bash
mvn clean package -DskipTests
java -jar target/rule-manage-*.jar
```

## Dependencies

| Dependency | Purpose |
|------------|---------|
| Spring Boot 3.0.8 | Core framework |
| Spring Security | Authentication & authorization |
| MyBatis-Plus 3.5.3 | ORM / database access |
| Spring Data Elasticsearch | Full-text search |
| Knife4j | Swagger API documentation UI |
| JJWT | JWT token generation and validation |
