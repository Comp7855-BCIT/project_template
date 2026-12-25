# Architecture Package (Sprint 1 / Lab 4)

_Complete this document for the Sprint 1 Plan + Phase 1 Report due end of
Week 4._

## 1. System Overview

- **Problem / domain:**
- **Solution in one sentence:**
- **Distributed aspect (what runs where / how it communicates):**

## 2. Context Diagram

Show the system boundary, external actors/systems, and labeled data flows.

```mermaid
flowchart LR
    Meter[Meter Simulator] -->|readings| System[Power Monitoring System]
    User[Operator] -->|HTTPS| System
    System -->|alerts / telemetry| User
```

> Replace with your own diagram (Mermaid, image, or linked whiteboard export).

## 3. Component Diagram

List major components, responsibilities, dependencies, and data stores.

```mermaid
flowchart LR
    Sensor[Sensor / Simulator] --> API[Flask REST API]
    API --> DB[(Firestore)]
    UI[Dashboard] --> API
    Auth[Firebase Auth] --> API
```

## 4. Sequence Diagram / End-to-End Flow

Describe one major action step by step (client → server → database → response).

1. ...
2. ...
3. ...

## 5. State Diagram

Show the important lifecycle/state transitions (e.g., device online/offline,
reading status, alert state).

## 6. Pattern Choice and Trade-offs

**Chosen pattern:** (e.g., Client-Server / Layered / Microservices)

- **Why it fits our project (200–300 words):**
- **Alternatives considered:**

| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|
| | | | |

## 7. Sprint 1 Plan Summary

- **Sprint goal:**
- **5–7 SMART tasks:**

| ID | Task | Estimate (h) | Owner |
|---|---|---|---:|
| T1 | | | |
