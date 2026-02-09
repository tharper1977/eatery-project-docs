# EateryBook Platform - Technical Architecture
## Comprehensive System Design & Infrastructure

**Version:** 1.0  
**Last Updated:** February 8, 2026  
**Status:** Phase 1 MVP Architecture  
**Owner:** CTO + Lead Architect

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Azure Infrastructure Architecture](#azure-infrastructure-architecture)
3. [Network Architecture](#network-architecture)
4. [Security Architecture](#security-architecture)
5. [Microservices Architecture](#microservices-architecture)
6. [Data Architecture](#data-architecture)
7. [Integration Architecture](#integration-architecture)
8. [Deployment Architecture](#deployment-architecture)
9. [Monitoring & Observability](#monitoring--observability)
10. [Disaster Recovery & Business Continuity](#disaster-recovery--business-continuity)

---

## Architecture Overview

### System Context

EateryBook is a cloud-native, microservices-based restaurant reservation platform built on Microsoft Azure. The system follows clean architecture principles with adapter-based design patterns.

### High-Level Architecture

```mermaid
C4Context
    title System Context Diagram - EateryBook Platform

    Person(diner, "Diner", "End user looking to make restaurant reservations")
    Person(restaurantOwner, "Restaurant Owner", "Manages restaurant profile and reservations")
    Person(admin, "Platform Admin", "Manages platform operations")

    System_Boundary(eaterybook, "EateryBook Platform") {
        System(webApp, "Web Application", "Next.js + React")
        System(apiGateway, "API Gateway", "Azure APIM")
        System(userService, "User Service", ".NET 10 Microservice")
        System(restaurantService, "Restaurant Service", ".NET 10 Microservice")
        System(reservationService, "Reservation Service", ".NET 10 Microservice")
    }

    System_Ext(google, "Google Services", "OAuth, Maps, Analytics")
    System_Ext(sendgrid, "SendGrid", "Email delivery")
    System_Ext(twilio, "Twilio", "SMS delivery")
    System_Ext(stripe, "Stripe", "Payment processing (Phase 2)")

    Rel(diner, webApp, "Uses", "HTTPS")
    Rel(restaurantOwner, webApp, "Manages", "HTTPS")
    Rel(admin, webApp, "Administers", "HTTPS")
    
    Rel(webApp, apiGateway, "API Calls", "HTTPS/REST")
    Rel(apiGateway, userService, "Routes", "HTTPS")
    Rel(apiGateway, restaurantService, "Routes", "HTTPS")
    Rel(apiGateway, reservationService, "Routes", "HTTPS")
    
    Rel(userService, google, "OAuth login", "HTTPS")
    Rel(restaurantService, google, "Geocoding", "HTTPS")
    Rel(reservationService, sendgrid, "Email notifications", "HTTPS")
    Rel(reservationService, twilio, "SMS notifications", "HTTPS")
```

---

## Azure Infrastructure Architecture

### Complete Azure Environment

```mermaid
graph TB
    subgraph Internet["Public Internet"]
        Users[End Users<br/>Diners & Restaurant Owners]
        AdminUsers[Platform Admins]
    end
    
    subgraph AzureFrontDoor["Azure Front Door (Global)"]
        AFD[Azure Front Door<br/>CDN + WAF<br/>SSL Termination]
        WAF[Web Application Firewall<br/>OWASP Top 10 Protection<br/>DDoS Protection]
    end
    
    subgraph AzureRegion["Azure Region: East US"]
        subgraph DMZ["DMZ / Public Zone"]
            AppGW[Azure Application Gateway<br/>Load Balancer<br/>Public IP: 20.x.x.x]
            APIM[Azure API Management<br/>API Gateway<br/>Rate Limiting]
        end
        
        subgraph AppZone["Application Zone (Private VNet)"]
            subgraph ACA["Azure Container Apps"]
                UserSvc[User Service<br/>Container<br/>Private: 10.1.1.0/24]
                RestSvc[Restaurant Service<br/>Container<br/>Private: 10.1.2.0/24]
                ResSvc[Reservation Service<br/>Container<br/>Private: 10.1.3.0/24]
                NotifWorker[Notification Worker<br/>Container<br/>Private: 10.1.4.0/24]
            end
        end
        
        subgraph DataZone["Data Zone (Private VNet)"]
            subgraph SQLServers["SQL Servers"]
                UserDB[(User Database<br/>SQL Server<br/>Private: 10.2.1.0/24)]
                RestDB[(Restaurant Database<br/>SQL Server<br/>Private: 10.2.2.0/24)]
                ResDB[(Reservation Database<br/>SQL Server<br/>Private: 10.2.3.0/24)]
            end
            
            Redis[("Redis Cache<br/>Premium Tier<br/>Private: 10.2.4.0/24")]
            ServiceBus["Azure Service Bus<br/>Premium Tier<br/>Private Endpoint"]
        end
        
        subgraph SearchZone["Search Zone (Private VNet)"]
            Elastic["Elasticsearch<br/>Azure VM<br/>Private: 10.3.1.0/24"]
        end
        
        subgraph StorageZone["Storage Zone"]
            BlobStorage[("Azure Blob Storage<br/>Restaurant Images<br/>Private Endpoint")]
        end
        
        subgraph MonitoringZone["Monitoring & Management"]
            AppInsights[Application Insights<br/>Telemetry]
            LogAnalytics[Log Analytics<br/>Workspace]
            KeyVault[Azure Key Vault<br/>Secrets Management]
        end
    end
    
    subgraph ExternalServices["External Services"]
        Google[Google Services<br/>OAuth, Maps API]
        SendGrid[SendGrid<br/>Email Service]
        Twilio[Twilio<br/>SMS Service]
    end
    
    Users -->|HTTPS| AFD
    AdminUsers -->|HTTPS + VPN| AFD
    AFD --> WAF
    WAF --> AppGW
    AppGW --> APIM
    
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
    RestSvc --> BlobStorage
    
    ResSvc --> ServiceBus
    NotifWorker --> ServiceBus
    
    UserSvc --> KeyVault
    RestSvc --> KeyVault
    ResSvc --> KeyVault
    
    UserSvc --> AppInsights
    RestSvc --> AppInsights
    ResSvc --> AppInsights
    
    UserSvc --> Google
    RestSvc --> Google
    NotifWorker --> SendGrid
    NotifWorker --> Twilio
    
    AppInsights --> LogAnalytics
    
    style Internet fill:#e3f2fd
    style AzureFrontDoor fill:#fff3e0
    style DMZ fill:#ffebee
    style AppZone fill:#e8f5e9
    style DataZone fill:#f3e5f5
    style SearchZone fill:#fff9c4
    style StorageZone fill:#e1f5fe
    style MonitoringZone fill:#f3e5f5
    style ExternalServices fill:#fce4ec
```

### Azure Resource Hierarchy

```mermaid
graph TB
    subgraph TenantLevel["Azure AD Tenant: eaterybook.com"]
        AAD[Azure Active Directory<br/>Identity Provider]
    end
    
    subgraph SubscriptionLevel["Azure Subscription: Production"]
        Subscription[Subscription ID:<br/>xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx]
    end
    
    subgraph ResourceGroups["Resource Groups"]
        RG_Network[eaterybook-network-rg<br/>VNets, NSGs, Firewalls]
        RG_Compute[eaterybook-compute-rg<br/>Container Apps, VMs]
        RG_Data[eaterybook-data-rg<br/>Databases, Storage]
        RG_Security[eaterybook-security-rg<br/>Key Vault, Policies]
        RG_Monitoring[eaterybook-monitoring-rg<br/>App Insights, Log Analytics]
    end
    
    subgraph Resources["Azure Resources"]
        VNet[Virtual Network<br/>10.0.0.0/8]
        NSG[Network Security Groups<br/>Firewall Rules]
        ContainerApps[Azure Container Apps<br/>Microservices]
        SQLServers[SQL Servers<br/>3 Databases]
        KeyVault_Res[Key Vault<br/>Secrets]
        AppInsights_Res[Application Insights<br/>Monitoring]
    end
    
    AAD --> Subscription
    Subscription --> RG_Network
    Subscription --> RG_Compute
    Subscription --> RG_Data
    Subscription --> RG_Security
    Subscription --> RG_Monitoring
    
    RG_Network --> VNet
    RG_Network --> NSG
    RG_Compute --> ContainerApps
    RG_Data --> SQLServers
    RG_Security --> KeyVault_Res
    RG_Monitoring --> AppInsights_Res
    
    style TenantLevel fill:#e3f2fd
    style SubscriptionLevel fill:#fff3e0
    style ResourceGroups fill:#e8f5e9
    style Resources fill:#f3e5f5
```

---

## Network Architecture

### Virtual Network Topology

```mermaid
graph TB
    subgraph AzureRegion["Azure Region: East US (Primary)"]
        subgraph VNet["Virtual Network: eaterybook-vnet (10.0.0.0/8)"]
            subgraph PublicSubnet["Public Subnet (10.0.1.0/24)"]
                AppGW_Net[Application Gateway<br/>10.0.1.10]
                APIM_Net[API Management<br/>10.0.1.20]
                Bastion[Azure Bastion<br/>10.0.1.30]
            end
            
            subgraph AppSubnet["Application Subnet (10.1.0.0/16)"]
                UserSvc_Net[User Service<br/>10.1.1.0/24<br/>Auto-scaled: 2-10 instances]
                RestSvc_Net[Restaurant Service<br/>10.1.2.0/24<br/>Auto-scaled: 2-10 instances]
                ResSvc_Net[Reservation Service<br/>10.1.3.0/24<br/>Auto-scaled: 3-15 instances]
                Worker_Net[Notification Worker<br/>10.1.4.0/24<br/>Auto-scaled: 1-5 instances]
            end
            
            subgraph DataSubnet["Data Subnet (10.2.0.0/16)"]
                UserDB_Net[User DB<br/>10.2.1.10<br/>SQL Server]
                RestDB_Net[Restaurant DB<br/>10.2.2.10<br/>SQL Server]
                ResDB_Net[Reservation DB<br/>10.2.3.10<br/>SQL Server]
                Redis_Net[Redis Cache<br/>10.2.4.10<br/>Premium Tier]
                ServiceBus_Net[Service Bus<br/>10.2.5.10<br/>Private Endpoint]
            end
            
            subgraph SearchSubnet["Search Subnet (10.3.0.0/16)"]
                Elastic_Net[Elasticsearch Cluster<br/>10.3.1.10-12<br/>3 Nodes]
            end
        end
        
        subgraph NSG["Network Security Groups"]
            NSG_Public[Public NSG<br/>Allow: 443, 80<br/>Deny: All Others]
            NSG_App[App NSG<br/>Allow: From Public NSG<br/>Allow: To Data NSG]
            NSG_Data[Data NSG<br/>Allow: From App NSG Only<br/>Deny: Internet]
        end
        
        PublicSubnet --> NSG_Public
        AppSubnet --> NSG_App
        DataSubnet --> NSG_Data
        SearchSubnet --> NSG_Data
        
        AppGW_Net --> UserSvc_Net
        AppGW_Net --> RestSvc_Net
        AppGW_Net --> ResSvc_Net
        
        UserSvc_Net --> UserDB_Net
        RestSvc_Net --> RestDB_Net
        ResSvc_Net --> ResDB_Net
        
        UserSvc_Net --> Redis_Net
        RestSvc_Net --> Redis_Net
        ResSvc_Net --> Redis_Net
        
        RestSvc_Net --> Elastic_Net
        ResSvc_Net --> ServiceBus_Net
        Worker_Net --> ServiceBus_Net
    end
    
    subgraph AzureRegionDR["Azure Region: West US (DR)"]
        VNetDR[Virtual Network: eaterybook-vnet-dr<br/>10.10.0.0/8<br/>Geo-Replicated]
    end
    
    VNet -.->|VNet Peering| VNetDR
    
    style PublicSubnet fill:#ffebee
    style AppSubnet fill:#e8f5e9
    style DataSubnet fill:#e3f2fd
    style SearchSubnet fill:#fff9c4
    style NSG fill:#f3e5f5
    style AzureRegionDR fill:#fce4ec
```

### Firewall Rules & Security Zones

```mermaid
graph TB
    subgraph Internet_Zone["Internet Zone (Untrusted)"]
        Internet[Public Internet<br/>0.0.0.0/0]
    end
    
    subgraph DMZ_Zone["DMZ Zone (Semi-Trusted)"]
        Firewall1[Azure Firewall<br/>North-South Traffic]
        WAF_Zone[Web Application Firewall<br/>OWASP Protection]
        AppGW_Zone[Application Gateway<br/>SSL Termination<br/>Public IP: 20.x.x.x]
    end
    
    subgraph PublicZone["Public Zone (Controlled)"]
        APIM_Zone[API Management<br/>Rate Limiting: 1000 req/min<br/>IP Whitelisting]
    end
    
    subgraph PrivateZone["Private Zone (Trusted)"]
        Firewall2[Azure Firewall<br/>East-West Traffic]
        
        subgraph AppTier["Application Tier"]
            Services[Microservices<br/>Internal IPs Only]
        end
        
        subgraph DataTier["Data Tier"]
            Databases[(Databases<br/>Private Endpoints Only)]
        end
    end
    
    Internet -->|HTTPS: 443| Firewall1
    Firewall1 --> WAF_Zone
    WAF_Zone --> AppGW_Zone
    AppGW_Zone -->|Allowed: 443, 80| APIM_Zone
    APIM_Zone -->|Allowed: Internal Only| Firewall2
    Firewall2 --> Services
    Services -->|Allowed: SQL: 1433<br/>Redis: 6379| Databases
    
    style Internet_Zone fill:#ffcdd2
    style DMZ_Zone fill:#fff3e0
    style PublicZone fill:#fff9c4
    style PrivateZone fill:#e8f5e9
    style DataTier fill:#e3f2fd
```

### Network Security Group (NSG) Rules

**Public Subnet NSG Rules:**
```
Priority  Name                Source      Dest        Port    Action
100       Allow-HTTPS         Internet    *           443     Allow
110       Allow-HTTP          Internet    *           80      Allow
200       Allow-Bastion       VNet        *           22,3389 Allow
65000     Deny-All-Inbound    *           *           *       Deny
```

**Application Subnet NSG Rules:**
```
Priority  Name                Source              Dest        Port      Action
100       Allow-From-APIM     Public-Subnet       *           443       Allow
110       Allow-Inter-Service App-Subnet          App-Subnet  443,8080  Allow
120       Allow-To-Data       App-Subnet          Data-Subnet 1433,6379 Allow
200       Allow-To-Search     App-Subnet          Search      9200      Allow
65000     Deny-All            *                   *           *         Deny
```

**Data Subnet NSG Rules:**
```
Priority  Name                Source              Dest        Port    Action
100       Allow-From-App      App-Subnet          *           1433    Allow
110       Allow-Redis         App-Subnet          *           6379    Allow
120       Allow-ServiceBus    App-Subnet          *           5671    Allow
65000     Deny-All            *                   *           *       Deny
```

---

## Security Architecture

### Zero Trust Security Model

```mermaid
graph TB
    subgraph Users["Users & Identities"]
        Diner[Diner<br/>Azure AD B2C]
        RestaurantAdmin[Restaurant Admin<br/>Azure AD]
        PlatformAdmin[Platform Admin<br/>Azure AD<br/>MFA Required]
    end
    
    subgraph IdentityLayer["Identity & Access Management"]
        AAD[Azure Active Directory<br/>Identity Provider]
        B2C[Azure AD B2C<br/>Consumer Identities]
        RBAC[Role-Based Access Control]
        ConditionalAccess[Conditional Access Policies<br/>MFA, Location, Device]
    end
    
    subgraph NetworkSecurity["Network Security"]
        PrivateLink[Private Link<br/>All Database Connections]
        ServiceEndpoints[Service Endpoints<br/>Storage, Key Vault]
        NSG_Security[Network Security Groups<br/>Zero Trust Rules]
    end
    
    subgraph ApplicationSecurity["Application Security"]
        JWT[JWT Token Validation<br/>15-min Expiry]
        APIKey[API Key Management<br/>Key Vault]
        Encryption[Encryption at Rest<br/>TDE, AES-256]
        EncryptionTransit[Encryption in Transit<br/>TLS 1.3]
    end
    
    subgraph DataSecurity["Data Security"]
        ColumnEncryption[Always Encrypted<br/>Sensitive Data]
        RowLevelSecurity[Row-Level Security<br/>Multi-Tenant Isolation]
        Auditing[SQL Auditing<br/>All Data Access Logged]
    end
    
    subgraph ThreatProtection["Threat Protection"]
        DDoS[DDoS Protection<br/>Azure DDoS Standard]
        WAF_Security[Web Application Firewall<br/>OWASP Rules]
        Defender[Microsoft Defender<br/>for Cloud]
        Sentinel[Azure Sentinel<br/>SIEM]
    end
    
    Diner --> B2C
    RestaurantAdmin --> AAD
    PlatformAdmin --> AAD
    
    B2C --> RBAC
    AAD --> RBAC
    RBAC --> ConditionalAccess
    
    ConditionalAccess --> PrivateLink
    PrivateLink --> ServiceEndpoints
    ServiceEndpoints --> NSG_Security
    
    NSG_Security --> JWT
    JWT --> APIKey
    APIKey --> Encryption
    Encryption --> EncryptionTransit
    
    EncryptionTransit --> ColumnEncryption
    ColumnEncryption --> RowLevelSecurity
    RowLevelSecurity --> Auditing
    
    Auditing --> DDoS
    DDoS --> WAF_Security
    WAF_Security --> Defender
    Defender --> Sentinel
    
    style Users fill:#e3f2fd
    style IdentityLayer fill:#fff3e0
    style NetworkSecurity fill:#e8f5e9
    style ApplicationSecurity fill:#f3e5f5
    style DataSecurity fill:#fff9c4
    style ThreatProtection fill:#ffebee
```

### Authentication & Authorization Flow

```mermaid
sequenceDiagram
    participant User
    participant FrontDoor as Azure Front Door<br/>(CDN + WAF)
    participant AppGW as App Gateway<br/>(Load Balancer)
    participant APIM as API Management<br/>(Gateway)
    participant AAD as Azure AD<br/>(Identity)
    participant Service as Microservice
    participant KeyVault as Key Vault
    participant Database
    
    User->>FrontDoor: 1. HTTPS Request
    FrontDoor->>FrontDoor: 2. WAF Check<br/>(OWASP Rules)
    FrontDoor->>AppGW: 3. Forward (if valid)
    AppGW->>AppGW: 4. SSL Termination
    AppGW->>APIM: 5. Route to APIM
    
    alt Authentication Required
        APIM->>AAD: 6. Validate JWT Token
        AAD-->>APIM: 7. Token Valid + Claims
        APIM->>APIM: 8. Check Rate Limit<br/>(1000 req/min)
        APIM->>APIM: 9. Apply Policies
    end
    
    APIM->>Service: 10. Forward with Token
    Service->>Service: 11. Validate Token<br/>(Middleware)
    Service->>KeyVault: 12. Get DB Connection String
    KeyVault-->>Service: 13. Encrypted Connection String
    Service->>Database: 14. Query (over Private Link)
    Database-->>Service: 15. Results
    Service-->>APIM: 16. Response
    APIM-->>AppGW: 17. Response
    AppGW-->>FrontDoor: 18. Response
    FrontDoor-->>User: 19. HTTPS Response
    
    Note over User,Database: All communication encrypted<br/>Zero Trust principles applied
```

---

## Microservices Architecture

### Service Communication Patterns

```mermaid
graph TB
    subgraph ClientLayer["Client Layer"]
        Web[Web Application<br/>Next.js + React<br/>Deployed to Azure Static Web Apps]
    end
    
    subgraph GatewayLayer["API Gateway Layer"]
        APIM_Comm[Azure API Management<br/>- Request Routing<br/>- Rate Limiting: 1000 req/min<br/>- API Versioning<br/>- Response Caching]
    end
    
    subgraph ServiceLayer["Microservices Layer"]
        direction LR
        UserSvc_Comm[User Service<br/>Port: 443<br/>Handles: Auth, Profile]
        RestSvc_Comm[Restaurant Service<br/>Port: 443<br/>Handles: Restaurants, Search]
        ResSvc_Comm[Reservation Service<br/>Port: 443<br/>Handles: Bookings, Availability]
    end
    
    subgraph MessagingLayer["Async Messaging Layer"]
        ServiceBus_Comm[Azure Service Bus<br/>- notifications-immediate queue<br/>- notifications-scheduled queue<br/>- restaurant-events topic<br/>- reservation-events topic]
    end
    
    subgraph WorkerLayer["Background Workers"]
        NotifWorker_Comm[Notification Worker<br/>Processes: Email, SMS]
        IndexWorker_Comm[Search Indexer Worker<br/>Processes: Elasticsearch sync]
    end
    
    subgraph DataLayer["Data Layer"]
        UserDB_Comm[(User DB)]
        RestDB_Comm[(Restaurant DB)]
        ResDB_Comm[(Reservation DB)]
        Redis_Comm[(Redis Cache)]
        Elastic_Comm[(Elasticsearch)]
    end
    
    Web -->|1. HTTPS/REST| APIM_Comm
    APIM_Comm -->|2. Sync HTTP| UserSvc_Comm
    APIM_Comm -->|2. Sync HTTP| RestSvc_Comm
    APIM_Comm -->|2. Sync HTTP| ResSvc_Comm
    
    UserSvc_Comm --> UserDB_Comm
    RestSvc_Comm --> RestDB_Comm
    ResSvc_Comm --> ResDB_Comm
    
    UserSvc_Comm --> Redis_Comm
    RestSvc_Comm --> Redis_Comm
    ResSvc_Comm --> Redis_Comm
    
    RestSvc_Comm --> Elastic_Comm
    
    ResSvc_Comm -->|3. Async Message| ServiceBus_Comm
    RestSvc_Comm -->|3. Async Message| ServiceBus_Comm
    
    ServiceBus_Comm -->|4. Pull| NotifWorker_Comm
    ServiceBus_Comm -->|4. Pull| IndexWorker_Comm
    
    style ClientLayer fill:#e3f2fd
    style GatewayLayer fill:#fff3e0
    style ServiceLayer fill:#e8f5e9
    style MessagingLayer fill:#f3e5f5
    style WorkerLayer fill:#fff9c4
    style DataLayer fill:#e1f5fe
```

### Inter-Service Communication Protocols

```mermaid
graph LR
    subgraph SyncComm["Synchronous Communication"]
        HTTPS[HTTPS/REST<br/>- Client to API Gateway<br/>- Gateway to Services<br/>- Timeout: 30s<br/>- Retry: 3 attempts]
        gRPC[gRPC (Future)<br/>- Service-to-Service<br/>- High performance<br/>- Binary protocol]
    end
    
    subgraph AsyncComm["Asynchronous Communication"]
        ServiceBus_Protocol[Azure Service Bus<br/>- Event-driven messaging<br/>- At-least-once delivery<br/>- Max delivery count: 3<br/>- Dead letter queue]
        EventGrid[Azure Event Grid (Future)<br/>- Event routing<br/>- Webhooks<br/>- Subscriptions]
    end
    
    subgraph CachingComm["Caching Layer"]
        Redis_Protocol[Redis<br/>- In-memory cache<br/>- TTL: 5-60 minutes<br/>- Pub/Sub for invalidation]
    end
    
    style SyncComm fill:#e3f2fd
    style AsyncComm fill:#fff3e0
    style CachingComm fill:#e8f5e9
```

---

## Data Architecture

### Database Design

```mermaid
erDiagram
    Users ||--o{ Reservations : makes
    Users ||--o{ UserPreferences : has
    Users ||--|| UserProfile : has
    
    Restaurants ||--o{ Reservations : receives
    Restaurants ||--o{ RestaurantOperatingHours : has
    Restaurants ||--o{ Tables : contains
    Restaurants ||--o{ RestaurantCuisines : offers
    Restaurants ||--o{ RestaurantPhotos : displays
    
    Tables ||--o{ Reservations : assigned
    
    Reservations ||--o{ ReservationHistory : tracks
    
    Users {
        guid UserId PK
        string Email UK
        string PasswordHash
        bit EmailConfirmed
        datetime CreatedAt
        datetime ModifiedAt
        datetime SysStartTime
        datetime SysEndTime
    }
    
    Restaurants {
        guid RestaurantId PK
        string Name
        string Description
        string Address
        decimal Latitude
        decimal Longitude
        geography Location
        int Capacity
        bit IsActive
        datetime SysStartTime
        datetime SysEndTime
    }
    
    Reservations {
        guid ReservationId PK
        guid UserId FK
        guid RestaurantId FK
        guid TableId FK
        datetime ReservationDateTime
        int PartySize
        string Status
        string ConfirmationNumber UK
        datetime CreatedAt
        datetime ModifiedAt
        datetime SysStartTime
        datetime SysEndTime
    }
    
    Tables {
        guid TableId PK
        guid RestaurantId FK
        int TableNumber
        int Capacity
        string TableType
        bit IsActive
    }
```

### Data Flow Architecture

```mermaid
graph TB
    subgraph ApplicationLayer["Application Layer"]
        API[Microservices<br/>Business Logic]
    end
    
    subgraph CachingLayer["Caching Layer (Read)"]
        Redis_Data[Redis Cache<br/>- User sessions: 15 min TTL<br/>- Restaurant data: 60 min TTL<br/>- Availability: 5 min TTL<br/>Hit rate target: 80%]
    end
    
    subgraph PrimaryStorage["Primary Storage (Write & Read)"]
        SQLPrimary[(SQL Server Primary<br/>East US<br/>- Always On Availability Group<br/>- Synchronous replication)]
    end
    
    subgraph SecondaryStorage["Secondary Storage (Read-Only)"]
        SQLSecondary[(SQL Server Secondary<br/>West US<br/>- Asynchronous replication<br/>- Read-only queries<br/>- Disaster Recovery)]
    end
    
    subgraph SearchIndex["Search Index"]
        Elasticsearch_Data[(Elasticsearch<br/>- Restaurant search<br/>- Near real-time indexing<br/>- 3-node cluster)]
    end
    
    subgraph BlobStorage["Blob Storage"]
        Blob_Data[("Azure Blob Storage<br/>- Restaurant images<br/>- Hot tier: Active images<br/>- Cool tier: Archive<br/>- Geo-redundant (GRS)")]
    end
    
    subgraph BackupStorage["Backup Storage"]
        Backup[("Azure Backup<br/>- SQL backups: Daily full, hourly incremental<br/>- Blob snapshots: Daily<br/>- Retention: 30 days")]
    end
    
    API -->|1. Check Cache| Redis_Data
    Redis_Data -->|Cache Miss| SQLPrimary
    API -->|2. Write| SQLPrimary
    SQLPrimary -->|3. Replicate| SQLSecondary
    SQLPrimary -->|4. Change Data Capture| Elasticsearch_Data
    API -->|5. Upload Image| Blob_Data
    
    SQLPrimary -.->|Backup| Backup
    Blob_Data -.->|Snapshot| Backup
    
    style ApplicationLayer fill:#e3f2fd
    style CachingLayer fill:#fff3e0
    style PrimaryStorage fill:#e8f5e9
    style SecondaryStorage fill:#f3e5f5
    style SearchIndex fill:#fff9c4
    style BlobStorage fill:#e1f5fe
    style BackupStorage fill:#fce4ec
```

### Data Residency & Compliance

```mermaid
graph TB
    subgraph DataClassification["Data Classification"]
        PII[Personal Identifiable Information<br/>- User email, phone, name<br/>- Encryption: Always Encrypted<br/>- Access: Audit logged]
        
        PCI[Payment Card Information (Phase 2)<br/>- Credit card data<br/>- Tokenized via Stripe<br/>- Never stored directly]
        
        BusinessData[Business Data<br/>- Restaurant info, reservations<br/>- Encryption: TDE<br/>- Backup: Daily]
    end
    
    subgraph Compliance["Compliance Requirements"]
        GDPR[GDPR (EU)<br/>- Right to be forgotten<br/>- Data portability<br/>- Consent management]
        
        CCPA[CCPA (California)<br/>- Consumer rights<br/>- Opt-out mechanisms]
        
        SOC2[SOC 2 Type II<br/>- Security controls<br/>- Audit trail<br/>- Annual certification]
    end
    
    subgraph DataResidency["Data Residency"]
        USEast[Primary: East US<br/>- Production data<br/>- Active workloads]
        
        USWest[Secondary: West US<br/>- Disaster recovery<br/>- Read replicas]
        
        EURegion[Future: EU Region<br/>- GDPR compliance<br/>- European users]
    end
    
    PII --> GDPR
    PII --> CCPA
    BusinessData --> SOC2
    
    GDPR --> EURegion
    CCPA --> USEast
    SOC2 --> USEast
    SOC2 --> USWest
    
    style DataClassification fill:#e3f2fd
    style Compliance fill:#fff3e0
    style DataResidency fill:#e8f5e9
```

---

## Integration Architecture

### External Service Integrations

```mermaid
graph TB
    subgraph Platform["EateryBook Platform"]
        Services[Microservices]
        InfraAdapters[Infrastructure Adapters]
    end
    
    subgraph Authentication["Authentication Services"]
        Google[Google OAuth<br/>- Client ID from Key Vault<br/>- Redirect URI configured<br/>- Scope: email, profile]
        
        Facebook[Facebook OAuth<br/>- App ID from Key Vault<br/>- Permissions: email, public_profile]
        
        Apple[Apple Sign In<br/>- Service ID from Key Vault<br/>- Privacy-focused]
    end
    
    subgraph Mapping["Mapping & Location Services"]
        GoogleMaps[Google Maps API<br/>- Geocoding API<br/>- Places API<br/>- Distance Matrix API<br/>Rate limit: 100k requests/day]
    end
    
    subgraph Communications["Communication Services"]
        SendGrid_Integ[SendGrid<br/>- Transactional emails<br/>- Templates managed<br/>- Webhook for delivery status<br/>Rate limit: Unlimited (paid tier)]
        
        Twilio_Integ[Twilio<br/>- SMS notifications<br/>- Phone number: +1-XXX-XXX-XXXX<br/>Cost: $0.0079 per SMS]
    end
    
    subgraph Payments["Payment Services (Phase 2)"]
        Stripe[Stripe<br/>- Payment processing<br/>- PCI compliance<br/>- Webhook for events]
    end
    
    subgraph Analytics["Analytics & Monitoring"]
        GoogleAnalytics[Google Analytics<br/>- User behavior tracking<br/>- Conversion funnels]
        
        Segment[Segment (Future)<br/>- Event tracking<br/>- Multi-destination routing]
    end
    
    Services --> InfraAdapters
    
    InfraAdapters --> Google
    InfraAdapters --> Facebook
    InfraAdapters --> Apple
    InfraAdapters --> GoogleMaps
    InfraAdapters --> SendGrid_Integ
    InfraAdapters --> Twilio_Integ
    InfraAdapters --> Stripe
    
    Services --> GoogleAnalytics
    Services --> Segment
    
    style Platform fill:#e3f2fd
    style Authentication fill:#fff3e0
    style Mapping fill:#e8f5e9
    style Communications fill:#f3e5f5
    style Payments fill:#fff9c4
    style Analytics fill:#fce4ec
```

### API Gateway Configuration

```yaml
# Azure API Management Configuration
apiVersion: 2022-08-01
kind: ApiManagement
name: eaterybook-apim
location: eastus

apis:
  - name: user-api
    path: /api/users
    backend: https://user-service.internal.eastus.azurecontainerapps.io
    policies:
      - rate-limit: 1000 calls per 1 minute
      - quota: 100000 calls per 1 week
      - jwt-validate: true
      - cors: enabled
    
  - name: restaurant-api
    path: /api/restaurants
    backend: https://restaurant-service.internal.eastus.azurecontainerapps.io
    policies:
      - rate-limit: 1000 calls per 1 minute
      - response-cache: 5 minutes
      - jwt-validate: true
    
  - name: reservation-api
    path: /api/reservations
    backend: https://reservation-service.internal.eastus.azurecontainerapps.io
    policies:
      - rate-limit: 500 calls per 1 minute
      - jwt-validate: true
      - request-throttle: 10 concurrent requests per user

security:
  jwt:
    issuer: https://login.microsoftonline.com/{tenant-id}
    audience: api://eaterybook
    
  subscription-key:
    header-name: Ocp-Apim-Subscription-Key
    required: true for external partners
```

---

## Deployment Architecture

### CI/CD Pipeline

```mermaid
graph LR
    subgraph Development["Development"]
        Dev[Developer<br/>Local Machine]
        Git[GitHub Repository<br/>Feature Branch]
    end
    
    subgraph BuildPhase["Build Phase"]
        Actions[GitHub Actions<br/>Workflow]
        Build[Build & Test<br/>- .NET Build<br/>- Unit Tests<br/>- Code Coverage: 80%+]
        SonarQube[SonarQube<br/>Code Quality<br/>Security Scan]
        Docker[Docker Build<br/>Container Image]
    end
    
    subgraph ArtifactPhase["Artifact Phase"]
        ACR[Azure Container Registry<br/>eaterybook.azurecr.io<br/>- Image Scanning<br/>- Vulnerability Check]
    end
    
    subgraph DeploymentPhase["Deployment Phase"]
        DevEnv[Development Environment<br/>- Auto-deploy from main<br/>- Internal testing]
        
        StagingEnv[Staging Environment<br/>- Manual approval required<br/>- QA testing<br/>- Performance testing]
        
        ProdEnv[Production Environment<br/>- Blue/Green deployment<br/>- Canary release (10% ? 50% ? 100%)<br/>- Rollback capability]
    end
    
    subgraph Monitoring["Post-Deployment"]
        HealthCheck[Health Checks<br/>- Liveness: /health/live<br/>- Readiness: /health/ready]
        
        Smoke[Smoke Tests<br/>- Critical path validation<br/>- API endpoint checks]
    end
    
    Dev -->|1. Push Code| Git
    Git -->|2. Trigger| Actions
    Actions --> Build
    Build --> SonarQube
    SonarQube -->|Quality Gate Pass| Docker
    Docker -->|3. Push Image| ACR
    
    ACR -->|4. Deploy| DevEnv
    DevEnv -->|Tests Pass| StagingEnv
    StagingEnv -->|Approval| ProdEnv
    
    ProdEnv --> HealthCheck
    HealthCheck --> Smoke
    
    style Development fill:#e3f2fd
    style BuildPhase fill:#fff3e0
    style ArtifactPhase fill:#e8f5e9
    style DeploymentPhase fill:#f3e5f5
    style Monitoring fill:#fff9c4
```

### Environment Configuration

```mermaid
graph TB
    subgraph Environments["Deployment Environments"]
        subgraph Dev["Development Environment"]
            DevServices[Services: 1 replica each<br/>Database: Shared dev DB<br/>Caching: Redis dev tier<br/>URL: https://dev.eaterybook.com<br/>Budget: $500/month]
        end
        
        subgraph Staging["Staging Environment"]
            StagingServices[Services: 2 replicas each<br/>Database: Staging DB (prod-like)<br/>Caching: Redis standard tier<br/>URL: https://staging.eaterybook.com<br/>Budget: $2,000/month]
        end
        
        subgraph Prod["Production Environment"]
            ProdServices[Services: Auto-scale 2-10 replicas<br/>Database: Production (HA)<br/>Caching: Redis premium tier<br/>URL: https://eaterybook.com<br/>Budget: $10,000/month]
        end
    end
    
    subgraph Config["Configuration Management"]
        KeyVault_Deploy[Azure Key Vault<br/>- Secrets per environment<br/>- Automatic rotation<br/>- RBAC access control]
        
        AppConfig[Azure App Configuration<br/>- Feature flags<br/>- Environment-specific settings<br/>- Real-time updates]
    end
    
    Dev --> KeyVault_Deploy
    Staging --> KeyVault_Deploy
    Prod --> KeyVault_Deploy
    
    Dev --> AppConfig
    Staging --> AppConfig
    Prod --> AppConfig
    
    style Dev fill:#e3f2fd
    style Staging fill:#fff3e0
    style Prod fill:#e8f5e9
    style Config fill:#f3e5f5
```

---

## Monitoring & Observability

### Observability Stack

```mermaid
graph TB
    subgraph Applications["Applications & Services"]
        UserSvc_Mon[User Service]
        RestSvc_Mon[Restaurant Service]
        ResSvc_Mon[Reservation Service]
        Workers_Mon[Background Workers]
    end
    
    subgraph Telemetry["Telemetry Collection"]
        AppInsights_Mon[Application Insights<br/>- Distributed tracing<br/>- Dependency tracking<br/>- Performance metrics<br/>- Custom events]
        
        Prometheus[Prometheus (Future)<br/>- Metrics scraping<br/>- Time-series data]
    end
    
    subgraph Logging["Centralized Logging"]
        LogAnalytics_Mon[Log Analytics Workspace<br/>- Kusto Query Language (KQL)<br/>- Log retention: 90 days<br/>- 10 GB/day ingestion]
        
        Serilog[Serilog<br/>- Structured logging<br/>- Correlation IDs<br/>- Log levels]
    end
    
    subgraph Monitoring["Monitoring & Alerting"]
        AzureMonitor[Azure Monitor<br/>- Metrics dashboard<br/>- Alert rules<br/>- Action groups]
        
        Alerts[Alert Configuration<br/>- CPU > 80%: Warning<br/>- Memory > 85%: Critical<br/>- Response time > 1s: Warning<br/>- Error rate > 1%: Critical]
    end
    
    subgraph Dashboards["Dashboards & Visualization"]
        Grafana[Grafana<br/>- Real-time dashboards<br/>- Custom metrics<br/>- SLA tracking]
        
        PowerBI[Power BI<br/>- Business analytics<br/>- KPI dashboards<br/>- Executive reports]
    end
    
    subgraph Incident["Incident Management"]
        PagerDuty[PagerDuty<br/>- On-call rotation<br/>- Escalation policies<br/>- Incident tracking]
    end
    
    UserSvc_Mon --> AppInsights_Mon
    RestSvc_Mon --> AppInsights_Mon
    ResSvc_Mon --> AppInsights_Mon
    Workers_Mon --> AppInsights_Mon
    
    UserSvc_Mon --> Serilog
    RestSvc_Mon --> Serilog
    ResSvc_Mon --> Serilog
    
    AppInsights_Mon --> LogAnalytics_Mon
    Serilog --> LogAnalytics_Mon
    
    LogAnalytics_Mon --> AzureMonitor
    AzureMonitor --> Alerts
    
    LogAnalytics_Mon --> Grafana
    AzureMonitor --> Grafana
    
    Grafana --> PowerBI
    
    Alerts --> PagerDuty
    
    style Applications fill:#e3f2fd
    style Telemetry fill:#fff3e0
    style Logging fill:#e8f5e9
    style Monitoring fill:#f3e5f5
    style Dashboards fill:#fff9c4
    style Incident fill:#ffebee
```

### Key Performance Indicators (KPIs)

```mermaid
graph TB
    subgraph PerformanceKPIs["Performance KPIs"]
        ResponseTime[API Response Time<br/>Target: < 500ms (p95)<br/>Critical: > 1000ms]
        
        Availability[Service Availability<br/>Target: 99.9% uptime<br/>Monthly downtime: < 43 minutes]
        
        Throughput[Request Throughput<br/>Target: 10,000 req/min<br/>Peak capacity: 50,000 req/min]
    end
    
    subgraph ReliabilityKPIs["Reliability KPIs"]
        ErrorRate[Error Rate<br/>Target: < 0.1%<br/>Critical: > 1%]
        
        DatabasePerf[Database Performance<br/>Target: Query < 100ms (p95)<br/>Connection pool: 80% utilization]
        
        CacheHitRate[Cache Hit Rate<br/>Target: > 80%<br/>Warning: < 70%]
    end
    
    subgraph BusinessKPIs["Business KPIs"]
        BookingSuccess[Booking Success Rate<br/>Target: > 95%<br/>Includes: No double-bookings]
        
        NotificationDelivery[Notification Delivery<br/>Email: > 98%<br/>SMS: > 95%]
        
        SearchPerformance[Search Performance<br/>Target: < 300ms<br/>Zero-result rate: < 5%]
    end
    
    style PerformanceKPIs fill:#e3f2fd
    style ReliabilityKPIs fill:#fff3e0
    style BusinessKPIs fill:#e8f5e9
```

---

## Disaster Recovery & Business Continuity

### DR Strategy

```mermaid
graph TB
    subgraph Primary["Primary Region (East US)"]
        PrimaryServices[Active Services<br/>Full Production Load]
        PrimaryDB[(Primary Database<br/>Read/Write)]
        PrimaryCache[Redis Primary]
    end
    
    subgraph Secondary["Secondary Region (West US)"]
        SecondaryServices[Standby Services<br/>Warm Standby (Scaled to 20%)]
        SecondaryDB[(Secondary Database<br/>Read-Only Replica<br/>Async Replication)]
        SecondaryCache[Redis Secondary]
    end
    
    subgraph DR_Process["DR Activation Process"]
        Detection[Failure Detection<br/>- Health check failure<br/>- Manual trigger]
        
        Failover[Automated Failover<br/>1. DNS update (Traffic Manager)<br/>2. Promote secondary DB to primary<br/>3. Scale up secondary services<br/>RTO: 15 minutes]
        
        Verification[Verification<br/>- Health checks<br/>- Smoke tests<br/>- Data consistency check]
    end
    
    subgraph Backup["Backup Strategy"]
        SQLBackup[SQL Backup<br/>- Full: Daily at 2 AM UTC<br/>- Differential: Every 6 hours<br/>- Transaction log: Every 15 min<br/>Retention: 30 days<br/>RPO: 15 minutes]
        
        BlobBackup[Blob Storage Backup<br/>- Snapshots: Daily<br/>- Geo-redundant: 3 copies<br/>Retention: 30 days]
    end
    
    PrimaryServices -->|Real-time Replication| SecondaryServices
    PrimaryDB -->|Async Replication| SecondaryDB
    PrimaryCache -->|Geo-replication| SecondaryCache
    
    PrimaryServices -.->|Failure| Detection
    Detection --> Failover
    Failover --> SecondaryServices
    Failover --> SecondaryDB
    Failover --> Verification
    
    PrimaryDB -.->|Backup| SQLBackup
    PrimaryServices -.->|Backup| BlobBackup
    
    style Primary fill:#e8f5e9
    style Secondary fill:#fff3e0
    style DR_Process fill:#ffebee
    style Backup fill:#e3f2fd
```

### Recovery Objectives

| Component | RTO (Recovery Time Objective) | RPO (Recovery Point Objective) | Strategy |
|-----------|-------------------------------|--------------------------------|----------|
| **Web Application** | 5 minutes | 0 (stateless) | Azure Front Door automatic failover |
| **API Gateway** | 5 minutes | 0 (configuration in Git) | Multi-region APIM |
| **Microservices** | 15 minutes | 0 (stateless) | Scale up secondary region |
| **SQL Database** | 15 minutes | 15 minutes | Geo-replication + Transaction log backup |
| **Redis Cache** | 5 minutes | 0 (cache rebuild) | Geo-replication |
| **Elasticsearch** | 30 minutes | 1 hour | Snapshot restore |
| **Blob Storage** | 0 (automatic) | 0 | Geo-redundant storage (GRS) |

### Disaster Recovery Testing

```mermaid
gantt
    title DR Testing Schedule
    dateFormat YYYY-MM-DD
    
    section Quarterly DR Drills
    Full DR Failover Test         :milestone, q1, 2026-03-15, 0d
    Database Failover Test         :done, 2026-03-15, 4h
    Service Failover Test          :done, 2026-03-15, 2h
    Post-DR Validation            :done, 2026-03-15, 2h
    
    section Monthly DR Activities
    Backup Restoration Test        :milestone, m1, 2026-02-15, 0d
    Backup Restoration Test        :milestone, m2, 2026-03-15, 0d
    Backup Restoration Test        :milestone, m3, 2026-04-15, 0d
    
    section Weekly Activities
    Health Check Validation        :crit, 2026-02-01, 52w
    Monitoring Alert Testing       :active, 2026-02-01, 52w
```

---

## Architecture Decision Records (ADRs)

### ADR-001: Microservices Architecture

**Status:** Accepted  
**Date:** 2026-02-01  
**Context:** Need to scale different parts of the system independently  
**Decision:** Adopt microservices architecture with separate databases per service  
**Consequences:**
- ? Independent scaling and deployment
- ? Technology flexibility per service
- ? Increased operational complexity
- ? Distributed transaction challenges

### ADR-002: Azure as Cloud Provider

**Status:** Accepted  
**Date:** 2026-02-01  
**Context:** Need reliable, scalable cloud infrastructure  
**Decision:** Use Microsoft Azure as primary cloud provider  
**Consequences:**
- ? Enterprise-grade SLA (99.9% for Container Apps)
- ? Strong PaaS offerings (App Service, SQL, Redis)
- ? Integrated monitoring (Application Insights)
- ? Vendor lock-in to some extent
- ? Learning curve for team

### ADR-003: SQL Server for Primary Storage

**Status:** Accepted  
**Date:** 2026-02-01  
**Context:** Need ACID compliance for reservations (no double-bookings)  
**Decision:** Use Azure SQL Server with Always On availability  
**Consequences:**
- ? Strong consistency guarantees
- ? Row-level locking prevents double-bookings
- ? Temporal tables for audit trail
- ? Built-in geo-replication
- ? Higher cost than NoSQL alternatives

### ADR-004: Redis for Caching

**Status:** Accepted  
**Date:** 2026-02-01  
**Context:** Need to reduce database load and improve response times  
**Decision:** Use Azure Cache for Redis (Premium tier)  
**Consequences:**
- ? Sub-millisecond response times
- ? Reduces database load by 80%+
- ? Geo-replication support
- ? Cache invalidation complexity

### ADR-005: Elasticsearch for Search

**Status:** Accepted  
**Date:** 2026-02-01  
**Context:** Need fast, flexible search with geolocation support  
**Decision:** Use Elasticsearch for restaurant search  
**Consequences:**
- ? Sub-300ms search performance
- ? Full-text search with synonyms
- ? Geo-distance queries
- ? Eventually consistent (acceptable for search)
- ? Requires separate cluster management

---

## Capacity Planning

### Infrastructure Sizing (Phase 1 MVP)

| Resource | Specification | Cost/Month | Justification |
|----------|--------------|------------|---------------|
| **Azure Container Apps** | 4 vCPU, 8 GB RAM per service, auto-scale 2-10 instances | $1,200 | Handles 10,000 concurrent users |
| **Azure SQL Database** | Business Critical, 8 vCores, 32 GB RAM | $3,500 | ACID compliance, high availability |
| **Redis Cache** | Premium P1, 6 GB | $400 | 80% cache hit rate target |
| **Elasticsearch** | 3-node cluster, Standard_D4s_v3 VMs | $800 | Search performance < 300ms |
| **Blob Storage** | Hot tier, 500 GB | $100 | Restaurant images |
| **Application Gateway** | WAF_v2, 2 instances | $250 | SSL termination, load balancing |
| **Azure Front Door** | Premium tier | $500 | Global CDN, DDoS protection |
| **Monitoring** | Application Insights, Log Analytics | $300 | Observability |
| **Backup** | Azure Backup | $150 | DR compliance |
| **Total** | | **$7,200/month** | Phase 1 MVP capacity |

### Growth Projections

```mermaid
graph LR
    subgraph Phase1["Phase 1: MVP (Months 1-12)"]
        P1Users[2,000 users<br/>10 restaurants<br/>1,000 reservations/month]
        P1Cost[$7,200/month]
    end
    
    subgraph Phase2["Phase 2: Beta (Months 13-18)"]
        P2Users[10,000 users<br/>100 restaurants<br/>10,000 reservations/month]
        P2Cost[$12,000/month<br/>+67% scaling]
    end
    
    subgraph Phase3["Phase 3: Launch (Months 19-24)"]
        P3Users[50,000 users<br/>500 restaurants<br/>50,000 reservations/month]
        P3Cost[$25,000/month<br/>+250% scaling]
    end
    
    subgraph Phase4["Phase 4: Growth (Year 2)"]
        P4Users[200,000 users<br/>2,000 restaurants<br/>200,000 reservations/month]
        P4Cost[$60,000/month<br/>+730% scaling]
    end
    
    P1Users --> P2Users --> P3Users --> P4Users
    P1Cost --> P2Cost --> P3Cost --> P4Cost
    
    style Phase1 fill:#e3f2fd
    style Phase2 fill:#fff3e0
    style Phase3 fill:#e8f5e9
    style Phase4 fill:#f3e5f5
```

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-08 | CTO + Lead Architect | Initial architecture document |

**Review Schedule:** Monthly architecture review  
**Approval:** CTO sign-off required for changes  
**Distribution:** Engineering team, Product team, Executive team

---

**End of Technical Architecture Document**
