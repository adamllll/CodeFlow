# AGENTS.md

This file provides guidance to Qoder (qoder.com) when working with code in this repository.

## Project Overview

PaiCoding is a Spring Boot-based community platform for technical content sharing. Multi-module Maven project with layered architecture separating API definitions, business logic, core utilities, frontend resources, and web endpoints.

## Build and Test Commands

### Important Notes
- **Project JDK**: This project uses Java 8
- **Local Environment**: Current local JDK is Java 21
- **Build Commands**: DO NOT use `mvn clean` commands due to JDK version mismatch (Java 21 vs Java 8). This will cause compilation errors with Lombok and other annotation processors.


## Architecture

### Module Dependencies
```
codeflow-web
├── depends on: codeflow-ui, codeflow-service
│
codeflow-service
├── depends on: codeflow-core, codeflow-api
│
codeflow-core
├── depends on: codeflow-api
│
codeflow-api
└── (base module: entities, DTOs, VOs, enums)
```

### Key Modules
- **codeflow-api**: Entity definitions, DTOs, VOs, common enums
- **codeflow-core**: Utilities, search, cache, recommendations, common components
- **codeflow-service**: Business logic, MyBatis-Plus database operations
- **codeflow-ui**: Thymeleaf templates, JavaScript, CSS, static resources
- **codeflow-web**: Controllers, REST endpoints, `QuickForumApplication` entry point, global exception handling, authentication

### Configuration Structure
- Environment configs in `codeflow-web/src/main/resources-env/<env>/`
  - `application-dal.yml`: Database config
  - `application-image.yml`: Image upload config
  - `application-web.yml`: Web config
- Main configs in `codeflow-web/src/main/resources/`
  - `application.yml`: Main entry
  - `application-config.yml`: Site configuration
  - `logback-spring.xml`: Logging

### Technology Stack
- Spring Boot 2.7.1, Java 8+
- MyBatis-Plus for ORM
- Thymeleaf for SSR
- Redis for caching/sessions
- ElasticSearch for search
- RabbitMQ for messaging
- MongoDB for NoSQL
- Liquibase for schema migrations (in `codeflow-web/src/main/resources/liquibase`)

## Development Guidelines

### Database Changes
- Add Liquibase changesets to `codeflow-web/src/main/resources/liquibase`
- Database auto-creates on first startup (default: `paicoding`)
- Use MyBatis-Plus for database operations
- Entity classes in codeflow-api module

### Adding New Features
- Follow layered architecture: API → Service → Core
- Check existing code patterns in neighboring files
- Use libraries already present in the project (check root `pom.xml`)
- Frontend changes go in codeflow-ui module

### API Documentation
- Swagger UI available at `/doc.html`
- Uses Knife4j (knife4j-openapi2-spring-boot-starter)

### Testing
- Supports JUnit and Spock (Groovy-based BDD)
- Test files in `codeflow-web/src/test/java` and `codeflow-web/src/test/groovy`
