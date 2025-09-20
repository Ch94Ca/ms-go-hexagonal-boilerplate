# ms-go-hexagonal-boilerplate — Go Hexagonal Microservice Boilerplate

[![License: Apache](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
![Docker: Build](https://img.shields.io/badge/Docker-Cloud_Build-blue.svg)
![Docs: Swagger Ui](https://img.shields.io/badge/Docs-Swagger_UI-green.svg)
[![Go Report Card](https://goreportcard.com/badge/github.com/Ch94Ca/ms-go-hexagonal-boilerplate)](https://goreportcard.com/report/github.com/Ch94Ca/ms-go-hexagonal-boilerplate)

## ✨ Context

**ms-go-hexagonal-boilerplate** is a production-ready starter template for building modern, scalable microservices in Go. Built on the Hexagonal architecture, this boilerplate accelerates new project setup with best practices in structure, modularity, logging, infrastructure, and testing.

## 🎯 Goals

* Provide a robust, clean foundation for domain-centric Go microservices

## 🚀 Key Features

* Ready-to-adapt structure supporting both REST APIs and asynchronous messaging

* Sample domain logic, repositories, service layers, and adapters
* Healthcheck endpoints, logging, and error handling included

## 🛠️ Architecture & Patterns

* **Hexagonal (Clean) Architecture**: Clear separation between domain logic, adapters, application layer, and infrastructure

* **Strategy Pattern**: Allows plugging in different business rule or algorithms at runtime

* **Repository Pattern**, **Service Layer & DTOs**: To maximize modularity and testability

* **Worker pool (concurrency)**: Efficient parallel processing of Kafka events

## ⚙️ Tech Stack

* **Language**: Go (Golang)

* **HTTP Framework**: Gin

* **Relational Database**: PostgreSQL (with GORM)

* **NoSQL Database**: MongoDB (for logs/history)

* **Messaging**: Kafka (asynchronous events)

* **Logging**: Uber Zap (structured logs for APIs and workers)

* **API Documentation**: Swagger/OpenAPI (via gin-swagger)

* **Orchestration**: Docker Compose (local stack)

* **Testing**: Go Testing, testify/mock

## 📡 RESTful Endpoints

* **GET /health** — Simple healthcheck endpoint

## ▶️ Getting Started

```console
# Requirements: Docker + Docker Compose installed

# Clone the repository
git clone https://github.com/Ch94Ca/ms-go-hexagonal-boilerplate.git
cd ms-go-hexagonal-boilerplate

# (First time only) Create the shared external Docker network:
docker network create ms-go-hexagonal-boilerplate-network

# Start infrastructure services (Postgres, Kafka, Mongo, etc):
docker-compose -f docker-compose.infra.yaml up -d

# Run database migrations
docker-compose -f docker-compose.migrate.yaml up -d

# Start the API (run this each time you want to update code or restart just the API):
docker-compose -f docker-compose.api.yaml up --build -d

# Access the Swagger documentation:
# http://localhost:8080/swagger/index.html
```

## 🧭 Using This Boilerplate

After cloning, update go.mod with your module name and replace the sample logic in internal/ with your actual domain. Each module is documented to guide adaptation to your specific use case.

## 🗂️ Project Structure

```text
    ms-go-hexagonal-boilerplate/

    ├── api/

    │ ├── docs/

    │ └── examples/

    ├── cmd/

    │ └── api/

    ├── docker/

    │ ├── config/

    │ ├── dockerfiles/

    │ └── volumes/

    ├── internal/

    │ ├── app/

    │ ├── domain/

    │ ├── infra/

    │ ├── strategy/

    │ └── tests/

    ├── scripts/

    │ ├── kafka/

    │ ├── migrations/

    │ ├── seed/

    │ └── utils/

    ├── .gitattributes

    ├── .gitignore

    ├── LICENSE

    ├── README.md

    └── go.mod
```

### Directory Descriptions

* **api/**:
    Contains everything related to the API contracts, such as documentation (e.g., Swagger/OpenAPI files) and sample requests and responses.

* **cmd/**:
    Holds the application's entry points. Each subdirectory represents a distinct runnable service or executable, such as the main API server or background workers.

* **docker/**:
    Stores Docker-related files, including service configurations, Dockerfiles for building images, and data volumes for development or testing environments.

* **internal/**: This is the core business logic of the application.

    * **app/**: 
        Application layer containing use cases, operations, and orchestration logic.
        domain/: Domain models, entities, interfaces, and pure business rules.

    * **infra/**:
        Infrastructure implementations for things like databases, external APIs, messaging, and support libraries.

    * **strategy/**: 
        Pluggable business strategies or interchangeable components implementing domain interfaces.

    * **tests/**: 
        Helpers, mocks, and base classes for reusable testing utilities.

* **scripts/**: Auxiliary scripts to automate, seed, migrate, or maintain the system.

    * **kafka/**: 
    Scripts to create Kafka topics or set up the messaging infrastructure.
    migrate/: Database migration scripts or helpers.

    * **seed/**: 
    Scripts for populating development or demo data.
    utils/: Miscellaneous utilities, such as advanced health checks or cleanup tasks.

    * **migrations/**:
        Database schema migration files for PostgreSQL. Contains versioned SQL scripts to create, modify, and rollback database structure changes. Each migration includes both `.up.sql` (apply changes) and `.down.sql` (rollback changes) files to ensure safe database evolution across environments.

* **.gitattributes, .gitignore**:
    Git versioning and configuration files.

* **LICENSE**:
    The project's license terms.

* **README.md**:
    Project overview, structure, and instructions.

* **go.mod**:
    Go module definition and dependency management.

## 🧪 Testing

You’ll find unit tests covering:

* Domain business logic
* Application and integration services

Run all tests:

```console
go test ./...
```

## 🔗 API Documentation (Swagger)

Once running, docs are available at:

http://localhost:8080/swagger/index.html

## 📄 License

Distributed under the Apache 2.0 License.

See the LICENSE file for details.