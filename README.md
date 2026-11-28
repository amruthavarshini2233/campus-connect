# CampusConnect — Campus Event Management Platform & DevOps CI/CD Pipeline

<p align="center">
  <img src="https://img.shields.io/badge/Java-21%20LTS-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-4.0.9-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Tests-59%20Passing-2ea44f?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Tests 59 Passing" />
</p>

---

## 📌 Executive Summary

**CampusConnect** is a modern, enterprise-grade campus event management and digital ticketing web application. It automates college event discovery, real-time seat inventory reservation, verified digital attendee pass issuance, and comprehensive administrative oversight.

The project features a complete **DevOps CI/CD Automation Pipeline** spanning Git/GitHub version control, Maven build lifecycle validation, automated unit and integration testing, Jenkins declarative CI/CD orchestration, and Docker containerization.

> **🚀 Automated CI/CD Active**: Every commit pushed to the `main` branch automatically triggers Jenkins SCM polling (`* * * * *`), compiles source code, executes all 59 JUnit tests, packages the production JAR artifact, and builds a production-ready Docker container image.

---

## 📑 Project Documentation & Reports

| Document | Format | Description |
| :--- | :---: | :--- |
| [**`CampusConnect_Documentation.docx`**](./CampusConnect_Documentation.docx) | Word `.docx` | Complete technical architecture, setup guide, execution workflows, and dependency usage specification. |
| [**`devops_amrutha.pdf`**](./devops_amrutha.pdf) | PDF Report | DevOps Case Study report covering automated pipelines, containerization, and evaluation. |
| [**`Jenkinsfile`**](./Jenkinsfile) | Declarative Pipeline | Multi-stage Jenkins pipeline configuration for automated build, test, and container packaging. |
| [**`Dockerfile`**](./Dockerfile) | Multi-stage Docker | Minimal, secure Alpine Linux multi-stage runtime build with non-root security. |
| [**`docker-compose.yml`**](./docker-compose.yml) | Compose Stack | Multi-container stack deploying the CampusConnect Web App and MySQL 8.0 server. |

---

## 🧭 Table of Contents

- [📌 Executive Summary](#-executive-summary)
- [📑 Project Documentation & Reports](#-project-documentation--reports)
- [🏛️ System Architecture & Workflow](#️-system-architecture--workflow)
- [✨ Key Features](#-key-features)
  - [Student Portal](#student-portal)
  - [Admin Management Suite](#admin-management-suite)
  - [Security & RBAC](#security--rbac)
- [🔄 DevOps CI/CD Pipeline](#-devops-cicd-pipeline)
- [🛠️ Technology Stack](#️-technology-stack)
- [📦 Project Directory Structure](#-project-directory-structure)
- [⚡ Quick Start & Execution Modes](#-quick-start--execution-modes)
  - [Port Assignment Matrix](#port-assignment-matrix)
  - [1. Running Natively via Maven (Port 8081)](#1-running-natively-via-maven-port-8081)
  - [2. Running via Docker Container (Port 8082)](#2-running-via-docker-container-port-8082)
  - [3. Running Full Stack with Docker Compose](#3-running-full-stack-with-docker-compose)
- [⚙️ Prerequisites & Environment Setup](#️-prerequisites--environment-setup)
- [🔐 Default System Credentials](#-default-system-credentials)
- [🔨 Apache Maven Build System & Lifecycle](#-apache-maven-build-system--lifecycle)
- [📚 Dependencies Usage Specification](#-dependencies-usage-specification)
- [🧪 Testing & Quality Assurance](#-testing--quality-assurance)
- [📄 License](#-license)

---

## 🏛️ System Architecture & Workflow

```mermaid
flowchart TD
    User["Student / Administrator Browser"] -->|HTTP Requests| Sec["Spring Security 6 (RBAC & CSRF)"]
    
    subgraph AppServer ["CampusConnect Spring Boot App (:8081 / :8082)"]
        Sec -->|Public Routes| AuthCtrl["AuthController (/login, /register)"]
        Sec -->|ROLE_STUDENT| StdCtrl["Student Controllers (/explore, /events, /my-registrations)"]
        Sec -->|ROLE_ADMIN| AdmCtrl["Admin Controllers (/admin/dashboard, /admin/events, /admin/users)"]
        
        AuthCtrl --> SvcLayer["Service Layer (EventService, RegistrationService, EmailService)"]
        StdCtrl --> SvcLayer
        AdmCtrl --> SvcLayer
        
        SvcLayer --> Repo["Spring Data JPA Repositories"]
        SvcLayer --> Mail["Email Notification Service"]
    end
    
    Repo -->|HikariCP / JDBC| DB[("MySQL 8.0 Database (Port 3306)")]
    Mail -.->|SMTP / Fallback Log| Notification["Attendee Email Notifications"]
```

---

## ✨ Key Features

### Student Portal
- **Interactive Event Catalog**: Dynamic search and category filters (*Technical, Workshop, Hackathon, Cultural*).
- **Real-Time Seat Management**: Prevents overbooking using database transactions with remaining seat counters.
- **Verified Digital Passes**: Generates formatted digital event passes with unique reference codes (e.g., `CC-REG-55`).
- **Attendee Dashboard**: Real-time overview of active, upcoming, and past event passes with digital ticket views and cancellation options.
- **Booking Confirmations**: Dispatches automated booking confirmation emails with venue details and schedule information.

### Admin Management Suite
- **KPI Summary Dashboard**: Real-time metrics for total events, active registrations, registered students, and capacity alerts.
- **Event Lifecycle Operations**: Full lifecycle control — create, edit, publish (`OPEN`), cancel (`CANCELLED`), or mark completed.
- **Attendee Roster Management**: Search registrations by student name, roll number, or pass code; filter by status; export lists.
- **Student User Administration**: Search student accounts, inspect registration histories, and toggle active/disabled states.
- **Visual Analytics & Reports**: Graphical interactive charts (Chart.js) depicting registration trends and capacity utilization.

### Security & RBAC
- **Strict Role-Based Access Control**: Clean separation between `ROLE_STUDENT` and `ROLE_ADMIN`.
- **Password Protection**: BCrypt one-way hashing with salt factor 10.
- **CSRF & Session Hardening**: Enforces CSRF token verification and session fixation protection on all state-altering forms.

---

## 🔄 DevOps CI/CD Pipeline

The project implements a complete, automated DevOps delivery pipeline:

```mermaid
flowchart LR
    Dev["Developer Workstation"] -->|1. git push origin main| GH["GitHub Repository"]
    GH -->|2. Automated SCM Poll| Jen["Jenkins CI/CD Server (:8080)"]
    
    subgraph JenkinsPipeline ["Jenkins Declarative Pipeline"]
        S1["1. Checkout SCM"] --> S2["2. Compile Source"]
        S2 --> S3["3. Run 59 Tests"]
        S3 --> S4["4. Package JAR"]
        S4 --> S5["5. Build Docker Image"]
    end
    
    Jen --> S1
    S5 -->|Tagged Image| DkEngine["Docker Engine"]
    DkEngine -->|Deploy Container| Prod["Containerized App (:8082)"]
```

### Jenkins Pipeline Stages:
1. **Checkout SCM**: Checks out the latest source code from GitHub `main`.
2. **Compile**: Validates Java 21 syntax and compiles classes via `mvnw clean compile`.
3. **Run Tests**: Executes 59 JUnit 5 and Spring Boot integration tests; publishes XML reports to Jenkins.
4. **Package JAR**: Packages the executable Spring Boot fat JAR into `target/` and archives it.
5. **Build Docker Image**: Builds the lightweight Alpine production container image tagged as `campusconnect:latest`.

---

## 🛠️ Technology Stack

| Layer | Component | Version | Purpose |
| :--- | :--- | :---: | :--- |
| **Backend** | Spring Boot | 4.0.9 | Web MVC, Data JPA, Security, and REST APIs |
| **Runtime** | Eclipse Temurin JDK | Java 21 (LTS) | Core platform and compiler |
| **View Engine** | Thymeleaf | 3.1+ | Server-side dynamic HTML rendering |
| **Security** | Spring Security | 6.x | RBAC authentication, authorization, and CSRF defense |
| **Persistence** | Hibernate ORM | 7.x | Relational entity mapping and transaction management |
| **Database** | MySQL Server | 8.0 | Relational database storage |
| **Frontend UI** | Bootstrap & Icons | 5.3 | Responsive UI components and layout styling |
| **Analytics** | Chart.js | 4.4 | Interactive reporting charts in Admin Workspace |
| **Build Tool** | Apache Maven | 3.9+ | Dependency resolution and artifact lifecycle |
| **CI/CD** | Jenkins | 2.4+ LTS | Automated pipeline continuous integration |
| **Container** | Docker & Compose | 24.0+ | Multi-stage image build and multi-container orchestration |

---

## 📦 Project Directory Structure

```text
campusconnect/
├── .mvn/wrapper/                 # Maven wrapper binaries & properties
├── src/
│   ├── main/
│   │   ├── java/com/campusconnect/campusconnect/
│   │   │   ├── config/           # SecurityConfig, MvcConfig, DataInitializer
│   │   │   ├── controller/       # Admin, Auth, Event, Home, Registration controllers
│   │   │   ├── dto/              # Transfer objects (EventForm, DashboardStatsDto)
│   │   │   ├── exception/        # Custom domain exception handlers
│   │   │   ├── model/            # JPA Entities (User, Event, EventRegistration, Role, EventStatus)
│   │   │   ├── repository/       # Spring Data JPA interfaces
│   │   │   └── service/          # Business services (Event, Registration, Email)
│   │   └── resources/
│   │       ├── static/css/       # Custom design system (style.css)
│   │       ├── templates/        # Thymeleaf HTML views (admin, auth, events, fragments)
│   │       └── application.properties # Database, server, and mail configuration
│   └── test/java/com/campusconnect/campusconnect/
│       ├── controller/           # Web MVC mock endpoint tests
│       ├── security/             # Role authorization and access boundary tests
│       └── service/              # Business unit tests (Event, Registration, Email)
├── CampusConnect_Documentation.docx # Comprehensive Word documentation manual
├── devops_amrutha.pdf            # DevOps project and case study report
├── Dockerfile                    # Multi-stage production container build definition
├── .dockerignore                 # Container build exclusion rules
├── docker-compose.yml            # Multi-container service stack (App + MySQL)
├── Jenkinsfile                   # Declarative CI/CD pipeline automation script
├── mvnw / mvnw.cmd               # Cross-platform Maven wrapper scripts
├── pom.xml                       # Maven dependencies and build plugins
├── run-maven.bat                 # 1-click batch launcher for Maven (Port 8081)
├── run-docker.bat                # 1-click batch launcher for Docker (Port 8082)
└── README.md                     # Project documentation
```

---

## ⚡ Quick Start & Execution Modes

### Port Assignment Matrix
To ensure local development and container testing can operate simultaneously without socket conflicts, ports are permanently separated:

| Environment | Host Port | Target URL | Launch Method |
| :--- | :---: | :---: | :--- |
| **Native Maven** | `8081` | `http://localhost:8081` | `run-maven.bat` or `.\mvnw.cmd spring-boot:run` |
| **Docker Container** | `8082` | `http://localhost:8082` | `run-docker.bat` or `docker run ...` |
| **Jenkins CI/CD** | `8080` | `http://localhost:8080` | Windows Service / Web Console |
| **MySQL Database** | `3306` | `localhost:3306` | MySQL Server / XAMPP / Docker |

---

### 1. Running Natively via Maven (Port 8081)

**Option A (1-Click Batch File)**:
Double-click [`run-maven.bat`](./run-maven.bat) in the project root.

**Option B (Command Line)**:
```powershell
# Windows PowerShell / CMD
.\mvnw.cmd spring-boot:run

# Linux / macOS
chmod +x mvnw
./mvnw spring-boot:run
```

Access the native application at: **`http://localhost:8081`**

---

### 2. Running via Docker Container (Port 8082)

**Option A (1-Click Batch File)**:
Double-click [`run-docker.bat`](./run-docker.bat) in the project root.

**Option B (Manual Commands)**:
```powershell
# 1. Build the production Docker image
docker build -t campusconnect:latest .

# 2. Run the container mapped to port 8082
docker run -d -p 8082:8081 --name campusconnect-app campusconnect:latest
```

> **Note**: The Dockerfile automatically pre-configures `host.docker.internal:3306` so the container connects seamlessly to your host MySQL database without requiring manual environment flags.

Access the containerized application at: **`http://localhost:8082`**

---

### 3. Running Full Stack with Docker Compose

To run both the application and an isolated MySQL 8.0 database in separate containers:

```powershell
# Build images and start multi-container stack in background
docker compose up --build -d

# Check running services
docker compose ps

# View live application logs
docker compose logs -f app

# Stop all containers and network
docker compose down
```

Access Compose app at: **`http://localhost:8082`**

---

## ⚙️ Prerequisites & Environment Setup

1. **Java Development Kit (JDK 21)**:
   - Install Eclipse Temurin JDK 21 or Oracle JDK 21.
   - Verify via `java -version` and `javac -version`.
2. **Git**:
   - Install Git and verify via `git --version`.
3. **Database (MySQL 8.0 or XAMPP)**:
   - Ensure MySQL service is running on port `3306`.
   - Create the database schema:
     ```sql
     CREATE DATABASE IF NOT EXISTS campusconnect CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
     ```
4. **Docker Desktop**:
   - Ensure Docker Desktop is installed with the WSL 2 backend enabled and the engine is running.
5. **Jenkins**:
   - Ensure Jenkins is running on port `8080`.

---

## 🔐 Default System Credentials

Default accounts are automatically seeded on application startup:

| Role | Email / Username | Password | Access Area |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@campusconnect.edu` | `Admin@12345` | `/admin/**` (Full Administrative Suite) |
| **Student (Demo)** | `student@college.edu` | `Student@123` | `/explore`, `/events/**`, `/my-registrations/**` |
| **Guest Student** | `diya.patel@college.edu` | `Student@123` | Student Portal Access |

---

## 🔨 Apache Maven Build System & Lifecycle

**Apache Maven** is the project comprehension and build automation tool driving CampusConnect. It handles dependency resolution, Java 21 compilation, automated test execution, packaging, and integration with both the **Jenkins CI/CD pipeline** and **Docker multi-stage builds**.

```mermaid
flowchart LR
    POM["pom.xml\n(Config & Dependencies)"] --> Clean["1. clean\n(Wipe target/)"]
    Clean --> Compile["2. compile\n(Compile Java 21)"]
    Compile --> Test["3. test\n(Run 59 JUnit Tests)"]
    Test --> Pkg["4. package\n(Create JAR)"]
    Pkg --> Repack["5. spring-boot-maven-plugin\n(Embed Tomcat & Dependencies)"]
    Repack --> Artifact["target/campusconnect-0.0.1-SNAPSHOT.jar"]
```

### 1. Why Maven Wrapper (`mvnw` / `mvnw.cmd`)?
CampusConnect bundles the official **Maven Wrapper**, providing key architectural advantages:
- **Zero Pre-Installation Required**: Neither developers nor Jenkins CI/CD agents need Apache Maven installed on their host machine. The wrapper automatically downloads and verifies the official Maven binary (`3.9.x`) on first execution.
- **Deterministic Builds**: Eliminates version drift and environment-specific discrepancies between local development laptops, the Jenkins Windows build service, and the Docker Alpine Linux builder.
- **Cross-Platform Execution**:
  - **Windows (PowerShell / CMD)**: `.\mvnw.cmd <goals>`
  - **Linux / macOS / Alpine Container**: `./mvnw <goals>`

### 2. Maven Standard Directory Layout
CampusConnect strictly adheres to standard Maven project directory conventions:

| Path / Directory | Role & Description |
| :--- | :--- |
| **`pom.xml`** | Project Object Model declaring Spring Boot parent `4.0.9`, Java 21 properties, dependencies, and plugins. |
| **`.mvn/wrapper/`** | Contains wrapper configuration (`maven-wrapper.properties`) and runtime JAR. |
| **`src/main/java/`** | Application production source code, Spring MVC controllers, services, repositories, and entities. |
| **`src/main/resources/`** | Static assets (`/css`), Thymeleaf HTML view templates (`/templates`), and `application.properties`. |
| **`src/test/java/`** | Automated unit and integration test suites (JUnit 5, MockMvc, Spring Security Test). |
| **`target/`** | Generated build output directory containing compiled `.class` files, Surefire test reports, and final JAR. |

### 3. Essential Maven Lifecycle Commands

| Command | Lifecycle Phase | Operational Purpose in CampusConnect |
| :--- | :--- | :--- |
| `.\mvnw.cmd clean` | Clean | Deletes the `target/` directory, wiping previously compiled classes and old JAR artifacts. |
| `.\mvnw.cmd compile` | Compile | Compiles Java 21 source classes from `src/main/java` to `target/classes`. |
| `.\mvnw.cmd test-compile` | Test Compile | Compiles test source classes from `src/test/java` to `target/test-classes`. |
| `.\mvnw.cmd test` | Test | Executes all 59 JUnit 5 test cases and produces XML test reports in `target/surefire-reports/`. |
| `.\mvnw.cmd package` | Package | Compiles code, runs all tests, and packages the production executable fat JAR into `target/`. |
| `.\mvnw.cmd package -DskipTests` | Package | Compiles and packages the JAR while skipping tests (used in Docker builds for speed). |
| `.\mvnw.cmd spring-boot:run` | Plugin Goal | Starts the application locally in development mode on port `8081` with live reload support. |
| `.\mvnw.cmd dependency:tree` | Dependency Goal | Outputs the complete hierarchical tree of direct and transitive dependencies to detect version conflicts. |
| `.\mvnw.cmd dependency:go-offline` | Dependency Goal | Pre-downloads all dependencies and plugins to the local repository (leveraged in Docker caching). |

### 4. Spring Boot Maven Plugin (`spring-boot-maven-plugin`)
Declared in `pom.xml`, this plugin powers critical application runtime packaging:
- **Executable Fat JAR Repackaging**: Transforms standard Java archives into self-contained executable JARs with an embedded Apache Tomcat web server and all library JARs bundled under `BOOT-INF/lib/`.
- **Custom Classloader**: Injects Spring Boot's `JarLauncher` so the application can run directly using `java -jar app.jar` without an external application server.
- **Local Development Execution**: Powers the `.\mvnw.cmd spring-boot:run` command, linking local environment variables and database configurations.

### 5. Maven's Role in CI/CD & Containerization
- **In Jenkins CI/CD**:
  - Stage `Compile`: Executes `.\mvnw.cmd clean compile`
  - Stage `Run Tests`: Executes `.\mvnw.cmd test` and records `target/surefire-reports/*.xml` in the JUnit test report viewer.
  - Stage `Package JAR`: Executes `.\mvnw.cmd package -DskipTests` and archives the resulting JAR artifact.
- **In Docker Multi-Stage Build**:
  - Layer 1: Copies `pom.xml` and runs `./mvnw dependency:go-offline -B` to cache dependencies in a dedicated Docker layer.
  - Layer 2: Copies `src/` and runs `./mvnw clean package -DskipTests -B` to build the standalone production artifact.

---

## 📚 Dependencies Usage Specification

All libraries are defined in [`pom.xml`](./pom.xml) and resolved by Maven:

| Dependency Artifact | Purpose & Role in CampusConnect |
| :--- | :--- |
| **`spring-boot-starter-webmvc`** | Core web framework providing `DispatcherServlet`, REST controllers (`@Controller`, `@GetMapping`), request routing, and JSON/Form converters. |
| **`spring-boot-starter-data-jpa`** | Simplifies database operations using Spring Data repositories, EntityManager, and declarative transaction management (`@Transactional`). |
| **`mysql-connector-j`** | Official MySQL 8/9 JDBC driver enabling high-performance connection pooling via HikariCP. |
| **`spring-boot-starter-thymeleaf`** | Server-side template engine that dynamically compiles HTML5 views with models without requiring a Node.js server. |
| **`thymeleaf-extras-springsecurity6`** | Provides Thymeleaf security dialects (`sec:authorize="hasRole('ADMIN')"`, `sec:authentication="name"`) for conditional UI rendering. |
| **`spring-boot-starter-security`** | Enterprise-grade security handling HTTP basic and form-based authentication, CSRF validation, and BCrypt password encryption. |
| **`spring-boot-starter-validation`** | Jakarta Bean Validation (Hibernate Validator) validating user input forms (`@NotBlank`, `@Min`, `@Email`, `@Size`). |
| **`spring-boot-starter-mail`** | Provides `JavaMailSender` for sending pass confirmation emails, with graceful simulation fallback when SMTP is disabled. |
| **`spring-boot-starter-*-test`** | Suite of test frameworks (JUnit 5, Mockito, Spring Security Test, MockMvc) for testing web layers and business logic. |

---

## 🧪 Testing & Quality Assurance

The application includes an automated test suite executed during both Maven builds and the Jenkins CI/CD pipeline:

```powershell
.\mvnw.cmd test
```

### Test Suite Execution Summary:

| Test Class | Tests Run | Failures | Scope & Functionality Tested |
| :--- | :---: | :---: | :--- |
| **`EventServiceTest`** | 12 | 0 | Event creation, capacity updates, deadline enforcement, status transitions |
| **`RegistrationServiceTest`** | 13 | 0 | Pass registration, duplicate prevention, capacity enforcement, cancellation |
| **`EmailServiceTest`** | 4 | 0 | Booking confirmation emails, simulated and live SMTP dispatch |
| **`SecurityAccessTest`** | 8 | 0 | Role permissions, anonymous route restrictions, admin boundaries |
| **`WebControllersTest`** | 21 | 0 | Web view rendering, form submissions, redirects, flash attributes |
| **`CampusconnectApplicationTests`** | 1 | 0 | Spring context bootstrap, database connectivity, and queries |
| **Total Test Suite** | **59** | **0** | **100% Pass Rate across all unit and integration tests** |

---

## 📄 License
This project is developed for educational, academic evaluation, and DevOps portfolio purposes.
