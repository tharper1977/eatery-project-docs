# Code Repository Implementation Guides
## EateryBook Platform - Complete Setup Documentation

**Last Updated:** February 8, 2026  
**Owner:** CTO + Engineering Leads  
**Status:** Production Ready

---

## ?? Documentation Overview

This directory contains comprehensive guides for setting up all EateryBook platform code repositories. Follow these documents in order to establish the complete development infrastructure.

---

## ?? Setup Order

### Phase 1: Foundation (Week 1)

1. **[GitHub Setup Guide](./01-GitHub-Setup-Guide.md)** ? **START HERE**
   - Create GitHub organization
   - Set up repositories (10+ repos)
   - Configure teams and ownership
   - Establish branch protection
   - Configure code quality tools

2. **[.NET 10 Solution Guide](./02-DotNet-Solution-Guide.md)**
   - Backend microservice templates
   - PowerShell and Bash scripts
   - Project dependencies
   - Clean architecture structure

3. **[React Frontend Guide](./03-React-Frontend-Guide.md)**
   - Next.js + TypeScript setup
   - Feature-based architecture
   - Development tools
   - Testing configuration

4. **[Database Repository Guide](./04-Database-Repository-Guide.md)**
   - SQL Server DACPAC projects
   - Table definitions
   - Stored procedures
   - Migration scripts

---

## ?? Quick Start

### Complete Setup Flow

```mermaid
graph TB
    Start([Start Setup])
    
    subgraph Prerequisites["Prerequisites Check"]
        Tools["Install Required Tools<br/>? Git, .NET, Node.js, Docker"]
        Access["GitHub Admin Access"]
    end
    
    subgraph GitHub["1. GitHub Setup (2-3 hours)"]
        CreateOrg["Create Organization"]
        CreateRepos["Create 11 Repositories"]
        SetupTeams["Configure Teams"]
        BranchProtect["Enable Branch Protection"]
        CodeQuality["Configure Code Quality Tools"]
    end
    
    subgraph Backend["2. Backend Services (30 min each)"]
        UserSvc["Create User Service"]
        RestSvc["Create Restaurant Service"]
        ResSvc["Create Reservation Service"]
    end
    
    subgraph Frontend["3. Frontend App (30 min)"]
        WebApp["Create Next.js App"]
    end
    
    subgraph Database["4. Database Projects (1 hour)"]
        DBProjects["Create 3 DACPAC Projects"]
    end
    
    subgraph Verify["5. Verification"]
        Build["Build All Projects"]
        Test["Run Tests"]
        Docker["Test Docker Compose"]
    end
    
    Complete([Setup Complete!<br/>Ready for Development])
    
    Start --> Prerequisites
    Prerequisites --> Tools
    Tools --> Access
    Access --> GitHub
    
    GitHub --> CreateOrg
    CreateOrg --> CreateRepos
    CreateRepos --> SetupTeams
    SetupTeams --> BranchProtect
    BranchProtect --> CodeQuality
    
    CodeQuality --> Backend
    Backend --> UserSvc
    UserSvc --> RestSvc
    RestSvc --> ResSvc
    
    CodeQuality --> Frontend
    Frontend --> WebApp
    
    CodeQuality --> Database
    Database --> DBProjects
    
    ResSvc --> Verify
    WebApp --> Verify
    DBProjects --> Verify
    
    Verify --> Build
    Build --> Test
    Test --> Docker
    Docker --> Complete
    
    style Prerequisites fill:#e3f2fd
    style GitHub fill:#e8f5e9
    style Backend fill:#fff3e0
    style Frontend fill:#f3e5f5
    style Database fill:#e1f5fe
    style Verify fill:#fff9c4
    style Complete fill:#c8e6c9
```

### Prerequisites Checklist

```bash
# Check all required tools
? Git 2.40+
? .NET SDK 10.0+
? Node.js 20.x LTS
? Docker Desktop
? Azure CLI
? Visual Studio 2022 or Rider
? VS Code
? SQL Server Management Studio
? GitHub account with admin access
```

### Step-by-Step Setup

#### 1. GitHub Organization Setup (2-3 hours)

```bash
# Follow GitHub Setup Guide
cd Implementation/Code-Repository
# Read: 01-GitHub-Setup-Guide.md

# Create organization
# Create repositories
# Configure teams
# Set up CODEOWNERS
# Enable branch protection
```

**Result:** 10+ repositories created with proper security and ownership

---

#### 2. Backend Services Creation (30 min per service)

```bash
# Follow .NET 10 Solution Guide
# Read: 02-DotNet-Solution-Guide.md

# Create User Service
.\Create-EateryBookService.ps1 -DomainName User -SolutionName UserService -Port 5001

# Create Restaurant Service
.\Create-EateryBookService.ps1 -DomainName Restaurant -SolutionName RestaurantService -Port 5002

# Create Reservation Service
.\Create-EateryBookService.ps1 -DomainName Reservation -SolutionName ReservationService -Port 5003
```

**Result:** 3 microservices with clean architecture

---

#### 3. Frontend Application Creation (30 min)

```bash
# Follow React Frontend Guide
# Read: 03-React-Frontend-Guide.md

# Create frontend
.\Create-EateryBookFrontend.ps1

# Or on Linux/macOS
./create-eaterybook-frontend.sh eaterybook-web
```

**Result:** Next.js app with feature-based architecture

---

#### 4. Database Projects Creation (1 hour)

```bash
# Follow Database Repository Guide
# Read: 04-Database-Repository-Guide.md

# Create database repository
.\Create-EateryBookDatabase.ps1

# Add table definitions
# Build DACPAC files
# Deploy to SQL Server
```

**Result:** 3 database projects with schema definitions

---

## ?? Repository Structure Overview

After completing all setup guides, you'll have:

### Core Microservices (5 repos)
```
? eaterybook-user-service          - Authentication, profiles
? eaterybook-restaurant-service    - Restaurant management
? eaterybook-reservation-service   - Booking engine
? eaterybook-notification-worker   - Email/SMS delivery
? eaterybook-search-indexer-worker - Elasticsearch sync
```

### Frontend (1 repo)
```
? eaterybook-web                   - Next.js + React
```

### Data & Infrastructure (2 repos)
```
? eaterybook-database              - SQL Server DACPAC projects
? eaterybook-infrastructure        - Azure Bicep/Terraform
```

### Shared Libraries (2 repos)
```
? eaterybook-shared-contracts      - DTOs, interfaces, events
? eaterybook-common                - Utilities, helpers
```

### DevOps (1 repo)
```
? eaterybook-github-actions        - Reusable workflows
```

**Total:** 11 repositories

---

## ?? Architecture Patterns

### Microservices Communication Pattern

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Browser["Web Browser"]
        Mobile["Mobile App"]
    end
    
    subgraph Gateway["API Gateway Layer"]
        APIM["Azure API Management<br/>Rate Limiting, Auth, Routing"]
    end
    
    subgraph Services["Microservices Layer"]
        UserSvc["User Service<br/>Port 5001"]
        RestSvc["Restaurant Service<br/>Port 5002"]
        ResSvc["Reservation Service<br/>Port 5003"]
    end
    
    subgraph Data["Data Layer (Separate per Service)"]
        UserDB[(User DB<br/>SQL Server)]
        RestDB[(Restaurant DB<br/>SQL Server)]
        ResDB[(Reservation DB<br/>SQL Server)]
    end
    
    subgraph Shared["Shared Infrastructure"]
        Redis[(Redis Cache)]
        ServiceBus[Azure Service Bus]
        Elastic[(Elasticsearch)]
    end
    
    subgraph Workers["Background Workers"]
        NotifWorker["Notification Worker"]
        SearchWorker["Search Indexer"]
    end
    
    Browser --> APIM
    Mobile --> APIM
    
    APIM --> UserSvc
    APIM --> RestSvc
    APIM --> ResSvc
    
    UserSvc --> UserDB
    RestSvc --> RestDB
    ResSvc --> ResDB
    
    UserSvc --> Redis
    RestSvc --> Redis
    ResSvc --> Redis
    
    ResSvc -.->|REST API| UserSvc
    ResSvc -.->|REST API| RestSvc
    
    ResSvc --> ServiceBus
    RestSvc --> ServiceBus
    
    ServiceBus --> NotifWorker
    ServiceBus --> SearchWorker
    
    RestSvc --> Elastic
    SearchWorker --> Elastic
    
    style Client fill:#e3f2fd
    style Gateway fill:#fff3e0
    style Services fill:#e8f5e9
    style Data fill:#f3e5f5
    style Shared fill:#fff9c4
    style Workers fill:#fce4ec
```

All code repositories follow these principles:

### SOLID Principles

? **Single Responsibility Principle (SRP)**
- Each project has a single, well-defined purpose
- Domain layer contains only business logic
- Infrastructure layer handles external dependencies

? **Open/Closed Principle (OCP)**
- Use interfaces for all adapters
- Extend functionality without modifying existing code
- Dependency Injection for flexibility

? **Liskov Substitution Principle (LSP)**
- Interfaces are substitutable
- All implementations honor contracts

? **Interface Segregation Principle (ISP)**
- Small, focused interfaces
- Clients don't depend on unused methods

? **Dependency Inversion Principle (DIP)**
- High-level modules don't depend on low-level modules
- Both depend on abstractions (interfaces)
- Domain layer has zero dependencies

---

### Additional Principles

? **YAGNI (You Aren't Gonna Need It)**
- Implement only what's needed now
- Don't add features "just in case"
- Avoid premature optimization

? **DRY (Don't Repeat Yourself)**
- Shared code in common libraries
- Reusable GitHub Actions workflows
- Template-based project creation

? **KISS (Keep It Simple, Stupid)**
- Clear, simple code over clever solutions
- Straightforward naming conventions
- Minimal dependencies

---

## ?? Development Tools

### Required Tools by Role

**Backend Engineers:**
```
- Visual Studio 2022 or JetBrains Rider
- .NET SDK 10.0+
- SQL Server Management Studio
- Docker Desktop
- Git
- Azure CLI
```

**Frontend Engineers:**
```
- VS Code
- Node.js 20.x LTS
- npm or yarn
- Docker Desktop
- Git
- React DevTools (browser extension)
```

**Database Engineers:**
```
- SQL Server Management Studio
- Azure Data Studio
- SQL Server Data Tools (SSDT)
- Visual Studio 2022
- sqlpackage CLI
- Git
```

**DevOps Engineers:**
```
- Azure CLI
- Docker Desktop
- kubectl
- Terraform or Bicep
- Git
- GitHub CLI (gh)
```

---

## ?? Success Metrics

After completing all setup guides:

### Repository Metrics
- ? All 11 repositories created
- ? Teams configured with proper ownership
- ? CODEOWNERS files in place
- ? Branch protection enabled
- ? Code quality tools configured

### Code Quality Metrics
- ? All solutions build successfully
- ? Unit tests passing
- ? Code coverage > 80%
- ? No critical security vulnerabilities
- ? EditorConfig enforced

### Team Readiness
- ? All engineers onboarded
- ? Development environments set up
- ? First PR created and merged
- ? CI/CD pipelines running
- ? Documentation complete

---

## ?? Next Steps After Setup

### 1. Domain Implementation (Weeks 2-4)

**User Service:**
- Implement Domain entities (User, UserProfile)
- Create Application orchestrators
- Build Service adapters
- Configure Infrastructure adapters
- Add API controllers

**Restaurant Service:**
- Implement Domain entities (Restaurant, Table)
- Integrate Google Maps API
- Configure Azure Blob Storage
- Add search functionality

**Reservation Service:**
- Implement Domain entities (Reservation)
- Build availability engine
- Add double-booking prevention
- Configure notifications

---

### 2. Testing Implementation (Ongoing)

```bash
# Unit tests
dotnet test --filter Category=Unit

# Integration tests
dotnet test --filter Category=Integration

# E2E tests
npm run test:e2e
```

---

### 3. CI/CD Configuration (Week 5)

- Configure GitHub Actions workflows
- Set up Azure Container Registry
- Deploy to Azure Container Apps
- Configure monitoring and alerting

---

## ?? Related Documentation

### Architecture Documents
- [Architecture Summary](/Architecture/Architecture-Summary.md)
- [Technical Architecture](/Architecture/Technical-Architecture.md)
- [Technical Process Flows](/Architecture/Technical-Process-Flows.md)
- [Repository Management Guide](/Architecture/Repository-Management-Guide.md)

### Planning Documents
- [Project Overview](/Documents/Project-Overview.md)
- [Work Breakdown Structure](/Planning/Work-Breakdown-Structure.md)
- [Phase 1 Technical Work](/Planning/Phase-1-MVP-Development/Phase-1-Technical-Work.md)

### Domain Documents
- [User Management](/Planning/Domain-User-Management.md)
- [Restaurant Management](/Planning/Domain-Restaurant-Management.md)
- [Reservation Management](/Planning/Domain-Reservation-Management.md)

---

## ?? Troubleshooting

### Common Issues

**Issue:** Script execution fails on Windows  
**Solution:** Run PowerShell as Administrator: `Set-ExecutionPolicy RemoteSigned`

**Issue:** .NET SDK not found  
**Solution:** Install .NET 10 SDK from https://dotnet.microsoft.com/download

**Issue:** Docker containers not starting  
**Solution:** Ensure Docker Desktop is running and has sufficient resources

**Issue:** GitHub API rate limiting  
**Solution:** Authenticate with GitHub CLI: `gh auth login`

**Issue:** DACPAC build failing  
**Solution:** Install SQL Server Data Tools in Visual Studio 2022

---

## ?? Support

### Getting Help

- **Slack:** `#engineering`, `#backend`, `#frontend`, `#devops`, `#database`
- **GitHub:** Create issue in relevant repository
- **Documentation:** Search Implementation guides first
- **Office Hours:** See Implementation/README.md for schedule

### Reporting Issues

1. Check troubleshooting section first
2. Search existing GitHub issues
3. Create new issue with:
   - Clear description
   - Steps to reproduce
   - Expected vs. actual behavior
   - Environment details (OS, versions)

---

## ?? Contributing

### Updating These Guides

If you find issues or improvements:

1. Create feature branch: `git checkout -b docs/improve-setup-guide`
2. Update documentation
3. Test instructions on clean environment
4. Create PR with description of changes
5. Request review from @lead-engineer

---

## ? Completion Checklist

Use this checklist to track your progress:

```
Phase 1: Foundation
[ ] GitHub organization created
[ ] All 11 repositories created
[ ] Teams configured
[ ] CODEOWNERS files added
[ ] Branch protection enabled

Phase 2: Backend Services
[ ] User Service created and building
[ ] Restaurant Service created and building
[ ] Reservation Service created and building
[ ] Notification Worker created
[ ] Search Indexer Worker created

Phase 3: Frontend
[ ] Next.js app created
[ ] Feature structure in place
[ ] Dependencies installed
[ ] Linting configured

Phase 4: Database
[ ] Database repository created
[ ] User database project created
[ ] Restaurant database project created
[ ] Reservation database project created
[ ] DACPAC files build successfully

Phase 5: Deployment
[ ] Docker Compose files created
[ ] Local development environment working
[ ] CI/CD pipelines configured
[ ] Azure resources provisioned

Phase 6: Team Readiness
[ ] All engineers onboarded
[ ] Documentation reviewed
[ ] First code committed
[ ] First PR merged
[ ] Team productivity metrics positive
```

---

**Last Updated:** February 8, 2026  
**Next Review:** March 8, 2026  
**Document Owner:** CTO + Engineering Leads

---

**End of Code Repository Implementation Guides**
