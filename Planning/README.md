# EateryBook Project - Planning Documentation Index
## Complete Planning Repository Navigation

**Last Updated:** February 8, 2026  
**Project:** EateryBook - Restaurant Reservation Platform  
**Status:** Phase 0 Complete, Phase 1 In Progress

---

## ?? Quick Navigation

- [Project Overview](#project-overview)
- [Phase Documentation](#phase-documentation)
- [Domain Documentation](#domain-documentation)
- [Reference Documents](#reference-documents)
- [How to Use This Documentation](#how-to-use-this-documentation)

---

## Project Overview

### Core Documents

| Document | Description | Status | Location |
|----------|-------------|--------|----------|
| **Project-Overview.md** | High-level project description, vision, and goals | ? Complete | `/Documents/` |
| **Work-Breakdown-Structure.md** | Complete WBS with all epics and features | ? Complete | `/Planning/` |
| **Epics-Overview.md** | Summary of all 41 epics across 4 phases | ? Complete | `/Planning/` |
| **Mermaid-Diagram-Index.md** | Visual documentation reference | ? Complete | `/Planning/` |

---

## Phase Documentation

### Phase 0: Foundation & Setup (Months 1-3)

**Timeline:** 3 months  
**Story Points:** 102  
**Status:** ? Complete

| Document | Description | Story Points |
|----------|-------------|--------------|
| **Phase-0-Summary.md** | Epic/Feature/Story hierarchy | 102 |
| **Phase-0-Business-Work.md** | Business breakdown (legal, fundraising, hiring) | 102 |
| **Phase-0-Technical-Work.md** | Infrastructure and DevOps setup | 102 |

**Location:** `/Planning/Phase-0-Foundation/`

**Key Deliverables:**
- Delaware C-Corp incorporated
- $3M seed round closed
- 4 core team members hired
- Azure infrastructure operational
- Development standards established

---

### Phase 1: MVP Development (Months 4-12)

**Timeline:** 9 months  
**Story Points:** 1,186  
**Status:** ?? In Progress

| Document | Description | Story Points |
|----------|-------------|--------------|
| **Phase-1-Summary.md** | Complete breakdown with sprint planning | 1,186 |
| **Phase-1-Business-Work.md** | Business requirements and rules | 1,186 |
| **Phase-1-Technical-Work.md** | Technical implementation details (with 12 Mermaid diagrams) | 1,186 |

**Location:** `/Planning/Phase-1-MVP-Development/`

**Key Deliverables:**
- User authentication and profiles
- Restaurant onboarding and management
- Core reservation engine (0% double-bookings)
- Search and discovery with Elasticsearch
- Email and SMS notifications
- Admin analytics dashboard

---

### Phase 2: Beta Testing (Months 13-15)

**Timeline:** 3 months  
**Story Points:** 178  
**Status:** ? Planned

**Location:** `/Planning/Phase-2-Beta-Testing/`  
**Documents:** To be created

**Key Activities:**
- Beta restaurant recruitment (10 restaurants)
- Beta user recruitment (500 users)
- Bug fixes and performance optimization
- User feedback collection
- Platform refinement

---

### Phase 3: Public Launch (Months 16-18)

**Timeline:** 3 months  
**Story Points:** 245  
**Status:** ? Planned

**Location:** `/Planning/Phase-3-Public-Launch/`  
**Documents:** To be created

**Key Activities:**
- Marketing campaign launch
- Public availability
- Customer support scaling
- Performance monitoring
- Restaurant acquisition at scale

---

## Domain Documentation

### Domain Structure

All domains include:
1. **Domain Overview** - Purpose, stakeholders, business value
2. **Epics** - Major initiatives with business goals
3. **Features** - Grouped functionality
4. **User Stories** - Detailed requirements with acceptance criteria
5. **Phase Summary** - Story points and priority breakdown
6. **Testing Requirements** - Unit, integration, E2E, performance

---

### Domain: User Management (110 points)

**Epic Prefix:** USER  
**Document:** `Domain-User-Management.md`  
**Mermaid Diagrams:** 4 ?

#### Epics
| Epic | Description | Points | Priority |
|------|-------------|--------|----------|
| USER-001 | Authentication & Authorization | 55 | P0 |
| USER-002 | User Profile Management | 34 | P0 |
| USER-003 | User Preferences | 21 | P1 |

**Visual Documentation:**
- Authentication architecture
- Registration flow sequence
- JWT login flow
- OAuth social login flow

---

### Domain: Restaurant Management (212 points)

**Epic Prefix:** REST  
**Document:** `Domain-Restaurant-Management.md`  
**Mermaid Diagrams:** 6 ?

#### Epics
| Epic | Description | Points | Priority |
|------|-------------|--------|----------|
| REST-001 | Restaurant Onboarding & Profiles | 89 | P0 |
| REST-002 | Operating Hours Management | 34 | P0 |
| REST-003 | Table & Capacity Management | 55 | P0 |
| REST-004 | Restaurant Media & Image Management | 34 | P1 |

**Visual Documentation:**
- Onboarding wizard flow
- Geocoding integration
- Operating hours architecture
- Split shift visualization

---

### Domain: Reservation Management (343 points)

**Epic Prefix:** RES  
**Document:** `Domain-Reservation-Management.md`  
**Mermaid Diagrams:** Included in Phase-1-Technical ?

#### Epics
| Epic | Description | Points | Priority |
|------|-------------|--------|----------|
| RES-001 | Core Reservation Engine | 144 | P0 |
| RES-002 | Availability Calculation System | 55 | P0 |
| RES-003 | Modification & Cancellation | 34 | P0 |
| RES-004 | Status Management | 21 | P0 |
| RES-005 | Diner Reservation Interface | 55 | P0 |
| RES-006 | Admin Reservation Management | 34 | P1 |

**Business Rules Implemented:**
- RS-001: Time window validation (1 hour - 90 days)
- RS-002: Modification window (2 hours before)
- RS-003: Cancellation policy (1 hour before, late cancellation tracking)
- RS-004: Double-booking prevention (row-level locking)
- RS-005: Status lifecycle (Pending ? Confirmed ? Seated ? Completed)

---

### Domain: Search & Discovery (233 points)

**Epic Prefix:** SEARCH  
**Document:** `Domain-Search-Discovery.md`  
**Mermaid Diagrams:** Included in Phase-1-Technical ?

#### Epics
| Epic | Description | Points | Priority |
|------|-------------|--------|----------|
| SEARCH-001 | Restaurant Search Engine | 89 | P0 |
| SEARCH-002 | Geolocation & Map Integration | 55 | P0 |
| SEARCH-003 | Advanced Filtering System | 34 | P0 |
| SEARCH-004 | Basic Recommendation Engine | 55 | P1 |

**Technical Highlights:**
- Elasticsearch with custom analyzers
- Sub-300ms search performance
- Geolocation with Haversine distance
- Redis caching (5-min TTL, 80%+ hit rate)

---

### Domain: Notifications (89 points)

**Epic Prefix:** NOTIF  
**Document:** `Domain-Notifications.md`  
**Mermaid Diagrams:** 3 in Phase-1-Technical ?

#### Epics
| Epic | Description | Points | Priority |
|------|-------------|--------|----------|
| NOTIF-001 | Email Notification System | 34 | P0 |
| NOTIF-002 | SMS Notification System | 21 | P0 |
| NOTIF-003 | Notification Scheduling & Queue | 21 | P0 |
| NOTIF-004 | Notification Preferences Management | 13 | P1 |

**Business Rules:**
- NR-001: Confirmation sent < 30 seconds
- NR-001: 24-hour reminder (reduce no-shows 20%)
- NR-001: 2-hour reminder (reduce no-shows additional 10%)
- NR-002: Cancellation confirmation immediate

**Visual Documentation:**
- Notification system architecture (Azure Service Bus)
- Lifecycle state diagram with retry logic
- Reminder scheduling timeline

---

### Domain: Admin Portal (199 points)

**Epic Prefix:** ADMIN  
**Document:** `Domain-Admin-Portal.md`  
**Mermaid Diagrams:** ? To be added

#### Epics
| Epic | Description | Points | Priority |
|------|-------------|--------|----------|
| ADMIN-001 | Analytics Dashboard | 89 | P0 |
| ADMIN-002 | Restaurant Management Portal | 55 | P0 |
| ADMIN-003 | User Management Interface | 34 | P1 |
| ADMIN-004 | Reporting & Data Export | 21 | P1 |

---

## Reference Documents

### Business Rules

**13 Core Business Rules Across 3 Domains:**

#### User Management (3 rules)
- UR-001: Email uniqueness, password complexity, age 18+
- UR-002: Profile requirements (name mandatory)
- UR-003: Dietary preference management

#### Restaurant Management (3 rules)
- RR-001: Valid address with geocoding, capacity validation
- RR-002: Operating hours without overlap
- RR-003: Table capacity consistency

#### Reservation Rules (5 rules)
- RS-001: 1 hour advance minimum, 90 days maximum
- RS-002: Modification up to 2 hours before
- RS-003: Cancellation up to 1 hour before (late cancellation tracking)
- RS-004: No double-booking, 30-min buffer between reservations
- RS-005: Status transitions enforced

#### Notification Rules (2 rules)
- NR-001: Confirmation and reminder notifications
- NR-002: Cancellation notifications

---

### Technology Stack

#### Backend
- .NET 10 (C#)
- ASP.NET Core (Web API)
- Entity Framework Core 10 (ORM)
- MediatR (CQRS pattern)
- FluentValidation
- AutoMapper

#### Microservices Architecture
- **User Service:** Authentication, user profiles, preferences
- **Restaurant Service:** Restaurant profiles, tables, operating hours
- **Reservation Service:** Bookings, availability, business rules
- **Notification Worker:** Email/SMS delivery (background service)
- **Search Indexer Worker:** Elasticsearch synchronization

#### Frontend
- React 18 + TypeScript
- Next.js (SSR/SSG)
- Redux Toolkit + React Query
- Material-UI Components
- React Hook Form + Yup

#### Infrastructure
- **Cloud:** Microsoft Azure
  - Azure Container Apps (microservices hosting)
  - Azure SQL Database (3 separate databases per domain)
  - Azure Cache for Redis (shared caching)
  - Azure Service Bus (async messaging)
  - Azure Blob Storage + CDN (images)
  - Azure Application Insights (monitoring)
- **Search:** Elasticsearch (Azure OpenSearch)
- **CI/CD:** GitHub Actions
- **Secrets:** Azure Key Vault

#### Repository Structure
```
GitHub Organization: tharper1977-poc-er

Core Microservices:
??? eaterybook-user-service          - User domain (rename from eatery-reservations-user-api)
??? eaterybook-restaurant-service    - Restaurant domain (split from eatery-reservations-api)
??? eaterybook-reservation-service   - Reservation domain (split from eatery-reservations-api)
??? eaterybook-notification-worker   - Background notifications (new)
??? eaterybook-search-indexer-worker - Elasticsearch sync (new)

Frontend:
??? eaterybook-web                   - Next.js frontend (rename from eatery-reservations-web)

Data & Infrastructure:
??? eaterybook-database              - 3 SQL Server DACPAC projects (split from eatery-reservations-db)
??? eaterybook-infrastructure        - Azure Bicep/Terraform IaC (new)

Shared Libraries:
??? eaterybook-shared-contracts      - DTOs, interfaces, events (new)
??? eaterybook-common                - Utilities, adapters (new)
```

**Current Status:** Repository restructuring in progress (4-week migration plan)

See: `/Architecture/Repository-Management-Guide.md` for complete details.

---

## ?? Architecture Documentation

### Core Architecture Documents

All architecture documentation is located in: `/Architecture/`

| Document | Description | Diagrams | Status |
|----------|-------------|----------|--------|
| **Technical-Architecture.md** | System architecture, Azure infrastructure, security, data architecture, DR | 15+ | ? Complete |
| **Technical-Process-Flows.md** | Detailed operational workflows for all major processes | 25+ | ? Complete |
| **Repository-Management-Guide.md** | Multi-repo strategy, branching, CI/CD, CODEOWNERS | - | ? Complete |
| **README.md** | Architecture documentation index and navigation | - | ? Complete |

**Quick Links:**
- [Architecture Overview](/Architecture/README.md)
- [System Architecture Diagrams](/Architecture/Technical-Architecture.md)
- [Process Flow Diagrams](/Architecture/Technical-Process-Flows.md)
- [Repository Management](/Architecture/Repository-Management-Guide.md)

---

## ??? Architectural Patterns

### Clean Architecture (Adapter-Based)

Each microservice follows this pattern:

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
- Domain layer: Pure business logic (zero dependencies)
- Application layer: Orchestration and coordination
- Service adapters: Business logic implementations
- Infrastructure adapters: External system integrations (DB, cache, queue)
- Services and Infrastructure never depend on each other
- Startup layer: Dependency injection configuration

**Example Structure:**
```
EateryBook.ReservationService/
??? Domain/              # Pure business logic
??? Application/         # Orchestrator layer
??? Services/            # Service adapter (business logic)
??? Infrastructure/      # Infrastructure adapter (DB, cache, etc.)
??? Api/                 # Startup + controllers
```

See: `/Architecture/Technical-Architecture.md` for complete details.

---

## How to Use This Documentation

### For Product Managers
1. Start with **Epics-Overview.md** for high-level view
2. Review **Phase-X-Business-Work.md** for business requirements
3. Use domain documents for detailed user stories
4. Reference **Mermaid-Diagram-Index.md** for visual flows

### For Engineers
1. Review **Phase-X-Technical-Work.md** for architecture
2. Use domain documents for implementation details
3. Check **Mermaid diagrams** for system flows
4. Reference **Work-Breakdown-Structure.md** for task breakdown

### For Stakeholders
1. Read **Project-Overview.md** for context
2. Review **Phase-X-Summary.md** for progress tracking
3. Check **Epics-Overview.md** for feature status
4. Use **Phase-X-Business-Work.md** for ROI and metrics

### For QA Engineers
1. Review domain documents for acceptance criteria
2. Check **Testing Requirements** section in each domain
3. Use **Mermaid diagrams** to understand flows
4. Reference **Phase-X-Technical-Work.md** for integration points

---

## Documentation Statistics

### Overall Project
- **Total Phases:** 4
- **Total Epics:** 41
- **Total Features:** 244
- **Total Story Points:** 1,809
- **Total Duration:** 18 months

### Phase 1 MVP (Current Focus)
- **Story Points:** 1,186
- **Features:** 150
- **User Stories:** 250
- **Sprints:** 17 (2-week sprints)
- **Team Size:** 4 ? 13 members
- **Mermaid Diagrams:** 25

### Documentation Coverage
- ? Phase 0: 100% complete
- ?? Phase 1: 100% complete
- ? Phase 2: 0% (planned)
- ? Phase 3: 0% (planned)

---

## Document Maintenance

### Update Schedule
- **Daily:** Sprint progress (during active sprints)
- **Weekly:** Story status updates
- **Monthly:** Architecture review and updates
- **Quarterly:** Major documentation review

### Version Control
- All documents tracked in Git
- Use markdown for version-friendly diffs
- Mermaid diagrams embedded in markdown
- Tag releases at each phase completion

### Review Process
1. **Technical Review:** Lead Engineer + CTO
2. **Business Review:** Product Owner + Stakeholders
3. **Approval:** Sign-off required for phase progression
4. **Updates:** Track in Document Control sections

---

## Contact & Support

### Documentation Team
- **Lead:** Product Manager
- **Technical Writer:** TBD (Phase 2)
- **Reviewers:** Engineering leads

### Questions?
- Open issue in project management system
- Tag with `documentation` label
- Reference specific document and section

---

## Quick Links

### Most Referenced Documents
1. [Phase-1-Technical-Work.md](./Phase-1-MVP-Development/Phase-1-Technical-Work.md) - Complete technical architecture
2. [Domain-Reservation-Management.md](./Domain-Reservation-Management.md) - Core business logic
3. [Phase-1-Business-Work.md](./Phase-1-MVP-Development/Phase-1-Business-Work.md) - Business requirements
4. [Epics-Overview.md](./Epics-Overview.md) - All epics summary

### Visual Documentation
- [Mermaid-Diagram-Index.md](./Mermaid-Diagram-Index.md) - All diagrams index
- See Phase-1-Technical-Work.md for 12 architecture diagrams
- See Domain-User-Management.md for 4 authentication flows
- See Domain-Restaurant-Management.md for 6 onboarding flows

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-08 | Documentation Team | Initial comprehensive index |

**Next Review:** March 1, 2026  
**Maintained By:** Product & Engineering Teams

---

**End of Planning Documentation Index**
