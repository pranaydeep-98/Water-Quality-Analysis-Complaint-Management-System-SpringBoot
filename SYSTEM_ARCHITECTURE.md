# AquaWatch System Architecture

This document provides the technical architecture for the **AquaWatch (IOMP)** platform using Mermaid.js syntax.

## 1. High-Level Architecture Overview

This diagram shows the end-to-end flow from the user roles (Citizen and Admin) through the presentation, application, and data layers.

```mermaid
graph TD
    subgraph "Presentation Layer (React)"
        U1[Citizen Client]
        A1[Admin/Official Client]
    end

    subgraph "Application Layer (Spring Boot)"
        API[RESTful API Controllers]
        SEC[Spring Security / JWT]
        SERVICES[Business Logic Services]
        
        subgraph "Core Services"
            CMS[Complaint Management]
            NOTIF[Notification Engine]
            RISK[Risk Analytics Service]
            SLA[SLA & Escalation Service]
        end
    end

    subgraph "Data Layer (RDBMS)"
        DB[(Database: PostgreSQL/MySQL)]
    end

    U1 <--> API
    A1 <--> API
    API <--> SEC
    SEC <--> SERVICES
    SERVICES <--> CMS & NOTIF & RISK & SLA
    CMS & NOTIF & RISK & SLA <--> DB
```

## 2. Component Interaction Diagram

Detailed mapping of the frontend components to their corresponding backend services and database entities.

```mermaid
graph LR
    subgraph "React Frontend"
        UD[User Dashboard]
        AD[Admin Dashboard]
        CL[Complaint List]
        NP[Notification Panel]
        AUTH[Auth Context]
    end

    subgraph "Spring Boot Backend"
        CC[Complaint Controller]
        NC[Notification Controller]
        UC[User Controller]
        
        CS[Complaint Service]
        NS[Notification Service]
        RS[Risk Service]
        SS[SLA Service]
    end

    subgraph "Persistence"
        CR[Complaint Repository]
        NR[Notification Repository]
        UR[User Repository]
    end

    UD & CL --> CC
    NP --> NC
    AUTH --> UC
    
    CC --> CS
    CS --> RS
    CS --> SS
    NC --> NS
    
    CS --> CR
    NS --> NR
    UC --> UR
```

## 3. Data Flow: New Complaint Submission

This sequence diagram illustrates the flow of a new complaint being submitted and the automatic triggers for risk scoring and SLA tracking.

```mermaid
sequenceDiagram
    participant Citizen
    participant ComplaintController
    participant ComplaintService
    participant RiskService
    participant NotificationService
    participant Database

    Citizen->>ComplaintController: POST /api/complaints
    ComplaintController->>ComplaintService: createComplaint(dto)
    ComplaintService->>Database: Save initial complaint
    ComplaintService->>RiskService: Calculate Risk Score
    RiskService-->>ComplaintService: Return Score
    ComplaintService->>Database: Update complaint with Score
    
    rect rgb(240, 240, 240)
    Note over ComplaintService, NotificationService: Automatic Triggers
    ComplaintService->>NotificationService: createNewComplaintNotification()
    NotificationService->>Database: Save Notification
    end

    ComplaintService-->>ComplaintController: Complete
    ComplaintController-->>Citizen: 201 Created (Success)
```

## 4. Technology Stack Summary

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React (Hooks, Context API, Tailwind/CSS) |
| **Backend** | Java 17+, Spring Boot 3.x, Spring Data JPA |
| **Security** | Spring Security, JWT (JSON Web Tokens) |
| **Database** | PostgreSQL or MySQL |
| **Tools** | Maven, Lombok |
