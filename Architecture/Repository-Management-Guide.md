# EateryBook Platform - Repository Management Guide
## GitHub Organization & Multi-Repository Strategy

**Version:** 1.0  
**Last Updated:** February 8, 2026  
**Status:** Active Development  
**Owner:** CTO + DevOps Lead

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Repository Structure](#repository-structure)
3. [Branching Strategy](#branching-strategy)
4. [CODEOWNERS](#codeowners)
5. [CI/CD Workflows](#cicd-workflows)
6. [Cross-Repository Coordination](#cross-repository-coordination)
7. [Dependency Management](#dependency-management)
8. [Documentation Standards](#documentation-standards)

---

## Repository Overview

### Current State

**GitHub Organization:** `tharper1977-poc-er`

**Active Repositories (4):**
```
? eatery-reservations-user-api    - User Service (correct)
? eatery-reservations-api         - Combined (needs splitting)
? eatery-reservations-db          - Database projects (needs splitting)
? eatery-reservations-web         - Frontend (correct)
```

### Target State

**Recommended Structure (10+ repositories):**

#### Core Microservices
```
1. eaterybook-user-service          - User authentication, profiles, preferences
2. eaterybook-restaurant-service    - Restaurant profiles, tables, operating hours
3. eaterybook-reservation-service   - Bookings, availability, business rules
4. eaterybook-notification-worker   - Email/SMS delivery (background service)
5. eaterybook-search-indexer-worker - Elasticsearch synchronization
```

#### Frontend
```
6. eaterybook-web                   - Next.js + React frontend
7. eaterybook-mobile (Future)       - React Native mobile apps
```

#### Data & Infrastructure
```
8. eaterybook-database              - 3 SQL Server DACPAC projects
9. eaterybook-infrastructure        - Azure Bicep/Terraform IaC
```

#### Shared Libraries
```
10. eaterybook-shared-contracts     - Shared DTOs, interfaces, events
11. eaterybook-common               - Shared utilities, adapters, helpers
```

#### DevOps
```
12. eaterybook-github-actions       - Reusable GitHub Actions workflows
13. eaterybook-docs                 - Architecture, runbooks, decision logs
```

---

## Repository Structure

### Microservice Repository Template

Each microservice follows this structure:

```
eaterybook-{domain}-service/
?
??? src/
?   ??? EateryBook.{Domain}.Domain/              # Pure business logic (no dependencies)
?   ?   ??? Entities/                            # Business entities
?   ?   ??? ValueObjects/                        # Value objects
?   ?   ??? Rules/                               # Business rules, validation
?   ?
?   ??? EateryBook.{Domain}.Application/         # Orchestrator layer
?   ?   ??? Interfaces/                          # Service contracts
?   ?   ??? Orchestrators/                       # Coordination logic
?   ?   ??? Validators/                          # Infrastructure validations
?   ?
?   ??? EateryBook.{Domain}.Services/            # Service adapters (business logic)
?   ?   ??? DTOs/                                # Service-specific DTOs
?   ?   ??? DependencyInjection.cs               # IoC registration
?   ?
?   ??? EateryBook.{Domain}.Infrastructure/      # Infrastructure adapters
?   ?   ??? Persistence/                         # Database access
?   ?   ??? Messaging/                           # Azure Service Bus
?   ?   ??? Caching/                             # Redis
?   ?   ??? DTOs/                                # Infrastructure DTOs
?   ?   ??? DependencyInjection.cs               # IoC registration
?   ?
?   ??? EateryBook.{Domain}.Api/                 # API + Startup layer
?       ??? Program.cs                           # Entry point + DI wiring
?       ??? Controllers/                         # HTTP endpoints
?       ??? Middleware/                          # Pre/post processing
?       ??? Workers/                             # Background initialization
?
??? tests/
?   ??? EateryBook.{Domain}.UnitTests/
?   ??? EateryBook.{Domain}.IntegrationTests/
?   ??? EateryBook.{Domain}.E2ETests/
?
??? .github/
?   ??? CODEOWNERS                               # Team ownership
?   ??? pull_request_template.md
?   ??? ISSUE_TEMPLATE/
?   ??? workflows/
?       ??? ci-build.yml                         # Build + test on PR
?       ??? cd-deploy-dev.yml                    # Deploy to dev
?       ??? cd-deploy-staging.yml                # Deploy to staging
?       ??? cd-deploy-prod.yml                   # Deploy to production
?
??? docs/
?   ??? architecture.md                          # Service architecture
?   ??? api.md                                   # API documentation
?   ??? deployment.md                            # Deployment guide
?
??? Dockerfile
??? .dockerignore
??? README.md
??? CONTRIBUTING.md
??? CHANGELOG.md
??? LICENSE.md
```

### Database Repository Structure

```
eaterybook-database/
?
??? EateryBook.UserDatabase/                     # User domain database
?   ??? Tables/
?   ?   ??? Users.sql
?   ?   ??? UserProfiles.sql
?   ?   ??? UserPreferences.sql
?   ??? StoredProcedures/
?   ??? Views/
?   ??? Functions/
?   ??? EateryBook.UserDatabase.sqlproj
?
??? EateryBook.RestaurantDatabase/               # Restaurant domain database
?   ??? Tables/
?   ?   ??? Restaurants.sql
?   ?   ??? Tables.sql
?   ?   ??? OperatingHours.sql
?   ?   ??? RestaurantCuisines.sql
?   ??? StoredProcedures/
?   ??? Views/
?   ??? Functions/
?   ??? EateryBook.RestaurantDatabase.sqlproj
?
??? EateryBook.ReservationDatabase/              # Reservation domain database
?   ??? Tables/
?   ?   ??? Reservations.sql
?   ?   ??? ReservationHistory.sql
?   ?   ??? NotificationSchedule.sql
?   ??? StoredProcedures/
?   ?   ??? usp_GetAvailableTimeSlots.sql
?   ??? Views/
?   ??? Functions/
?   ??? EateryBook.ReservationDatabase.sqlproj
?
??? Migrations/
?   ??? Scripts/
?   ?   ??? 001_CreateUserTables.sql
?   ?   ??? 002_CreateRestaurantTables.sql
?   ?   ??? 003_CreateReservationTables.sql
?   ?   ??? ...
?   ??? README.md
?
??? .github/workflows/
?   ??? deploy-database.yml
?
??? README.md
```

---

## Branching Strategy

### Branch Model

```
main          ? Production-ready code (protected)
develop       ? Integration branch (optional)
feature/*     ? Feature branches (e.g., feature/user-registration)
bugfix/*      ? Bug fixes
hotfix/*      ? Production hotfixes
release/*     ? Release preparation
```

### Branch Protection Rules

**main branch:**
- ? Require pull request reviews (2 approvals minimum)
- ? Require status checks to pass (CI build + tests)
- ? Require conversation resolution
- ? Require linear history (no merge commits)
- ? Restrict who can push (only release managers)
- ? Include administrators (even admins need PRs)

**develop branch (if used):**
- ? Require pull request reviews (1 approval minimum)
- ? Require status checks to pass

### Commit Message Convention

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Build process or auxiliary tool changes
- `ci`: CI/CD changes

**Examples:**
```
feat(user): add OAuth Google login

- Implement Google OAuth 2.0 flow
- Add provider mapping to database
- Update user registration flow

Closes #42
```

```
fix(reservation): prevent double-booking race condition

- Add row-level locking with UPDLOCK hint
- Increase transaction isolation to Serializable
- Add integration test for concurrent bookings

Fixes #89
```

---

## CODEOWNERS

### User Service Example

```
# .github/CODEOWNERS

# Default owners for everything in the repo
* @backend-team @be-user-team

# Domain layer requires architect approval
/src/EateryBook.UserServices.Domain/ @backend-team @architect

# Application orchestrator requires lead engineer approval
/src/EateryBook.UserServices.Application/ @backend-team @lead-engineer

# Service adapters owned by user team
/src/EateryBook.UserServices.Services/ @backend-team @be-user-team

# Infrastructure adapters owned by user team
/src/EateryBook.UserServices.Infrastructure/ @backend-team @be-user-team

# API layer requires user team approval
/src/EateryBook.UserServices.Api/ @backend-team @be-user-team

# CI/CD workflows require DevOps approval
/.github/workflows/ @devops-team @be-user-team

# Tests owned by QA + team
/tests/ @backend-team @be-user-team @qa-team

# Documentation requires technical writer review
/docs/ @backend-team @technical-writer
```

### Restaurant Service Example

```
# .github/CODEOWNERS

* @backend-team @be-restaurant-team

/src/EateryBook.RestaurantServices.Domain/ @backend-team @architect
/src/EateryBook.RestaurantServices.Application/ @backend-team @lead-engineer
/src/EateryBook.RestaurantServices.Services/ @backend-team @be-restaurant-team
/src/EateryBook.RestaurantServices.Infrastructure/ @backend-team @be-restaurant-team
/src/EateryBook.RestaurantServices.Api/ @backend-team @be-restaurant-team
/.github/workflows/ @devops-team @be-restaurant-team
/tests/ @backend-team @be-restaurant-team @qa-team
/docs/ @backend-team @technical-writer
```

### Reservation Service Example

```
# .github/CODEOWNERS

* @backend-team @be-reservation-team

/src/EateryBook.ReservationServices.Domain/ @backend-team @architect
/src/EateryBook.ReservationServices.Application/ @backend-team @lead-engineer
/src/EateryBook.ReservationServices.Services/ @backend-team @be-reservation-team
/src/EateryBook.ReservationServices.Infrastructure/ @backend-team @be-reservation-team
/src/EateryBook.ReservationServices.Api/ @backend-team @be-reservation-team
/.github/workflows/ @devops-team @be-reservation-team
/tests/ @backend-team @be-reservation-team @qa-team
/docs/ @backend-team @technical-writer
```

### Frontend Repository

```
# .github/CODEOWNERS

* @frontend-team

/src/features/authentication/ @frontend-team @be-user-team
/src/features/restaurants/ @frontend-team @be-restaurant-team
/src/features/reservations/ @frontend-team @be-reservation-team
/src/shared/ @frontend-team @architect
/.github/workflows/ @devops-team @frontend-team
/tests/ @frontend-team @qa-team
/docs/ @frontend-team @technical-writer
```

---

## CI/CD Workflows

### Pull Request Validation Workflow

```yaml
# .github/workflows/pr-validation.yml
name: PR Validation

on:
  pull_request:
    branches: [main, develop]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup .NET
        uses: actions/setup-dotnet@v3
        with:
          dotnet-version: '10.0.x'
      
      - name: Restore dependencies
        run: dotnet restore
      
      - name: Build
        run: dotnet build --no-restore --configuration Release
      
      - name: Run unit tests
        run: dotnet test --no-build --configuration Release --filter Category=Unit --logger "trx;LogFileName=test-results.trx"
      
      - name: Run integration tests
        run: dotnet test --no-build --configuration Release --filter Category=Integration --logger "trx;LogFileName=integration-results.trx"
      
      - name: Publish test results
        uses: dorny/test-reporter@v1
        if: always()
        with:
          name: Test Results
          path: '**/test-results.trx'
          reporter: dotnet-trx
      
      - name: Code coverage
        run: dotnet test --no-build --configuration Release --collect:"XPlat Code Coverage" --results-directory ./coverage
      
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          directory: ./coverage
  
  code-quality:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Run SonarCloud scan
        uses: sonarsource/sonarcloud-github-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
  
  security-scan:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Upload Trivy results to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
  
  docker-build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: docker build -t eaterybook-user-service:${{ github.sha }} .
      
      - name: Run container structure tests
        uses: plexsystems/container-structure-test-action@v0.3.0
        with:
          image: eaterybook-user-service:${{ github.sha }}
          config: tests/container-structure-test.yaml
```

### Deployment Workflow (Production)

```yaml
# .github/workflows/cd-deploy-prod.yml
name: Deploy to Production

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'Version to deploy'
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production  # Requires manual approval
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Azure Login
        uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      
      - name: Pull image from ACR
        run: |
          az acr login --name eaterybook
          docker pull eaterybook.azurecr.io/user-service:${{ inputs.version }}
      
      - name: Deploy to Azure Container Apps
        run: |
          az containerapp update \
            --name user-service \
            --resource-group eaterybook-prod-rg \
            --image eaterybook.azurecr.io/user-service:${{ inputs.version }} \
            --revision-suffix ${{ github.run_number }}
      
      - name: Run smoke tests
        run: |
          curl -f https://api.eaterybook.com/health || exit 1
      
      - name: Notify Slack
        uses: slackapi/slack-github-action@v1
        with:
          channel-id: 'deployments'
          slack-message: |
            Deployed User Service v${{ inputs.version }} to Production
            Status: ${{ job.status }}
        env:
          SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
```

---

## Cross-Repository Coordination

### GitHub Projects (Organization-Level)

**Project Boards:**
1. **Sprint Board** - Current sprint work across all repos
2. **Epic Tracker** - Cross-repository epics and initiatives
3. **Bug Backlog** - All bugs prioritized
4. **Tech Debt** - Technical improvements needed

**Labels for Cross-Repo Coordination:**
- `cross-repo` - Affects multiple repositories
- `breaking-change` - API contract change
- `needs-coordination` - Requires timing with other teams
- `blocks` - Blocking other work
- `blocked` - Blocked by other work

### Linking Issues Across Repositories

```markdown
# In eaterybook-user-service issue:
This change requires updates to:
- Restaurant Service: tharper1977-poc-er/eaterybook-restaurant-service#45
- Frontend: tharper1977-poc-er/eaterybook-web#102
- Shared Contracts: tharper1977-poc-er/eaterybook-shared-contracts#12

**Deployment Order:**
1. Shared Contracts v1.2.0
2. User Service v2.1.0
3. Restaurant Service v1.8.0
4. Frontend v3.4.0
```

### Milestones

**Synchronized Milestones:**
- `v1.0 MVP Launch` (across all repos)
- `Sprint 12` (current sprint)
- `Q2 2026 Release` (quarterly release)

---

## Dependency Management

### Shared Libraries as NuGet Packages

**eaterybook-shared-contracts** publishes to GitHub Packages:

```xml
<!-- In User Service .csproj -->
<PackageReference Include="EateryBook.Shared.Contracts" Version="1.2.3" />
```

**Versioning Strategy:**
- **Major** (1.x.x): Breaking changes to contracts
- **Minor** (x.1.x): New features, backwards compatible
- **Patch** (x.x.1): Bug fixes only

**Publishing Workflow:**

```yaml
# .github/workflows/publish-nuget.yml
name: Publish NuGet Package

on:
  push:
    tags:
      - 'v*'

jobs:
  publish:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup .NET
        uses: actions/setup-dotnet@v3
      
      - name: Pack
        run: dotnet pack --configuration Release
      
      - name: Publish to GitHub Packages
        run: dotnet nuget push "bin/Release/*.nupkg" \
          --source https://nuget.pkg.github.com/tharper1977-poc-er/index.json \
          --api-key ${{ secrets.GITHUB_TOKEN }}
```

### Dependabot Configuration

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "nuget"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
    open-pull-requests-limit: 10
    reviewers:
      - "backend-team"
    labels:
      - "dependencies"
      - "automated"
    
  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"
    
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
```

---

## Documentation Standards

### Repository README Template

```markdown
# EateryBook {Service Name}

Brief description of what this service does.

## Quick Start

\`\`\`bash
# Prerequisites
- .NET 10 SDK
- Docker Desktop
- Azure CLI

# Clone
git clone https://github.com/tharper1977-poc-er/eaterybook-{service}-service
cd eaterybook-{service}-service

# Run locally
dotnet restore
dotnet run --project src/EateryBook.{Service}.Api

# Run with Docker
docker-compose up
\`\`\`

## Architecture

Link to: `docs/architecture.md`

## API Documentation

Link to: `docs/api.md` or Swagger UI: `https://localhost:5001/swagger`

## Contributing

See: `CONTRIBUTING.md`

## Team

**Owner:** @{team-name}  
**Tech Lead:** @{lead-name}  
**Engineers:** @{eng1}, @{eng2}, @{eng3}

## Links

- [Architecture Docs](https://github.com/tharper1977-poc-er/eaterybook-docs)
- [Sprint Board](https://github.com/orgs/tharper1977-poc-er/projects/1)
- [Deployment Guide](docs/deployment.md)
```

### CONTRIBUTING.md Template

```markdown
# Contributing to EateryBook {Service}

## Development Setup

1. Install prerequisites
2. Clone repository
3. Run setup script: `./scripts/setup.sh`
4. Verify: `dotnet test`

## Making Changes

1. Create feature branch: `git checkout -b feature/my-feature`
2. Make changes following [coding standards](https://github.com/tharper1977-poc-er/eaterybook-docs/blob/main/coding-standards.md)
3. Write tests (minimum 80% coverage)
4. Commit with conventional commits
5. Push and create PR

## Pull Request Process

1. Ensure all tests pass
2. Update documentation
3. Request review from 2 team members
4. Address feedback
5. Squash commits before merge

## Code Style

- Follow [C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- Use EditorConfig (`.editorconfig` in repo)
- Run `dotnet format` before committing

## Questions?

Slack: `#engineering` or `#{team-name}`
```

---

## Migration Plan

### Phase 1: Repository Restructuring (Week 1-2)

**Goal:** Split `eatery-reservations-api` into separate services

1. **Create new repositories:**
   ```bash
   # Create Restaurant Service
   gh repo create tharper1977-poc-er/eaterybook-restaurant-service --public
   
   # Create Reservation Service
   gh repo create tharper1977-poc-er/eaterybook-reservation-service --public
   ```

2. **Extract code:**
   - Copy Restaurant domain code to `eaterybook-restaurant-service`
   - Copy Reservation domain code to `eaterybook-reservation-service`
   - Keep User service in `eatery-reservations-user-api` (rename later)

3. **Update CI/CD:**
   - Add GitHub Actions workflows to new repos
   - Configure Azure Container Apps for new services

4. **Deploy in parallel:**
   - Deploy both old and new services
   - Route traffic gradually (10% ? 50% ? 100%)

### Phase 2: Database Separation (Week 3)

1. **Split database project:**
   - Create 3 separate DACPAC projects in `eaterybook-database`
   - Deploy to separate logical databases

2. **Update connection strings:**
   - Each service connects to its own database

3. **Migrate data:**
   - Copy data from combined DB to separate DBs
   - Verify data integrity

### Phase 3: Cleanup (Week 4)

1. **Deprecate old repository:**
   - Archive `eatery-reservations-api`
   - Update all documentation
   - Update redirect URLs in API Gateway

2. **Rename repositories:**
   - `eatery-reservations-user-api` ? `eaterybook-user-service`
   - `eatery-reservations-web` ? `eaterybook-web`
   - `eatery-reservations-db` ? `eaterybook-database`

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-08 | CTO + DevOps Lead | Initial repository management guide |

**Review Schedule:** Monthly  
**Approval:** CTO sign-off required for structural changes  
**Distribution:** All engineering teams

---

**End of Repository Management Guide**
