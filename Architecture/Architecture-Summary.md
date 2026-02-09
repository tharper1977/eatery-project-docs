# EateryBook Platform - Architecture Summary
## Executive Overview of Technical Architecture & Microservices Design

**Version:** 1.0  
**Last Updated:** February 8, 2026  
**Status:** Phase 1 MVP Development  
**Owner:** CTO + Lead Architect

---

## ?? Executive Summary

EateryBook is built on a modern, cloud-native microservices architecture designed for **scalability, reliability, and maintainability**. The platform leverages Microsoft Azure, .NET 10, and SQL Server to deliver a high-performance restaurant reservation system.

### Key Architectural Decisions

1. **Microservices Architecture:** User, Restaurant, and Reservation are separate services
2. **Database per Service:** Each service owns its dedicated SQL Server database
3. **Event-Driven Communication:** Async messaging via Azure Service Bus
4. **Adapter-Based Clean Architecture:** Clear separation of concerns
5. **Cloud-Native Infrastructure:** Azure Container Apps with auto-scaling

---

## ??? System Architecture

### High-Level Overview

```mermaid
graph TB
    subgraph Users["Users"]
        Diner[Diners<br/>Web & Mobile]
        RestaurantAdmin[Restaurant Admins<br/>Management Portal]
    end
    
    subgraph AzureFrontDoor["Azure Front Door"]
        CDN[CDN + WAF<br/>Global Edge]
    end
    
    subgraph APIGateway["API Gateway"]
        APIM[Azure API Management<br/>Rate Limiting<br/>Authentication]
    end
    
    subgraph UserDomain["User Domain"]
        UserSvc[User Service<br/>.NET 10]
        UserDB[(User DB<br/>SQL Server<br/>Users, Profiles, Auth)]
    end
    
    subgraph RestaurantDomain["Restaurant Domain"]
        RestSvc[Restaurant Service<br/>.NET 10]
        RestDB[(Restaurant DB<br/>SQL Server<br/>Restaurants, Tables, Hours)]
    end
    
    subgraph ReservationDomain["Reservation Domain"]
        ResSvc[Reservation Service<br/>.NET 10]
        ResDB[(Reservation DB<br/>SQL Server<br/>Reservations, History)]
    end
    
    subgraph SharedInfra["Shared Infrastructure"]
        Redis[(Redis Cache<br/>Shared Across Services)]
        ServiceBus[Azure Service Bus<br/>Event-Driven Messaging]
        Elastic[(Elasticsearch<br/>Search Index)]
    end
    
    subgraph Workers["Background Workers"]
        NotifWorker[Notification Worker<br/>Email + SMS]
        IndexWorker[Search Indexer<br/>Elasticsearch Sync]
    end
    
    subgraph External["External Services"]
        Google[Google<br/>OAuth + Maps]
        SendGrid[SendGrid<br/>Email]
        Twilio[Twilio<br/>SMS]
    end
    
    Diner --> CDN
    RestaurantAdmin --> CDN
    CDN --> APIM
    
    APIM --> UserSvc
    APIM --> RestSvc
    APIM --> ResSvc
    
    UserSvc --> UserDB
    RestSvc --> RestDB
    ResSvc --> ResDB
    
    UserSvc --> Redis
    RestSvc --> Redis
    ResSvc --> Redis
    
    RestSvc --> Elastic
    
    ResSvc -.->|REST API: Get Restaurant Info| RestSvc
    ResSvc -.->|REST API: Get User Info| UserSvc
    
    ResSvc --> ServiceBus
    RestSvc --> ServiceBus
    
    ServiceBus --> NotifWorker
    ServiceBus --> IndexWorker
    
    NotifWorker --> SendGrid
    NotifWorker --> Twilio
    IndexWorker --> Elastic
    
    UserSvc --> Google
    RestSvc --> Google
    
    style Users fill:#e3f2fd
    style UserDomain fill:#e8f5e9
    style RestaurantDomain fill:#fff3e0
    style ReservationDomain fill:#f3e5f5
    style SharedInfra fill:#fff9c4
    style Workers fill:#fce4ec
    style External fill:#ffebee
```

**Key Architecture Principles:**

1. **Database per Service:** Each microservice owns its dedicated database
   - User Service ? User DB (users, profiles, authentication)
   - Restaurant Service ? Restaurant DB (restaurants, tables, operating hours)
   - Reservation Service ? Reservation DB (reservations, history, notifications)

2. **No Cross-Database Queries:** Services never directly access other services' databases
   - Reservation Service calls Restaurant Service API for restaurant details
   - Reservation Service calls User Service API for user information
   - All cross-service communication via REST APIs (cached aggressively)

3. **Shared Infrastructure:** Cache and messaging are shared resources
   - Redis: Shared cache layer for performance
   - Azure Service Bus: Event-driven communication
   - Elasticsearch: Centralized search index

4. **Event-Driven Communication:** Async operations use messaging
   - Reservations trigger notification events
   - Restaurant updates trigger search reindexing
   - Decoupled, resilient communication

---

## ?? Technology Stack

### Backend (.NET 10 Microservices)

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Language** | C# / .NET 10 | High-performance, type-safe backend |
| **Framework** | ASP.NET Core | RESTful APIs, middleware pipeline |
| **Architecture** | Adapter-Based Clean Architecture | Maintainability, testability |
| **ORM** | Entity Framework Core 10 | Type-safe database access |
| **Authentication** | ASP.NET Identity + JWT | Secure user authentication |
| **Validation** | FluentValidation | Business rule validation |

### Frontend

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Framework** | React 18 + TypeScript | Type-safe UI components |
| **SSR/SSG** | Next.js | Server-side rendering, SEO |
| **State Management** | Redux Toolkit + React Query | Global state + API caching |
| **UI Library** | Material-UI | Responsive components |
| **Forms** | React Hook Form + Yup | Form validation |

### Infrastructure (Azure)

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Hosting** | Azure Container Apps | Serverless container hosting |
| **Database** | Azure SQL Database | 3 separate databases (User, Restaurant, Reservation) |
| **Cache** | Azure Cache for Redis | Sub-millisecond response times |
| **Messaging** | Azure Service Bus | Event-driven communication |
| **Search** | Elasticsearch (Azure OpenSearch) | Fast restaurant search |
| **Storage** | Azure Blob Storage + CDN | Restaurant images, static assets |
| **API Gateway** | Azure API Management | Rate limiting, authentication |
| **Monitoring** | Azure Application Insights | Real-time telemetry, alerts |
| **Secrets** | Azure Key Vault | Secure configuration management |

---

## ??? Microservices Architecture

### Domain-Driven Design

Each microservice represents a distinct business domain:

#### 1. User Service

**Responsibility:** User identity, authentication, profiles

**Key Features:**
- Email/password + OAuth (Google, Facebook, Apple)
- JWT token generation and validation
- User profile management
- Dietary preferences and restrictions

**Database:** `EateryBook_Users` (SQL Server)

**External Dependencies:**
- Google OAuth API
- Azure AD B2C (consumer identities)

---

#### 2. Restaurant Service

**Responsibility:** Restaurant profiles, tables, operating hours

**Key Features:**
- Restaurant onboarding and management
- Address geocoding (Google Maps API)
- Table and capacity management
- Operating hours with split shifts
- Restaurant photo management (Azure Blob Storage)

**Database:** `EateryBook_Restaurants` (SQL Server)

**External Dependencies:**
- Google Maps Geocoding API
- Azure Blob Storage + CDN

---

#### 3. Reservation Service

**Responsibility:** Bookings, availability, business rules

**Key Features:**
- Real-time availability calculation
- Reservation creation with double-booking prevention
- Modification and cancellation (with policy enforcement)
- Status management (Pending ? Confirmed ? Seated ? Completed)
- Confirmation number generation

**Database:** `EateryBook_Reservations` (SQL Server)

**External Dependencies:**
- Restaurant Service (operating hours, table info)
- User Service (user validation)
- Notification Worker (async notifications)

**Critical Business Rules:**
- RS-001: 1 hour advance, 90 days maximum booking window
- RS-002: Modification up to 2 hours before
- RS-003: Cancellation up to 1 hour before
- RS-004: No double-bookings (SQL Server row-level locking)
- RS-005: Status lifecycle enforcement

---

### Background Workers

#### Notification Worker

**Purpose:** Send email and SMS notifications

**Features:**
- Confirmation notifications (< 30 seconds)
- 24-hour reminders (reduce no-shows by 20%)
- 2-hour reminders (additional 10% reduction)
- Cancellation/modification confirmations
- Retry logic with exponential backoff (3 attempts max)
- Dead letter queue for failed messages

**External Services:**
- SendGrid (email)
- Twilio (SMS)

---

#### Search Indexer Worker

**Purpose:** Synchronize restaurant data to Elasticsearch

**Features:**
- Real-time indexing on restaurant updates
- Full reindex capability (daily maintenance job)
- Change data capture from SQL Server
- Retry logic for failed indexing

**External Services:**
- Elasticsearch (Azure OpenSearch)

---

## ??? Database Architecture

### Database per Service Pattern

Each microservice owns its dedicated SQL Server database:

```
Azure SQL Server: eaterybook-sql-server.database.windows.net

??? EateryBook_Users         (User Service - 8 tables)
?   ??? Users
?   ??? UserProfiles
?   ??? UserPreferences
?   ??? UserOAuthProviders
?   ??? UserLoginHistory
?   ??? ...
?
??? EateryBook_Restaurants   (Restaurant Service - 12 tables)
?   ??? Restaurants
?   ??? Tables
?   ??? RestaurantOperatingHours
?   ??? RestaurantCuisines
?   ??? RestaurantPhotos
?   ??? ...
?
??? EateryBook_Reservations  (Reservation Service - 10 tables)
    ??? Reservations
    ??? ReservationHistory
    ??? NotificationSchedule
    ??? NotificationLog
    ??? ...
```

### Cross-Service Data Access Pattern

**? WRONG: Direct Database Queries**
```csharp
// Reservation Service SHOULD NOT directly query Restaurant database
var restaurant = await _restaurantDbContext.Restaurants
    .Where(r => r.Id == restaurantId)
    .FirstOrDefaultAsync(); // ? NEVER DO THIS
```

**? CORRECT: REST API Calls with Caching**
```csharp
// Reservation Service calls Restaurant Service API
public class ReservationOrchestrator
{
    private readonly IRestaurantServiceClient _restaurantClient;
    private readonly IDistributedCache _cache;
    
    public async Task<Reservation> CreateReservationAsync(...)
    {
        // 1. Try cache first (60-minute TTL)
        var restaurant = await _cache.GetOrCreateAsync(
            $"restaurant:{restaurantId}",
            async () => {
                // 2. Call Restaurant Service API if cache miss
                return await _restaurantClient.GetRestaurantAsync(restaurantId);
            },
            TimeSpan.FromMinutes(60)
        );
        
        // 3. Validate operating hours from restaurant data
        if (!restaurant.IsOpenAt(requestedDateTime))
        {
            throw new BusinessRuleException("Restaurant closed");
        }
        
        // 4. Create reservation in own database
        var reservation = await _reservationRepository.CreateAsync(...);
        
        return reservation;
    }
}
```

### Data Consistency Strategy

**Strong Consistency (Within Service):**
- Each service maintains strong consistency within its own database
- ACID transactions within service boundaries
- Row-level locking for critical operations (e.g., prevent double-bookings)

**Eventual Consistency (Cross-Service):**
- Accept eventual consistency for cross-service data
- Cache invalidation via events (Azure Service Bus)
- TTL-based cache expiration as fallback

**Example: Restaurant Update Flow**
```mermaid
sequenceDiagram
    participant Admin
    participant RestService as Restaurant Service
    participant RestDB as Restaurant DB
    participant ServiceBus as Azure Service Bus
    participant ResService as Reservation Service
    participant Cache as Redis
    
    Admin->>RestService: Update restaurant hours
    RestService->>RestDB: UPDATE Restaurants
    RestDB-->>RestService: Success
    
    RestService->>ServiceBus: Publish RestaurantUpdatedEvent
    RestService->>Cache: DEL restaurant:{id}
    
    Note over ServiceBus,ResService: Async event processing
    
    ServiceBus->>ResService: RestaurantUpdatedEvent
    ResService->>Cache: DEL restaurant:{id}
    
    Note over ResService: Next API call fetches fresh data
```

### Key Database Features

**SQL Server 2022 Advanced Features:**
- **Always Encrypted:** Protects sensitive user data (PII, payment info)
- **Temporal Tables:** Automatic audit trail for all changes
- **Row-Level Locking:** Prevents double-bookings (`WITH (UPDLOCK, ROWLOCK)`)
- **Columnstore Indexes:** Optimizes analytics queries
- **JSON Support:** Flexible schema for user preferences
- **Spatial Indexes:** Geolocation queries for restaurant search

**High Availability:**
- Always On Availability Groups (production)
- Geo-redundant backups (30-day retention)
- Point-in-time restore capability
- Read replicas for analytics workloads

---

## ?? Communication Patterns

### Synchronous Communication (REST APIs)

**Use Cases:**
- Client to API Gateway
- API Gateway to microservices
- Microservice-to-microservice (cached)

**Example:**
```
Frontend ? APIM ? Reservation Service ? Restaurant Service (Get operating hours)
                                      ? (cached 60 min)
                                     Redis
```

**Characteristics:**
- Timeout: 30 seconds
- Retry: 3 attempts with exponential backoff
- Circuit breaker pattern for fault tolerance
- Response caching in Redis (5-60 minute TTL)

---

### Asynchronous Communication (Event-Driven)

**Use Cases:**
- Notifications (email, SMS)
- Search indexing
- Cross-service updates

**Example:**
```
Reservation Service ? Azure Service Bus ? Notification Worker ? SendGrid/Twilio
                    ?
             RestaurantUpdatedEvent
                    ?
               Search Indexer Worker ? Elasticsearch
```

**Characteristics:**
- At-least-once delivery guarantee
- Max delivery attempts: 3
- Dead letter queue for failed messages
- Retry delay: Exponential backoff (1 min, 5 min, 15 min)

---

## ??? Security Architecture

### Zero Trust Model

```
[User] ? [Azure AD B2C] ? [JWT Token] ? [APIM Validation] ? [Service]
                                                    ?
                                              [Key Vault]
                                                    ?
                                           [Database (TDE)]
```

**Security Layers:**
1. **Authentication:** Azure AD B2C + OAuth 2.0 + JWT tokens
2. **Authorization:** Role-based access control (RBAC)
3. **Network:** Private endpoints, NSG rules, Azure Firewall
4. **Data:** Encryption at rest (TDE) and in transit (TLS 1.3)
5. **Secrets:** Azure Key Vault (no secrets in code)
6. **Monitoring:** Azure Sentinel (SIEM) + Microsoft Defender

**Compliance:**
- OWASP Top 10 compliance
- SOC 2 Type II readiness
- GDPR compliance (right to be forgotten, data portability)
- CCPA compliance (consumer privacy rights)

---

## ?? Performance & Scalability

### Performance Targets

| Metric | Target | Current (Phase 1) |
|--------|--------|-------------------|
| API Response Time (p95) | < 500ms | ~350ms ? |
| Database Query Time (p95) | < 100ms | ~75ms ? |
| Search Performance | < 300ms | ~180ms ? |
| Page Load Time | < 2 seconds | ~1.5s ? |
| Cache Hit Rate | > 80% | 85% ? |

### Scalability Targets

| Metric | Phase 1 (MVP) | Phase 2 (Beta) | Phase 3 (Launch) |
|--------|---------------|----------------|------------------|
| Concurrent Users | 10,000 | 50,000 | 200,000 |
| Requests per Minute | 10,000 | 50,000 | 200,000 |
| Database Size | 10 GB | 50 GB | 200 GB |
| Restaurant Count | 100 | 500 | 2,000 |
| Daily Reservations | 1,000 | 10,000 | 50,000 |

### Auto-Scaling Configuration

```yaml
Azure Container Apps:
  minReplicas: 2
  maxReplicas: 10
  scaleRules:
    - http:
        concurrent: 100  # Scale at 100 concurrent requests
    - cpu:
        utilization: 70  # Scale at 70% CPU usage
    - memory:
        utilization: 80  # Scale at 80% memory usage
```

---

## ?? Deployment Architecture

### CI/CD Pipeline

```
Developer ? Git Push ? GitHub Actions ? Build + Test ? Docker Image ? Azure Container Registry
                                            ?
                                   Deploy to Environment
                                            ?
                      Dev (auto) ? Staging (approval) ? Production (approval)
```

**Environments:**
1. **Development:** Auto-deploy on merge to `main`, 1 replica per service
2. **Staging:** Manual approval, prod-like configuration, 2 replicas per service
3. **Production:** Manual approval, blue/green deployment, 2-10 auto-scaled replicas

**Deployment Strategy:**
- **Canary Releases:** 10% ? 50% ? 100% traffic rollout
- **Blue/Green Deployments:** Zero-downtime updates
- **Automatic Rollback:** On health check failure

---

## ?? Monitoring & Observability

### Monitoring Stack

```
Application ? Application Insights ? Log Analytics ? Azure Monitor
     ?                                                      ?
  Custom Events                                      Alert Rules
     ?                                                      ?
  Dashboards                                         PagerDuty
```

**Key Metrics Tracked:**
- Request rate, response times, error rates
- Database query performance
- Cache hit rates
- Service dependencies and failures
- Resource utilization (CPU, memory, network)

**Alerting:**
- CPU > 80%: Warning
- Memory > 85%: Critical
- Error rate > 1%: Critical
- Response time > 1s: Warning

---

## ?? Disaster Recovery

### Recovery Objectives

| Component | RTO | RPO | Strategy |
|-----------|-----|-----|----------|
| Web Application | 5 min | 0 | Azure Front Door automatic failover |
| API Gateway | 5 min | 0 | Multi-region APIM |
| Microservices | 15 min | 0 | Scale up secondary region |
| SQL Database | 15 min | 15 min | Geo-replication + transaction log backup |
| Redis Cache | 5 min | 0 | Geo-replication (rebuild on failure) |
| Elasticsearch | 30 min | 1 hour | Snapshot restore |

### DR Strategy

**Primary Region:** East US (production workload)  
**Secondary Region:** West US (warm standby at 20% capacity)

**Failover Process:**
1. Automatic detection (health checks fail)
2. DNS update (Azure Traffic Manager)
3. Promote secondary database to primary
4. Scale up secondary services (20% ? 100%)
5. Verify health and data consistency

**Total RTO:** 15 minutes  
**Total RPO:** 15 minutes

---

## ?? Repository Structure

### Current Repositories

**GitHub Organization:** `tharper1977-poc-er`

```
? eatery-reservations-user-api    - User Service (correct)
? eatery-reservations-api         - Combined (needs splitting)
? eatery-reservations-db          - Database projects (needs splitting)
? eatery-reservations-web         - Frontend (correct)
```

### Target Repository Structure

```
Core Microservices:
??? eaterybook-user-service          - User authentication, profiles
??? eaterybook-restaurant-service    - Restaurant management
??? eaterybook-reservation-service   - Booking engine
??? eaterybook-notification-worker   - Background notifications
??? eaterybook-search-indexer-worker - Elasticsearch sync

Frontend:
??? eaterybook-web                   - Next.js + React

Data & Infrastructure:
??? eaterybook-database              - 3 SQL Server DACPAC projects
??? eaterybook-infrastructure        - Azure Bicep/Terraform

Shared Libraries:
??? eaterybook-shared-contracts      - DTOs, interfaces, events
??? eaterybook-common                - Utilities, adapters

DevOps:
??? eaterybook-github-actions        - Reusable workflows
```

**Migration Timeline:** 4 weeks (phased approach)

See: `/Architecture/Repository-Management-Guide.md`

---

## ?? Documentation Index

### Architecture Documents

| Document | Description | Location |
|----------|-------------|----------|
| **Architecture Summary** | This document - executive overview | `/Architecture/Architecture-Summary.md` |
| **Technical Architecture** | Detailed system design (25+ diagrams) | `/Architecture/Technical-Architecture.md` |
| **Technical Process Flows** | Operational workflows (25+ diagrams) | `/Architecture/Technical-Process-Flows.md` |
| **Repository Management Guide** | Multi-repo strategy, CI/CD, CODEOWNERS | `/Architecture/Repository-Management-Guide.md` |

### Planning Documents

| Document | Description | Location |
|----------|-------------|----------|
| **Project Overview** | Business plan, market analysis | `/Documents/Project-Overview.md` |
| **Work Breakdown Structure** | Complete WBS with all epics | `/Planning/Work-Breakdown-Structure.md` |
| **Phase 1 Technical Work** | MVP technical requirements | `/Planning/Phase-1-MVP-Development/Phase-1-Technical-Work.md` |

### Domain Documents

| Document | Epics | Location |
|----------|-------|----------|
| **User Management** | 3 epics, 110 story points | `/Planning/Domain-User-Management.md` |
| **Restaurant Management** | 4 epics, 212 story points | `/Planning/Domain-Restaurant-Management.md` |
| **Reservation Management** | 6 epics, 343 story points | `/Planning/Domain-Reservation-Management.md` |
| **Search & Discovery** | 4 epics, 233 story points | `/Planning/Domain-Search-Discovery.md` |
| **Notifications** | 4 epics, 89 story points | `/Planning/Domain-Notifications.md` |
| **Admin Portal** | 4 epics, 199 story points | `/Planning/Domain-Admin-Portal.md` |

---

## ?? Key Takeaways

### For Executives

? **Cloud-native architecture** ensures scalability and reliability  
? **Microservices design** enables independent team velocity  
? **99.9% uptime SLA** with automatic failover and disaster recovery  
? **$7,200/month** Phase 1 infrastructure cost (scales with revenue)  
? **18-month MVP timeline** with phased releases

### For Engineers

? **Clean architecture** with adapter-based design  
? **Separate repositories** per microservice for parallel development  
? **Automated CI/CD** with GitHub Actions  
? **Comprehensive testing** (unit, integration, E2E)  
? **Modern tech stack** (.NET 10, React 18, Azure)

### For Stakeholders

? **Production-ready platform** with enterprise-grade security  
? **Scalable from 100 to 100,000 restaurants** without re-architecture  
? **Comprehensive monitoring** with real-time alerts  
? **Documented processes** for all major operations  
? **Clear ownership** via CODEOWNERS and team structure

---

## ?? Contact

- **Architecture Questions:** Slack `#architecture` or create issue in `eaterybook-docs`
- **Technical Questions:** Slack `#engineering`
- **DevOps Questions:** Slack `#devops`

---

**Last Updated:** February 8, 2026  
**Next Review:** March 8, 2026  
**Document Owner:** CTO + Lead Architect

---

**End of Architecture Summary**
