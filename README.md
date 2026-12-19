
# ⚡ Distributed-ai-web-platform

An AI-powered SaaS platform that transforms natural language prompts into fully functional, runnable web applications with live previews.

Inspired by platforms like Lovable/Bolt.new, this project is built from the ground up, covering the complete application generation lifecycle — from LLM orchestration and AI-powered code generation to containerized execution in isolated Kubernetes pods.


---

## 🛠️ Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-brightgreen?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-Authentication-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![REST API](https://img.shields.io/badge/REST-APIs-02569B?style=for-the-badge&logo=fastapi&logoColor=white)

**AI Integration**

![Spring AI](https://img.shields.io/badge/Spring_AI-LLM_Orchestration-6DB33F?style=for-the-badge&logo=spring&logoColor=white)

**Real-Time Communication**

![SSE](https://img.shields.io/badge/Server--Sent_Events-Real--Time_Streaming-FF6F00?style=for-the-badge&logo=socketdotio&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Frontend-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Dynamic_Rendering-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**Data & Storage**

![Redis](https://img.shields.io/badge/Redis-Project_URL_Storage-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Build & Development**

![Maven](https://img.shields.io/badge/Maven-Build_Tool-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Git](https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-IDE-000000?style=for-the-badge&logo=intellijidea&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-API_Testing-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
---

## ✨ Features

### 🤖 AI-Powered Code Generation

* Generate React applications from natural-language prompts.
* Uses **Spring AI** to integrate generative AI capabilities.
* Processes structured prompts to improve generated code quality.
* Generates ready-to-run React application code dynamically.

### ⚡ Real-Time AI Code Streaming

Taskly uses **Server-Sent Events (SSE)** to stream AI-generated code to the frontend in real time.

Instead of waiting for the entire AI response, users can see the generated code progressively.

```text
AI Model
   │
   │ Generated Code
   ▼
Spring Boot Backend
   │
   │ SSE Stream
   ▼
React Frontend
   │
   ▼
Real-Time Code Display
```

This improves the perceived responsiveness of the application during AI generation.

---

## 🖥️ Live Application Preview

Taskly provides an in-browser preview environment for generated React applications.

The workflow is:

```text
Natural Language Prompt
          │
          ▼
     AI Generation
          │
          ▼
    React Source Code
          │
          ▼
   Compile / Execute
          │
          ▼
    Live Application
       Preview
```

Users can therefore move from an idea to a working application without manually creating the initial project structure.

---

## 🔧 Automatic Code Repair

AI-generated code may sometimes contain syntax or implementation issues.

Taskly includes an automatic repair mechanism that helps identify and correct generated code problems before the application is presented for preview.

This improves the reliability of AI-generated applications and reduces the need for manual corrections.

---

## 🔐 Authentication & Authorization

The backend APIs are secured using **Spring Security**.

Security functionality includes:

* User authentication
* Authorization
* Role-Based Access Control (RBAC)
* Protected REST APIs
* Project-level access control

---

## 📧 Email Invitation Workflow

Taskly supports an email-based invitation workflow that allows users to invite other users to collaborate on projects.

The workflow can be represented as:

```text
Project Owner
     │
     │ Send Invitation
     ▼
Email Invitation
     │
     ▼
Invited User
     │
     ▼
Project Access
```

---

## 🔗 Generated Project URLs

One of the important parts of Taskly is storing the URLs of generated projects.

When Taskly creates and makes a generated application available, the resulting **project URL is stored in Redis**.

```text
Generated Application
        │
        ▼
   Project URL
        │
        ▼
      Redis
        │
        ▼
 Retrieve Project URL
        │
        ▼
 Access Generated App
```

### Redis Usage

Redis is primarily used in Taskly for:

* Storing generated project URLs
* Quickly retrieving project URLs
* Providing fast access to generated application locations

This allows the application to efficiently map generated projects to their accessible URLs.

---

## 💳 Token-Based AI Usage

Taskly uses a token-based model to monitor AI consumption.

The system can track AI usage and apply generation limits based on the user's subscription tier.

```text
User
 │
 ▼
AI Generation Request
 │
 ▼
Token Consumption
 │
 ▼
Usage Tracking
 │
 ▼
Subscription Limit
 │
 ├── Within Limit
 │       │
 │       ▼
 │   Generate App
 │
 └── Limit Exceeded
         │
         ▼
      Reject Request
```

This provides the foundation for implementing usage-based AI billing and subscription plans.

---

## 🏗️ System Architecture


<img width="741" height="570" alt="image" src="https://github.com/user-attachments/assets/67bd27d1-e1b8-4389-85be-da4df83c501a" />




---

## 🔄 Application Workflow

### Step 1 — Enter Prompt

The user describes the application they want to create.

Example:

```text
Create a task management application with a dashboard,
sidebar navigation, task creation, and task filtering.
```

### Step 2 — Backend Processing

The React frontend sends the prompt to the Spring Boot backend through a REST API.

### Step 3 — AI Code Generation

Spring AI processes the prompt and communicates with the configured AI model to generate the required React application.

### Step 4 — Real-Time Streaming

The generated response is streamed back to the frontend using SSE.

```text
AI Response
    │
    ├── Code chunk 1 ──► Frontend
    ├── Code chunk 2 ──► Frontend
    ├── Code chunk 3 ──► Frontend
    ├── Code chunk 4 ──► Frontend
    │
    ▼
Complete React Application
```

### Step 5 — Code Repair

The generated code is checked and automatic repair mechanisms are used when necessary.

### Step 6 — Application Preview

The generated React application is compiled and rendered in the browser.

### Step 7 — Project URL Storage

The generated application's project URL is stored in **Redis**, allowing it to be retrieved efficiently.

---

## 🧪 Example Prompt

Try a prompt such as:

```text
Create a modern expense tracker with a dashboard,
monthly spending statistics, category filters,
and a form to add new expenses.
```

Taskly processes the prompt, generates the React application, streams the generated code in real time, and provides a live preview.

---

## 📈 Key Engineering Highlights

* Built an AI-powered application generation workflow using **Spring AI**.
* Implemented **SSE-based real-time AI code streaming**.
* Developed dynamic **React application generation and live preview**.
* Implemented automatic code repair for generated applications.
* Designed secure REST APIs using **Spring Security**.
* Implemented **Role-Based Access Control (RBAC)**.
* Integrated **Redis for generated project URL storage and fast retrieval**.
* Built an email-based project invitation workflow.
* Implemented token-based AI usage tracking and generation limits.
* Designed the application as a full-stack SaaS-style platform.

---

## Architectural Evolution

This project evolved through two architectural phases, starting as a monolithic application and later being redesigned as a distributed microservices platform.

### Phase 1: The Monolithic Foundation — Taskly App Builder

The original implementation of the AI-powered application builder, developed using a monolithic architecture to validate the product idea and establish the complete application generation workflow.

### Phase 2: Transitioning to Distributed Microservices

The redesigned implementation, built using six independent Java microservices to address distributed-systems challenges such as eventual consistency, reliable messaging, service-to-service authentication, and Kubernetes-based workload isolation.

## Microservices

| Component | Responsibilities |
|---|---|
| **API Gateway** | Acts as the single entry point for client requests. Handles request routing, JWT validation at the gateway level, and forwarding requests to the appropriate downstream services. |
| **Config Service** | Provides centralized externalized configuration management, allowing configuration properties to be maintained independently of individual service deployments. |
| **Account Service** | Manages user authentication, billing, and subscription lifecycles. Integrates with Stripe webhooks to maintain subscription state based on verified payment events rather than client-provided information. |
| **Intelligence Service** | Integrates with Large Language Models (LLMs) to process user requests, generate code, and stream AI-generated responses to the client. |
| **Workspace Service** | Owns project and project-member management, object storage integration through MinIO, and the end-to-end lifecycle of live-preview deployments. |
| **Discovery Service** | Provides service registration and discovery through Netflix Eureka in local development environments. Eureka is excluded from production deployments, where Kubernetes DNS provides native service discovery. |
| **common-lib** | Shared internal library providing reusable security and exception-handling components to maintain consistency across microservices. |

The following diagram illustrates the overall architecture of the AI Website Building Platform, including microservices communication, AI orchestration, event-driven messaging, storage infrastructure, and Kubernetes-based preview environments.

<p align="center">
  <img src="doc/system-architecture.webp"
       alt="AI Website Building Platform Architecture"
       width="100%" />
</p>


## How It Works

### 1. AI-Powered Code Generation

One of the most important parts of the platform is the custom AI response protocol.

Instead of treating LLM output as plain text, the Intelligence Service enforces a structured response format using three tags:

| Tag | Purpose |
|---|---|
| `<tool>` | Request existing project file contents |
| `<message>` | Communicate with the user |
| `<file path="...">` | Generate or modify a complete file |

The model follows a strict four-stage workflow:

**1. Analyze**

The model examines the injected project file tree and requests only the files it needs through a custom `read_files` tool.

**2. Plan**

Before modifying anything, the model sends one planning message describing exactly which files it intends to create or modify.

**3. Execute**

The model emits complete file contents using one `<file>` tag per file path.

A file path can only appear once in a response, preventing duplicate file emissions and conflicting versions of the same file.

**4. Stop**

The model produces a short final message and terminates the generation workflow.

#### Context-Aware File Reading

To avoid sending the entire project source code with every request, the platform implements a custom Spring AI tool using:

- `@Tool`
- `@ToolParam`
- `WorkspaceClient` (Feign client)

The model requests specific project files, and the Intelligence Service retrieves their contents from Workspace Service.

### 2. Distributed File Storage Using Kafka Saga

Intelligence Service and Workspace Service are separate microservices with independently managed databases.

Since both services cannot participate in a single local database transaction, the platform uses a **choreography-based Saga pattern with Apache Kafka**.

#### Idempotent Event Processing

Kafka provides at-least-once delivery semantics in this workflow. Therefore, duplicate event delivery must be handled safely.

To achieve this, every file storage request carries a unique saga identifier.

Workspace Service maintains a `ProcessedEvent` table to track completed operations.

Before processing an incoming event, the consumer checks whether its saga ID has already been processed.

- If the event was already processed, the consumer avoids repeating the storage operation and returns the previous acknowledgment.
- If it is new, the service saves the file to MinIO, records the processed event, and publishes a result event.

This makes repeated event delivery safe and prevents duplicate processing.

#### Event-Driven Status Updates

Intelligence Service does not assume that a file has been saved simply because a Kafka message was published.

Instead, it waits for the actual result event from Workspace Service.

The corresponding `ChatEvent` is then updated with the real storage status.

This ensures that the UI reflects the actual persistence result rather than an optimistic assumption.

### 3. Independent Preview Proxy

Preview traffic is handled by a separate lightweight Node.js proxy service.

When a browser opens a preview URL:

1. The request reaches the Node.js proxy directly.
2. The proxy extracts the hostname.
3. It looks up the corresponding route in Redis.
4. If the route exists, it forwards the HTTP request or WebSocket connection to the associated pod.
5. If the route is missing or expired, it returns a clean not-found or expired response.

This separation keeps preview traffic independent from the Workspace Service deployment workflow.

### 4. Preview Environment Isolation

AI-generated applications execute arbitrary code, so preview environments must be isolated from platform infrastructure.

The preview pods run inside a dedicated Kubernetes namespace with NetworkPolicies restricting ingress and egress.

The isolation is designed to prevent generated applications from accessing:

- Platform databases
- Kafka infrastructure
- Internal microservices
- Other users' preview environments

## Security and Access Control

The platform implements project-level authorization using Spring Security.

Instead of relying on a single ownership flag, every project maintains user membership and role information.

### Project-Level Permissions

A custom `SecurityExpressions` bean integrates with Spring Security's `@PreAuthorize` annotation.

The security layer checks the caller's actual project membership and validates permissions against the `ProjectPermission` enum.

Supported permissions:

- `VIEW`
- `EDIT`
- `DELETE`
- `MANAGE_MEMBERS`

This ensures that each sensitive operation has its own authorization check.

For example:

```java
@PreAuthorize("@security.canEditProject(#id)")
```

This checks whether the authenticated user has permission to edit the specified project.

### JWT Authentication

JWT-based authentication is implemented through shared security components in `common-lib`.

These include:

- `JwtAuthFilter`
- `AuthUtil`
- `JwtUserPrincipal`

The API Gateway performs edge-level JWT validation, while backend services enforce their own authorization rules.

## Subscription and Usage Management

The Account Service handles subscription management and payment integration through Stripe.

### Stripe Webhook Verification

The platform does not trust frontend payment-success responses.

Subscription state changes are driven by verified Stripe webhook events.

The Account Service uses Stripe's `Webhook.constructEvent` method to validate incoming webhook signatures before processing events.

This prevents clients from directly manipulating subscription status through frontend requests.

### AI Usage Metering

AI usage is tracked per user and per day.

The `UsageService` records token consumption and checks the user's subscription plan before allowing new generation requests.

Each plan defines a daily token limit through:

- `maxTokensPerDay`
- `unlimitedAi()`

When a user exceeds their allowed daily usage, the service rejects further generation requests with `429 Too Many Requests`.

This ensures that AI consumption is enforced at the backend rather than relying on frontend restrictions.

## Project Structure

```text
distributed-lovable/
│
├── frontend/                         # React + TypeScript SPA
│   └── src/
│       ├── components/               # UI components
│       ├── hooks/                    # Custom React hooks
│       ├── lib/                      # API clients and utilities
│       └── pages/                    # Dashboard, editor, and chat
│
├── common-lib/                       # Shared backend components
│   └── src/main/java/.../common_lib/
│       ├── security/                 # JWT and authentication utilities
│       ├── error/                    # Exception handling
│       ├── event/                    # Kafka event contracts
│       ├── dto/                      # Shared DTOs
│       └── enums/                    # Shared enums
│
├── api-gateway/                      # Spring Cloud Gateway
├── config-service/                   # Centralized configuration
├── discovery-service/                # Eureka (local development)
│
├── account-service/                  # Authentication and billing
│   └── src/main/java/.../account_service/
│       ├── controller/
│       ├── service/
│       ├── entity/
│       ├── repository/
│       ├── mapper/
│       ├── security/
│       └── config/
│
├── workspace-service/                # Projects and file management
│   └── src/main/java/.../workspace_service/
│       ├── controller/
│       ├── consumer/                 # Kafka event consumers
│       ├── service/impl/             # Business logic and deployment
│       ├── client/                   # Feign clients
│       ├── security/
│       ├── entity/
│       ├── repository/
│       ├── mapper/
│       ├── dto/
│       └── config/
│
├── intelligence-service/             # LLM orchestration
│   └── src/main/java/.../intelligence_service/
│       ├── controller/               # SSE streaming endpoints
│       ├── llm/                      # AI tools and response parsing
│       ├── consumer/                 # Saga response handling
│       ├── client/                   # Feign clients
│       ├── service/impl/
│       ├── entity/
│       ├── repository/
│       └── mapper/
│
└── k8s/
    ├── infra/                        # Namespaces and NetworkPolicies
    ├── stateful/                     # Kafka, PostgreSQL, Redis, MinIO
    ├── services/                     # Microservice deployments
    └── proxy/                        # Node.js preview proxy
```

### Running the Project

## Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

Make sure the following tools and services are installed or available:

| Tool / Service | Purpose |
|---|---|
| Java | Backend application development |
| Maven | Backend dependency management and builds |
| Node.js and npm | Frontend and preview application runtime |
| Docker | Containerization |
| Kubernetes | Preview environment orchestration |
| kubectl | Kubernetes cluster management |
| PostgreSQL | Relational database |
| Apache Kafka | Asynchronous event-driven communication |
| Redis | Caching and preview route management |
| MinIO | Object storage for generated project files |
| Stripe Account | Subscription and payment integration |
| LLM Provider API Key | AI-powered code generation |

### Configuration

Configure the required environment variables for the backend services before starting the application.

The configuration includes:

- Database connection details
- Kafka bootstrap server
- Redis connection details
- MinIO endpoint and access credentials
- JWT secret
- Stripe API secret and webhook signing secret
- LLM provider API key
- Git credentials for Spring Cloud Config Server, if required

Use environment variables or local environment configuration files to provide these values.

**Important:** Never commit `.env` files, API keys, passwords, JWT secrets, or other sensitive credentials to GitHub.

## Future Improvements

The platform can be further enhanced in the following areas:

- **Automated Testing:** Implement automated testing and validation of AI-generated applications before deployment.

- **AI Generation Reliability:** Introduce improved retry mechanisms, error recovery, and handling of interrupted AI generation workflows.

- **Preview Lifecycle Management:** Improve preview lifecycle management with automatic idle-pod replenishment and resource allocation.

- **CI/CD Automation:** Implement CI/CD pipelines to automate testing, building, and deployment of microservices.

## 👨‍💻 Developed By

**Prathamesh Patil**
