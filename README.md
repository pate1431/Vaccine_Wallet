# Vaccine Wallet

Vaccine Wallet is a web application developed as a college capstone project for securely storing and displaying proof of vaccination. Users can register, upload an approved Canadian vaccine document, and generate a QR code containing their vaccine name, vaccination date, and dose information.

The application also provides role-based access for users and administrators. Users can manage their profile and view their vaccination eligibility status, while administrators can review registered users and manage account access.

## Features

- User registration and login
- BCrypt password encryption
- Role-based authorization for users and administrators
- Editable user profiles
- Canadian vaccine PDF upload and validation
- Extraction of vaccine holder name, vaccine name, vaccination date, and dose count
- QR code generation from vaccination information
- Vaccination eligibility check based on the date of the vaccine
- QR code storage in Amazon S3
- Account activation and deactivation by administrators
- Email notifications for account and status changes

## Component Responsibilities

### Application Entry Point

`VaccineWalletApplication` starts the Spring Boot application. Spring Boot automatically discovers controllers, repositories, services, security configuration, and other application components from the same package and its subpackages.

### Controllers

- `HomeController` handles the main pages and application workflows, including registration, login pages, profile editing, PDF uploads, QR code generation, and vaccine eligibility checks.
- `BucketController` provides storage endpoints for uploading and deleting files in Amazon S3.

### Authentication and Security

Spring Security protects the application and separates access by role:

- `SecurityConfig` defines public and protected routes.
- `/admin/**` is restricted to users with the `ROLE_ADMIN` role.
- `/user/**` is restricted to users with the `ROLE_USER` role.
- `UserDetailsServiceImpl` loads a registered user and their assigned roles from MySQL when they sign in.
- `CustomeSuccessHandler` sends users to the appropriate dashboard after successful authentication.
- `BCryptPasswordEncoder` converts passwords into secure, one-way password hashes before they are saved. It is also used to verify passwords during login.
- `LoggingAccessDeniedHandler` controls what happens when an authenticated user attempts to access a page that their role does not permit.

The application uses separate dashboards and permissions for regular users and administrators.

### Data Models

- `User` stores login details, personal profile information, account status, assigned roles, and linked vaccination information.
- `Role` and `Roles` define the application's authorization levels.
- `VaccineInformation` stores the name shown on the vaccine document, vaccination date, vaccine name, and number of doses received.
- `Email` sends account notifications through JavaMail.

The database relationship between a user and vaccination details is stored through JPA. A registered `User` may be connected to a `VaccineInformation` record containing the user's extracted vaccine document details.

### Repositories

Spring Data JPA repositories perform database operations without requiring most SQL to be written manually:

- `UserRepository` finds and saves user accounts.
- `RoleRepository` finds roles such as `ROLE_USER` and `ROLE_ADMIN`.
- `VaccineInformationRepository` saves and retrieves vaccine records.

### Amazon S3 Integration

`AmazonClient` manages the AWS S3 connection. After a QR code image is generated, this component uploads it to the configured S3 bucket and stores or returns the public file location. S3 is used so that the generated image can be associated with the application and accessed as a cloud-hosted file.

### PDF Processing

Apache PDFBox reads the uploaded vaccine PDF and converts its text contents into a string. The application then examines the document structure and known text positions to validate that it is a Canadian vaccine document and extract:

- Name on the document
- Vaccination date
- Vaccine name
- First or second dose information

The uploaded document must match the expected text layout. The validation is format-dependent and may reject legitimate documents if their PDF structure or wording differs from the format recognized by the application.

### QR Code Processing

ZXing creates a 500 x 500 pixel QR code from the extracted vaccine details. The QR code contains the holder's name, vaccination date, vaccine name, and dose count. The generated image is stored temporarily on the local system, uploaded to S3, and then associated with the user's account session.

### Eligibility Check

The application calculates the number of days between the vaccination date stored for the user and the current date. If the calculated period is 14 days or less, the user is shown as not eligible to travel or enter. If the period is longer than 14 days, the user is shown as eligible.

This is a simple demonstration rule implemented by the application and does not replace official government or health authority travel requirements.

## User and Administrator Workflows

### Registered User

1. The user registers with a username, password, and email address.
2. The password is encrypted with BCrypt before the account is saved.
3. The account is automatically assigned the `ROLE_USER` role.
4. The user signs in and is redirected to the user dashboard.
5. The user can complete or edit personal and contact information.
6. The user uploads a vaccine PDF.
7. The application validates and extracts the document details.
8. A QR code is generated and uploaded to S3.
9. The user can view their vaccine information and calculated eligibility status.

### Administrator

1. An account with `ROLE_ADMIN` signs in and is redirected to the admin dashboard.
2. The administrator can view registered account records.
3. The administrator can enable or disable a user's account.
4. The application sends an email notification when the account status changes.

## Technology Stack

### Backend

- Java 8
- Spring Boot 2.5.4
- Spring MVC
- Spring Security
- Spring Data JPA
- Hibernate
- Lombok
- JavaMail

### Frontend

- Thymeleaf
- HTML
- CSS
- JavaScript

### Database and Cloud

- MySQL
- Amazon S3
- AWS SDK for Java

### Document and QR Processing

- Apache PDFBox
- ZXing QR code library

### Build Tool

- Maven

## Project Structure

```text
Vaccine_Wallet/
├── pom.xml
├── mvnw
├── src/
│   ├── main/
│   │   ├── java/com/cloud/vaccinewallet/
│   │   │   ├── amazon/          # Amazon S3 integration
│   │   │   ├── beans/           # User, role, vaccine, and email models
│   │   │   ├── config/          # Security and authentication configuration
│   │   │   ├── controller/      # Web and file upload controllers
│   │   │   └── repositories/    # JPA repositories
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application.yml
│   │       ├── static/          # CSS, JavaScript, and images
│   │       └── template/        # Thymeleaf HTML templates
│   └── test/
└── README.md
```

## How It Works

1. A user creates an account and signs in.
2. The user uploads a valid vaccine PDF.
3. Apache PDFBox extracts text from the uploaded document.
4. The application checks the document format and extracts the vaccination details.
5. The vaccine information is saved and linked to the user's account.
6. ZXing generates a QR code containing the extracted information.
7. The QR code is uploaded to Amazon S3.
8. The user can view their vaccine details and travel or entry eligibility status.

## Application Flow

```mermaid
flowchart TD
    A[Visitor] --> B{Has an account?}
    B -->|No| C[Register]
    C --> D[Password encrypted with BCrypt]
    D --> E[Account saved with ROLE_USER]
    B -->|Yes| F[Sign in]
    E --> F
    F --> G[Spring Security authenticates user]
    G --> H{Assigned role?}
    H -->|ROLE_USER| I[User dashboard]
    H -->|ROLE_ADMIN| J[Administrator dashboard]

    I --> K[View or edit profile]
    I --> L[Upload vaccine PDF]
    L --> M[PDFBox extracts document text]
    M --> N{Valid Canadian vaccine document?}
    N -->|No| O[Show upload error]
    O --> L
    N -->|Yes| P[Extract name, date, vaccine, and dose]
    P --> Q[Save vaccine information]
    Q --> R[Generate QR code with ZXing]
    R --> S[Upload QR code to Amazon S3]
    S --> T[Display vaccine details]
    T --> U{Vaccine date is within 14 days?}
    U -->|Yes| V[Not eligible]
    U -->|No| W[Eligible]

    J --> X[View registered users]
    J --> Y[Enable or disable account]
    Y --> Z[Send account status email]
```

## UML Architecture Diagram

```mermaid
classDiagram
    class VaccineWalletApplication {
        +main(String[] args)
    }

    class SecurityConfig {
        +configure(HttpSecurity)
        +configure(AuthenticationManagerBuilder)
        +passwordEncoder() PasswordEncoder
    }

    class UserDetailsServiceImpl {
        +loadUserByUsername(String) UserDetails
    }

    class CustomeSuccessHandler {
        +onAuthenticationSuccess(...)
    }

    class HomeController {
        -AmazonClient amazonClient
        -UserRepository userRepository
        -RoleRepository roleRepository
        -VaccineInformationRepository vaccineInformationRepository
        -Email emailService
        +register(...)
        +generateQR(...)
        +editProfile(...)
        +enableDisable(...)
    }

    class BucketController {
        +uploadFile(...)
        +deleteFile(...)
    }

    class AmazonClient {
        +uploadFile(File, String)
        +deleteFileFromS3Bucket(String)
        -uploadFileTos3bucket(String, File)
    }

    class User {
        +Long id
        +String username
        +String encryptedPassword
        +Boolean enabled
        +String email
        +List~Role~ roles
        +VaccineInformation vaccine
    }

    class Role {
        +Long id
        +String rolename
    }

    class VaccineInformation {
        +Long id
        +String nameOnVaccine
        +LocalDate vaccineDate
        +String vaccineName
        +String noOfDose
    }

    class Email {
        +sendEmail(String, String, String)
    }

    class UserRepository
    class RoleRepository
    class VaccineInformationRepository

    VaccineWalletApplication --> HomeController
    VaccineWalletApplication --> BucketController
    SecurityConfig --> UserDetailsServiceImpl
    SecurityConfig --> CustomeSuccessHandler
    HomeController --> AmazonClient
    HomeController --> Email
    HomeController --> UserRepository
    HomeController --> RoleRepository
    HomeController --> VaccineInformationRepository
    BucketController --> AmazonClient
    UserRepository --> User
    RoleRepository --> Role
    VaccineInformationRepository --> VaccineInformation
    User "1" *-- "many" Role
    User "1" o-- "0..1" VaccineInformation
```

## Use Case Diagram

```mermaid
flowchart LR
    Visitor([Visitor])
    User([Registered User])
    Admin([Administrator])

    subgraph System["Vaccine Wallet System"]
        UC1[Register an account]
        UC2[Sign in]
        UC3[Edit personal profile]
        UC4[Upload vaccine PDF]
        UC5[Generate vaccine QR code]
        UC6[View vaccine information]
        UC7[Check eligibility status]
        UC8[View registered users]
        UC9[Enable or disable a user account]
        UC10[Receive account status notification]
    end

    Visitor --> UC1
    Visitor --> UC2

    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6
    User --> UC7
    User --> UC10

    Admin --> UC2
    Admin --> UC8
    Admin --> UC9
    Admin --> UC10

    UC4 -. includes .-> UC5
    UC5 -. includes .-> UC6
    UC6 -. includes .-> UC7
    UC9 -. triggers .-> UC10
```

## Use Case Summary

| Use Case | Actor | Description |
| --- | --- | --- |
| Register an account | Visitor | Creates a username and password and assigns the user role. |
| Sign in | User, Administrator | Authenticates credentials and redirects to the role-specific dashboard. |
| Edit personal profile | User | Updates profile, contact, address, health card, and account information. |
| Upload vaccine PDF | User | Uploads a Canadian vaccine PDF for validation and text extraction. |
| Generate vaccine QR code | User | Creates a QR code from extracted vaccine details and uploads it to Amazon S3. |
| View vaccine information | User | Displays the user's name, vaccine, date, and dose information. |
| Check eligibility status | User | Calculates whether 14 days or more have passed since vaccination. |
| View registered users | Administrator | Lists registered accounts and their status. |
| Enable or disable account | Administrator | Changes whether a user account can access the application. |
| Receive account status notification | User, Administrator | Sends an email after account approval or deactivation. |

## Prerequisites

- JDK 8
- Maven 3 or later
- MySQL
- An Amazon S3 bucket
- AWS access key and secret key
- A JavaMail-compatible email account

## Configuration

Create or update `src/main/resources/application.properties` with your MySQL connection details:

```properties
spring.jpa.database=mysql
spring.datasource.platform=mysql
spring.datasource.url=jdbc:mysql://localhost:3306/vaccine_wallet
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.jpa.hibernate.ddl-auto=update
```

Create or update `src/main/resources/application.yml` with AWS credentials and bucket details:

```yaml
amazonProperties:
  endpointUrl: https://s3.amazonaws.com
  accessKey: YOUR_AWS_ACCESS_KEY
  secretKey: YOUR_AWS_SECRET_KEY
  bucketName: YOUR_S3_BUCKET_NAME
```

Configure the application's mail sender in `application.properties` if email notifications are required:

```properties
spring.mail.host=YOUR_SMTP_HOST
spring.mail.port=587
spring.mail.username=YOUR_EMAIL_ADDRESS
spring.mail.password=YOUR_EMAIL_PASSWORD
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

Never commit real database passwords, AWS credentials, or email credentials to source control.

## Running the Application

From the project root:

```bash
./mvnw spring-boot:run
```

On Windows, use:

```bash
mvnw.cmd spring-boot:run
```

Then open:

```text
http://localhost:8080
```

## Testing

Run the test suite with:

```bash
./mvnw test
```

## Capstone Project Information

This project was created as a college capstone project to demonstrate a full-stack web application using Java, Spring Boot, database management, cloud storage, PDF processing, QR code generation, authentication, and role-based authorization.
