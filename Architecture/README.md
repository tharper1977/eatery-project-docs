# EateryBook Platform - Architecture Documentation
## Technical Architecture & Design Documentation Index

**Last Updated:** February 8, 2026  
**Project:** EateryBook - Restaurant Reservation Platform  
**Status:** Phase 1 MVP Development

---

## ?? Documentation Overview

This directory contains comprehensive technical architecture documentation for the EateryBook platform. All documents follow industry-standard practices and include detailed Mermaid diagrams for visual understanding.

---

## ?? Core Architecture Documents

### 0. Architecture Summary (? EXECUTIVE OVERVIEW)

**File:** `Architecture-Summary.md`  
**Status:** ? Complete  
**Last Updated:** February 8, 2026

**Contents:**
- Executive summary of the entire platform
- High-level system architecture
- Technology stack overview
- Microservices design (3 domains)
- Database architecture (database per service)
- Communication patterns (sync + async)
- Security architecture (Zero Trust)
- Performance & scalability targets
- Deployment architecture
- Monitoring & observability
- Disaster recovery strategy
- Repository structure & management
- Documentation index

**Target Audience:**
- Executives (CTO, VP Engineering)
- Product Managers
- New team members (onboarding)
- External stakeholders

**Key Takeaways:**
- 5-minute read for complete system understanding
- Links to detailed documentation
- Visual architecture diagrams
- Clear technology decisions and rationale

---

### 1. Technical Architecture (? START HERE FOR ENGINEERS)

**File:** `Technical-Architecture.md`  
**Status:** ? Complete  
**Last Updated:** February 8, 2026

**Contents:**
- System architecture overview with Azure infrastructure
- Network architecture (VNets, subnets, NSGs, firewalls)
- Security architecture (Zero Trust model)
- Microservices architecture (Domain ? Application ? Services/Infrastructure)
- Data architecture (ER diagrams, data flow)
- Integration architecture (external services)
- Deployment architecture (CI/CD pipelines)
- Monitoring & observability stack
- Disaster recovery & business continuity
- Architecture Decision Records (ADRs)
- Capacity planning & cost projections

**Mermaid Diagrams:**
- Complete Azure environment (25+ components)
- Virtual network topology
- Security zones and firewalls
- Microservices communication patterns
- Data flow architecture
- CI/CD pipeline
- DR strategy

**Key Takeaways:**
- Adapter-based clean architecture per service
- Database per service pattern (SQL Server logical databases)
- Event-driven async communication (Azure Service Bus)
- 99.9% uptime SLA target
- $7,200/month Phase 1 infrastructure cost

---

### 2. Technical Process Flows

**File:** `Technical-Process-Flows.md`  
**Status:** ? Complete  
**Last Updated:** February 8, 2026

**Contents:**
- User management flows (registration, login, OAuth)
- Restaurant management flows (onboarding, geocoding)
- Reservation management flows (creation, double-booking prevention, modification)
- Search & discovery flows (Elasticsearch, caching)
- Notification flows (email/SMS, scheduling, retry logic)
- Background job flows (cache warming, database maintenance)
- Error handling & recovery flows (global exception handling, circuit breaker)
- Cache management flows (cache-aside pattern, invalidation strategies)

**Mermaid Diagrams (25+):**
- User registration sequence (28 steps)
- JWT login flow (detailed authentication)
- OAuth social login flow
- Restaurant onboarding state machine
- Address geocoding & validation
- Complete reservation creation (26-step sequence)
- Double-booking prevention (detailed locking mechanism)
- Reservation modification flowchart
- Restaurant search with filters
- Real-time Elasticsearch indexing
- Notification delivery with retry logic
- Scheduled reminder flow
- Cache warming sequence
- Database maintenance job
- Global exception handling
- Circuit breaker state machine
- Cache invalidation strategy

**Key Takeaways:**
- Detailed operational procedures for all major workflows
- Error handling at every step
- Retry logic with exponential backoff
- Row-level locking prevents double-bookings
- Comprehensive notification system with webhooks

---

### 3. Repository Management Guide

**File:** `Repository-Management-Guide.md`  
**Status:** ? Complete  
**Last Updated:** February 8, 2026

**Contents:**
- Current vs. target repository structure
- Multi-repository strategy (10+ repos)
- Repository naming conventions
- Branching strategy (main, develop, feature/*, bugfix/*, hotfix/*)
- CODEOWNERS configuration per service
- CI/CD workflows (PR validation, deployment)
- Cross-repository coordination
- Dependency management (NuGet packages, Dependabot)
- Documentation standards
- Migration plan (4-week phased approach)

**Repository Structure:**
```
Core Microservices:
??? eaterybook-user-service          - User domain
??? eaterybook-restaurant-service    - Restaurant domain
??? eaterybook-reservation-service   - Reservation domain
??? eaterybook-notification-worker   - Background notifications
??? eaterybook-search-indexer-worker - Elasticsearch sync

Frontend:
??? eaterybook-web                   - Next.js frontend
??? eaterybook-mobile                - React Native (future)

Data & Infrastructure:
??? eaterybook-database              - 3 SQL Server DACPAC projects
??? eaterybook-infrastructure        - Azure Bicep/Terraform

Shared Libraries:
??? eaterybook-shared-contracts      - DTOs, interfaces, events
??? eaterybook-common                - Utilities, adapters

DevOps:
??? eaterybook-github-actions        - Reusable workflows
??? eaterybook-docs                  - Architecture docs
```

**Key Takeaways:**
- Separate repository per microservice
- Clear team ownership via CODEOWNERS
- Automated CI/CD with GitHub Actions
- Branch protection rules enforced
- Cross-repo coordination via GitHub Projects

---

## ??? Architectural Patterns

### Clean Architecture (Adapter-Based)

**Dependency Flow:**
```
Domain (Innermost - No Dependencies)
  ?
Application (Orchestrator - Depends on Domain)
  ?
Services & Infrastructure (Parallel Adapters - Mutually Exclusive)
  ?
Startup (Outermost - Wires Everything)
```

**Key Principles:**
1. Domain layer has zero external dependencies
2. Application layer orchestrates and coordinates
3. Services and Infrastructure are parallel adapters (never depend on each other)
4. Each adapter owns its DTOs and IoC registration
5. Startup layer wires everything via DI

### Microservices Pattern

**Communication:**
- **Synchronous:** REST APIs via Azure APIM (cached aggressively)
- **Asynchronous:** Azure Service Bus (events, notifications)
- **Data Access:** Each service owns its database (no cross-database queries)

**Benefits:**
- Independent deployment and scaling
- Clear ownership and accountability
- Fault isolation (service failures don't cascade)
- Technology flexibility per service

---

## ?? Architecture Decision Records (ADRs)

### ADR-001: Microservices Architecture
**Status:** Accepted  
**Decision:** Adopt microservices with separate databases per service  
**Rationale:** Independent scaling, deployment, and team velocity

### ADR-002: Azure as Cloud Provider
**Status:** Accepted  
**Decision:** Use Microsoft Azure as primary platform  
**Rationale:** Enterprise-grade SLA, PaaS offerings, integrated monitoring

### ADR-003: SQL Server for Primary Storage
**Status:** Accepted  
**Decision:** Use Azure SQL Server with Always On availability  
**Rationale:** ACID compliance for reservations, row-level locking prevents double-bookings

### ADR-004: Redis for Caching
**Status:** Accepted  
**Decision:** Use Azure Cache for Redis (Premium tier)  
**Rationale:** Sub-millisecond response times, geo-replication support

### ADR-005: Elasticsearch for Search
**Status:** Accepted  
**Decision:** Use Elasticsearch for restaurant search  
**Rationale:** Sub-300ms search performance, full-text search with synonyms

---

## ?? Related Documentation

### Planning Documents
- **Project Overview:** `/Documents/Project-Overview.md`
- **Work Breakdown Structure:** `/Planning/Work-Breakdown-Structure.md`
- **Phase 1 Technical Work:** `/Planning/Phase-1-MVP-Development/Phase-1-Technical-Work.md`

### Domain Documents
- **User Management:** `/Planning/Domain-User-Management.md`
- **Restaurant Management:** `/Planning/Domain-Restaurant-Management.md`
- **Reservation Management:** `/Planning/Domain-Reservation-Management.md`
- **Search & Discovery:** `/Planning/Domain-Search-Discovery.md`
- **Notifications:** `/Planning/Domain-Notifications.md`
- **Admin Portal:** `/Planning/Domain-Admin-Portal.md`

### Business Rules
- **13 Core Business Rules** documented across domain documents
- User Rules: UR-001 to UR-003
- Restaurant Rules: RR-001 to RR-003
- Reservation Rules: RS-001 to RS-005
- Notification Rules: NR-001 to NR-002

---

## ?? Key Metrics & Targets

### Performance Targets
- API Response Time: < 500ms (p95)
- Database Query Time: < 100ms (p95)
- Search Performance: < 300ms
- Page Load Time: < 2 seconds

### Reliability Targets
- Service Availability: 99.9% uptime
- Error Rate: < 0.1%
- Cache Hit Rate: > 80%
- Booking Success Rate: > 95%

### Scalability Targets
- Concurrent Users: 10,000+
- Requests per Minute: 10,000
- Peak Capacity: 50,000 req/min
- Database Connections: 1,000 per service

---

## ?? Getting Started

### Quick Navigation by Role

**?? For Executives & Product Managers:**
1. Start with `Architecture-Summary.md` (5-minute overview)
2. Review key metrics and targets
3. Check cost projections and scalability plans

**????? For Software Engineers:**
1. Read `Architecture-Summary.md` for context
2. Deep dive into `Technical-Architecture.md` for system design
3. Study `Technical-Process-Flows.md` for operational workflows
4. Check `Repository-Management-Guide.md` for repository setup

**?? For DevOps Engineers:**
1. Review `Architecture-Summary.md` for infrastructure overview
2. Study deployment architecture in `Technical-Architecture.md`
3. Check CI/CD workflows in `Repository-Management-Guide.md`
4. Review disaster recovery procedures in `Technical-Architecture.md`

**?? For QA Engineers:**
1. Read `Architecture-Summary.md` for system understanding
2. Study `Technical-Process-Flows.md` for testing workflows
3. Review performance targets in `Technical-Architecture.md`
4. Check cross-repository coordination in `Repository-Management-Guide.md`

**??? For Architects:**
1. Read all documents in order
2. Review ADRs in `Technical-Architecture.md`
3. Validate against industry best practices
4. Update documentation as architecture evolves

---

## ?? Reading Order Recommendation

### Path 1: Executive Track (30 minutes)
1. `Architecture-Summary.md` ? Complete overview
2. Key sections from `Technical-Architecture.md` ? Azure infrastructure, security, DR
3. Repository structure from `Repository-Management-Guide.md` ? Team organization

### Path 2: Engineering Track (2-3 hours)
1. `Architecture-Summary.md` ? Context
2. `Technical-Architecture.md` ? Complete system design
3. `Technical-Process-Flows.md` ? Operational workflows
4. `Repository-Management-Guide.md` ? Development practices
5. Domain documents in `/Planning/` ? Business requirements

### Path 3: Quick Reference (5 minutes)
1. `Architecture-Summary.md` ? Skim diagrams and key sections
2. Bookmark specific sections for later reference
3. Use as navigation index to detailed documents

---

## ?? Document Conventions

### Mermaid Diagrams
All documents use Mermaid for diagrams:
- Sequence diagrams for workflows
- Flowcharts for decision logic
- State diagrams for status transitions
- Architecture diagrams for system design
- ER diagrams for data models

### Color Coding (Mermaid)
- ?? Blue (#e3f2fd): User/Client interactions
- ?? Yellow (#fff3e0): Processing/Gateway layers
- ?? Green (#e8f5e9): Success states
- ?? Red (#ffcdd2): Error states
- ?? Purple (#f3e5f5): Infrastructure layers

### Business Rule References
- Format: `UR-001`, `RR-002`, `RS-003`, `NR-001`
- Always link to source document
- Include rule description in comments

---

## ?? Update Schedule

| Document | Update Frequency | Last Updated | Next Review |
|----------|------------------|--------------|-------------|
| Technical-Architecture.md | Monthly | 2026-02-08 | 2026-03-08 |
| Technical-Process-Flows.md | Quarterly | 2026-02-08 | 2026-05-08 |
| Repository-Management-Guide.md | As needed | 2026-02-08 | 2026-03-08 |

---

## ?? Document Ownership

| Document | Owner | Approvers |
|----------|-------|-----------|
| Technical-Architecture.md | CTO + Lead Architect | CTO, VP Engineering |
| Technical-Process-Flows.md | CTO + Engineering Leads | CTO, Lead Architect |
| Repository-Management-Guide.md | CTO + DevOps Lead | CTO, Engineering Leads |

---

## ?? Contact & Questions

- **Slack:** `#engineering` or `#architecture`
- **GitHub:** Create issue in `eaterybook-docs` repository
- **Email:** engineering@eaterybook.com

---

**End of Architecture Documentation Index**
