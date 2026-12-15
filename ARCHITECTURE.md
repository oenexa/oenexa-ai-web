# Architecture Specification: oenexa-ai-web

> **Domain:** AI/UI  
> **Status:** APPROVED & ACTIVE  
> **Classification:** Enterprise Architecture Baseline  

## 1. Domain Purpose & Responsibilities
Interactive AI portal and assistant user interface for OENEXA generative and analytics workflows

## 2. Architectural Boundaries & Invariants
- **Single Responsibility:** oenexa-ai-web manages exclusively its bounded context.
- **Data Sovereignty:** Exclusively owns its datastore (db_oenexa_ai_web). Zero cross-service database access.
- **Inter-service Communication:** Strictly via REST/gRPC synchronous APIs or CloudEvents asynchronous message bus.
- **Secret Management:** Dynamically fetched via Vault; zero static credentials.

## 3. Component Architecture & Data Flow
```mermaid
flowchart LR
    Client["Client / API Gateway"] -->|"REST / gRPC"| Service["oenexa-ai-web"]
    Service -->|"Read/Write"| DB[("Private Datastore")]
    Service -->|"CloudEvents"| Kafka["Kafka / NATS Event Bus"]
```
