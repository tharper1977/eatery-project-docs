# GitHub Repository Setup Guide
## EateryBook Platform - Complete GitHub Configuration

**Version:** 1.0  
**Last Updated:** February 8, 2026  
**Owner:** CTO + DevOps Lead  
**Audience:** DevOps Engineers, Engineering Leads

---

## ?? Table of Contents

1. [Prerequisites](#prerequisites)
2. [GitHub Organization Setup](#github-organization-setup)
3. [Repository Creation](#repository-creation)
4. [Team Structure](#team-structure)
5. [Repository Ownership](#repository-ownership)
6. [Branch Protection Rules](#branch-protection-rules)
7. [Code Quality Tools](#code-quality-tools)
8. [Secrets Management](#secrets-management)
9. [CI/CD Workflows](#cicd-workflows)
10. [Verification Checklist](#verification-checklist)

---

## Prerequisites

### Required Tools

- **GitHub Account:** Organization owner or admin access
- **GitHub CLI:** `gh` command-line tool (optional but recommended)
- **Git:** Version 2.40+ installed locally
- **Azure CLI:** For Azure integration

### Required Permissions

- GitHub Organization owner or admin
- Azure subscription contributor access
- Ability to create GitHub Personal Access Tokens (PAT)

---

## GitHub Organization Setup

### Organization Structure

```mermaid
graph TB
    subgraph Org["GitHub Organization: eaterybook-platform"]
        
        subgraph Settings["Organization Settings"]
            Security["Security Settings<br/>2FA Required"]
            Billing["Billing & Plans<br/>Team Plan"]
            Members["Member Privileges<br/>Base: Read"]
        end
        
        subgraph Repos["Repositories (11 total)"]
            CoreRepos["Core Microservices<br/>(5 repos)"]
            WebRepo["Frontend<br/>(1 repo)"]
            DataRepos["Data & Infrastructure<br/>(2 repos)"]
            SharedRepos["Shared Libraries<br/>(2 repos)"]
            DevOpsRepo["DevOps<br/>(1 repo)"]
        end
        
        subgraph Teams["Teams Hierarchy"]
            Engineering["engineering<br/>(Parent Team)"]
            Backend["backend-team"]
            BackendUser["backend-user-team"]
            BackendRest["backend-restaurant-team"]
            BackendRes["backend-reservation-team"]
            Frontend["frontend-team"]
            Database["database-team"]
            DevOps["devops-team"]
        end
        
        subgraph Access["Access Control"]
            CODEOWNERS["CODEOWNERS Files"]
            BranchProtect["Branch Protection Rules"]
            Secrets["Organization Secrets"]
        end
    end
    
    Security --> Members
    Members --> Teams
    
    Teams --> Engineering
    Engineering --> Backend
    Engineering --> Frontend
    Engineering --> Database
    Engineering --> DevOps
    
    Backend --> BackendUser
    Backend --> BackendRest
    Backend --> BackendRes
    
    BackendUser -.->|Owns| CoreRepos
    BackendRest -.->|Owns| CoreRepos
    BackendRes -.->|Owns| CoreRepos
    Frontend -.->|Owns| WebRepo
    Database -.->|Owns| DataRepos
    DevOps -.->|Owns| DevOpsRepo
    
    Teams --> CODEOWNERS
    CODEOWNERS --> BranchProtect
    BranchProtect --> Secrets
    
    style Settings fill:#e3f2fd
    style Repos fill:#e8f5e9
    style Teams fill:#fff3e0
    style Access fill:#f3e5f5
```

### Step 1: Create or Configure Organization

**Option A: Create New Organization**
```bash
# Navigate to GitHub
# 1. Go to https://github.com/organizations/plan
# 2. Select "Team" or "Enterprise" plan
# 3. Organization name: eaterybook-platform
# 4. Contact email: engineering@eaterybook.com
# 5. Organization belongs to: My personal account or Business
```

**Option B: Configure Existing Organization**
```bash
# Organization: tharper1977-poc-er (current)
# Recommended: Rename to eaterybook-platform for production
```

### Step 2: Organization Settings

Navigate to `https://github.com/organizations/eaterybook-platform/settings`

**Base Settings:**
```yaml
Organization Display Name: EateryBook Platform
Description: Restaurant reservation platform microservices
URL: https://eaterybook.com
Email: engineering@eaterybook.com
Billing Email: billing@eaterybook.com
```

**Security Settings:**
```yaml
Two-Factor Authentication: Required for all members
Third-party application access: Restricted (approval required)
GitHub Actions: Allowed for repositories in this organization
Dependabot alerts: Enabled
Dependabot security updates: Enabled
Secret scanning: Enabled
```

**Member Privileges:**
```yaml
Base permissions: Read (minimum access)
Repository creation: Disabled (admins only)
Repository forking: Disabled for private repositories
Pages creation: Disabled
```

---

## Repository Creation

### Repository Creation Workflow

```mermaid
sequenceDiagram
    participant Admin as Admin
    participant GitHub as GitHub UI/CLI
    participant Repo as New Repository
    participant Team as Team Members
    participant CI as GitHub Actions
    
    Admin->>GitHub: Create Repository
    GitHub->>Repo: Initialize with README, .gitignore
    
    Admin->>Repo: Add .github/CODEOWNERS
    Admin->>Repo: Configure Branch Protection
    Admin->>Repo: Add Repository Secrets
    
    Admin->>GitHub: Create Team
    GitHub->>Team: Add Team Members
    Admin->>Repo: Grant Team Access
    
    Admin->>Repo: Create CI Workflow
    Repo->>CI: Trigger Initial Build
    
    CI->>CI: Run Linting
    CI->>CI: Run Security Scan (CodeQL)
    CI->>CI: Run Tests
    
    alt All Checks Pass
        CI-->>Repo: ? Status Check Success
        Repo-->>Team: ?? Notify Team Ready
    else Checks Failed
        CI-->>Repo: ? Status Check Failed
        Repo-->>Admin: ?? Notify Admin to Fix
    end
    
    Note over Admin,CI: Repository ready for development
```

### Core Microservices Repositories

#### 1. User Service Repository

**Using GitHub Web UI:**
1. Navigate to `https://github.com/organizations/eaterybook-platform/repositories/new`
2. Configure repository:
   - **Name:** `eaterybook-user-service`
   - **Description:** User authentication, profiles, and preferences microservice
   - **Visibility:** Private
   - **Initialize:** ? Add README.md
   - **Add .gitignore:** ? VisualStudio
   - **Choose a license:** MIT License
3. Click "Create repository"

**Using GitHub CLI:**
```bash
# Create User Service repository
gh repo create eaterybook-platform/eaterybook-user-service \
  --private \
  --description "User authentication, profiles, and preferences microservice" \
  --gitignore VisualStudio \
  --license MIT \
  --clone

cd eaterybook-user-service

# Create initial branch structure
git checkout -b develop
git push -u origin develop

# Create initial README
cat > README.md << 'EOF'
# EateryBook User Service

User authentication, profiles, and preferences microservice.

## Quick Start

See [Getting Started](/docs/getting-started.md) for setup instructions.

## Architecture

- **Domain:** User management
- **Tech Stack:** .NET 10, ASP.NET Core, Entity Framework Core
- **Database:** Azure SQL Database (EateryBook_Users)
- **Dependencies:** Google OAuth, Azure AD B2C

## Team

- **Owner:** @backend-user-team
- **Tech Lead:** @lead-backend-engineer
- **Engineers:** @backend-eng-1, @backend-eng-2, @backend-eng-3

## Links

- [Architecture Documentation](/docs/architecture.md)
- [API Documentation](/docs/api.md)
- [Sprint Board](https://github.com/orgs/eaterybook-platform/projects/1)
EOF

git add README.md
git commit -m "docs: initial README"
git push
```

#### 2. Restaurant Service Repository

```bash
gh repo create eaterybook-platform/eaterybook-restaurant-service \
  --private \
  --description "Restaurant profiles, tables, and operating hours microservice" \
  --gitignore VisualStudio \
  --license MIT \
  --clone

cd eaterybook-restaurant-service
git checkout -b develop
git push -u origin develop

# Create README (similar structure as User Service)
```

#### 3. Reservation Service Repository

```bash
gh repo create eaterybook-platform/eaterybook-reservation-service \
  --private \
  --description "Reservation booking engine with availability and business rules" \
  --gitignore VisualStudio \
  --license MIT \
  --clone

cd eaterybook-reservation-service
git checkout -b develop
git push -u origin develop
```

#### 4. Notification Worker Repository

```bash
gh repo create eaterybook-platform/eaterybook-notification-worker \
  --private \
  --description "Background worker for email and SMS notifications" \
  --gitignore VisualStudio \
  --license MIT \
  --clone

cd eaterybook-notification-worker
git checkout -b develop
git push -u origin develop
```

#### 5. Search Indexer Worker Repository

```bash
gh repo create eaterybook-platform/eaterybook-search-indexer-worker \
  --private \
  --description "Background worker for Elasticsearch synchronization" \
  --gitignore VisualStudio \
  --license MIT \
  --clone

cd eaterybook-search-indexer-worker
git checkout -b develop
git push -u origin develop
```

### Frontend Repository

```bash
gh repo create eaterybook-platform/eaterybook-web \
  --private \
  --description "Next.js frontend for EateryBook platform" \
  --gitignore Node \
  --license MIT \
  --clone

cd eaterybook-web
git checkout -b develop
git push -u origin develop
```

### Data & Infrastructure Repositories

```bash
# Database repository (3 DACPAC projects)
gh repo create eaterybook-platform/eaterybook-database \
  --private \
  --description "SQL Server database projects (User, Restaurant, Reservation)" \
  --gitignore VisualStudio \
  --license MIT \
  --clone

# Infrastructure repository (Bicep/Terraform)
gh repo create eaterybook-platform/eaterybook-infrastructure \
  --private \
  --description "Azure infrastructure as code (Bicep templates)" \
  --gitignore Terraform \
  --license MIT \
  --clone
```

### Shared Libraries Repositories

```bash
# Shared contracts (DTOs, interfaces, events)
gh repo create eaterybook-platform/eaterybook-shared-contracts \
  --private \
  --description "Shared contracts: DTOs, interfaces, and events" \
  --gitignore VisualStudio \
  --license MIT \
  --clone

# Common utilities
gh repo create eaterybook-platform/eaterybook-common \
  --private \
  --description "Common utilities, helpers, and adapters" \
  --gitignore VisualStudio \
  --license MIT \
  --clone
```

### DevOps Repository

```bash
# Reusable GitHub Actions workflows
gh repo create eaterybook-platform/eaterybook-github-actions \
  --private \
  --description "Reusable GitHub Actions workflows" \
  --gitignore Node \
  --license MIT \
  --clone
```

---

## Team Structure

### GitHub Teams Hierarchy

```mermaid
graph TB
    subgraph Organization["eaterybook-platform Organization"]
        
        subgraph ParentTeam["Parent Team"]
            Engineering["?? engineering<br/>(All Engineers)"]
        end
        
        subgraph BackendTeams["Backend Teams"]
            Backend["backend-team<br/>(All Backend Engineers)"]
            
            BackendUser["backend-user-team<br/>?? User Service<br/>Lead + 3 Engineers"]
            BackendRest["backend-restaurant-team<br/>?? Restaurant Service<br/>Lead + 3 Engineers"]
            BackendRes["backend-reservation-team<br/>?? Reservation Service<br/>Lead + 4 Engineers"]
            BackendNotif["backend-notification-team<br/>?? Notification Worker<br/>Lead + 2 Engineers"]
        end
        
        subgraph OtherTeams["Other Teams"]
            Frontend["frontend-team<br/>?? Frontend<br/>Lead + 3 Engineers"]
            Database["database-team<br/>??? Database<br/>Lead + 2 Engineers"]
            DevOpsTeam["devops-team<br/>?? DevOps<br/>Lead + 2 Engineers"]
        end
        
        subgraph SupportTeams["Support Teams"]
            QA["qa-team<br/>?? Quality Assurance<br/>2 Engineers"]
            Architect["architecture-team<br/>?? Architecture<br/>CTO + Lead Architect"]
        end
    end
    
    Engineering --> Backend
    Engineering --> Frontend
    Engineering --> Database
    Engineering --> DevOpsTeam
    Engineering --> QA
    Engineering --> Architect
    
    Backend --> BackendUser
    Backend --> BackendRest
    Backend --> BackendRes
    Backend --> BackendNotif
    
    style ParentTeam fill:#e3f2fd
    style BackendTeams fill:#e8f5e9
    style OtherTeams fill:#fff3e0
    style SupportTeams fill:#f3e5f5
```

**Backend Teams:**
- `backend-user-team` (Lead + 3 Engineers)
- `backend-restaurant-team` (Lead + 3 Engineers)
- `backend-reservation-team` (Lead + 4 Engineers)
- `backend-notification-team` (Lead + 2 Engineers)

---

## Repository Ownership

### CODEOWNERS Configuration

Create `.github/CODEOWNERS` file in **each repository**:

#### User Service CODEOWNERS

```bash
cd eaterybook-user-service
mkdir -p .github
cat > .github/CODEOWNERS << 'EOF'
# EateryBook User Service - Code Owners
# https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners

# Default owners for everything in the repo
* @eaterybook-platform/backend-team @eaterybook-platform/backend-user-team

# Domain layer requires architect approval
/src/EateryBook.UserService.Domain/ @eaterybook-platform/backend-team @eaterybook-platform/architecture-team

# Application layer requires lead engineer approval
/src/EateryBook.UserService.Application/ @eaterybook-platform/backend-team @lead-backend-engineer

# Service adapters owned by user team
/src/EateryBook.UserService.Services/ @eaterybook-platform/backend-team @eaterybook-platform/backend-user-team

# Infrastructure adapters owned by user team
/src/EateryBook.UserService.Infrastructure/ @eaterybook-platform/backend-team @eaterybook-platform/backend-user-team

# API layer requires user team approval
/src/EateryBook.UserService.Api/ @eaterybook-platform/backend-team @eaterybook-platform/backend-user-team

# CI/CD workflows require DevOps approval
/.github/workflows/ @eaterybook-platform/devops-team @eaterybook-platform/backend-user-team

# Tests owned by QA + team
/tests/ @eaterybook-platform/backend-team @eaterybook-platform/backend-user-team @eaterybook-platform/qa-team

# Documentation requires technical writer review (if available)
/docs/ @eaterybook-platform/backend-team

# Dockerfile owned by DevOps
/Dockerfile @eaterybook-platform/devops-team

# Docker Compose owned by DevOps
/docker-compose.yml @eaterybook-platform/devops-team
EOF

git add .github/CODEOWNERS
git commit -m "chore: add CODEOWNERS file"
git push
```

#### Restaurant Service CODEOWNERS

```bash
cd eaterybook-restaurant-service
mkdir -p .github
cat > .github/CODEOWNERS << 'EOF'
# EateryBook Restaurant Service - Code Owners

* @eaterybook-platform/backend-team @eaterybook-platform/backend-restaurant-team

/src/EateryBook.RestaurantService.Domain/ @eaterybook-platform/backend-team @eaterybook-platform/architecture-team
/src/EateryBook.RestaurantService.Application/ @eaterybook-platform/backend-team @lead-backend-engineer
/src/EateryBook.RestaurantService.Services/ @eaterybook-platform/backend-team @eaterybook-platform/backend-restaurant-team
/src/EateryBook.RestaurantService.Infrastructure/ @eaterybook-platform/backend-team @eaterybook-platform/backend-restaurant-team
/src/EateryBook.RestaurantService.Api/ @eaterybook-platform/backend-team @eaterybook-platform/backend-restaurant-team
/.github/workflows/ @eaterybook-platform/devops-team @eaterybook-platform/backend-restaurant-team
/tests/ @eaterybook-platform/backend-team @eaterybook-platform/backend-restaurant-team @eaterybook-platform/qa-team
/docs/ @eaterybook-platform/backend-team
/Dockerfile @eaterybook-platform/devops-team
/docker-compose.yml @eaterybook-platform/devops-team
EOF

git add .github/CODEOWNERS
git commit -m "chore: add CODEOWNERS file"
git push
```

#### Reservation Service CODEOWNERS

```bash
cd eaterybook-reservation-service
mkdir -p .github
cat > .github/CODEOWNERS << 'EOF'
# EateryBook Reservation Service - Code Owners

* @eaterybook-platform/backend-team @eaterybook-platform/backend-reservation-team

/src/EateryBook.ReservationService.Domain/ @eaterybook-platform/backend-team @eaterybook-platform/architecture-team
/src/EateryBook.ReservationService.Application/ @eaterybook-platform/backend-team @lead-backend-engineer
/src/EateryBook.ReservationService.Services/ @eaterybook-platform/backend-team @eaterybook-platform/backend-reservation-team
/src/EateryBook.ReservationService.Infrastructure/ @eaterybook-platform/backend-team @eaterybook-platform/backend-reservation-team
/src/EateryBook.ReservationService.Api/ @eaterybook-platform/backend-team @eaterybook-platform/backend-reservation-team
/.github/workflows/ @eaterybook-platform/devops-team @eaterybook-platform/backend-reservation-team
/tests/ @eaterybook-platform/backend-team @eaterybook-platform/backend-reservation-team @eaterybook-platform/qa-team
/docs/ @eaterybook-platform/backend-team
/Dockerfile @eaterybook-platform/devops-team
/docker-compose.yml @eaterybook-platform/devops-team
EOF

git add .github/CODEOWNERS
git commit -m "chore: add CODEOWNERS file"
git push
```

#### Frontend CODEOWNERS

```bash
cd eaterybook-web
mkdir -p .github
cat > .github/CODEOWNERS << 'EOF'
# EateryBook Web Frontend - Code Owners

* @eaterybook-platform/frontend-team

# Feature modules have cross-team ownership
/src/features/authentication/ @eaterybook-platform/frontend-team @eaterybook-platform/backend-user-team
/src/features/restaurants/ @eaterybook-platform/frontend-team @eaterybook-platform/backend-restaurant-team
/src/features/reservations/ @eaterybook-platform/frontend-team @eaterybook-platform/backend-reservation-team

# Shared components owned by frontend team
/src/shared/ @eaterybook-platform/frontend-team @eaterybook-platform/architecture-team

# CI/CD workflows require DevOps approval
/.github/workflows/ @eaterybook-platform/devops-team @eaterybook-platform/frontend-team

# Tests owned by QA + frontend team
/tests/ @eaterybook-platform/frontend-team @eaterybook-platform/qa-team

# Dockerfile owned by DevOps
/Dockerfile @eaterybook-platform/devops-team
EOF

git add .github/CODEOWNERS
git commit -m "chore: add CODEOWNERS file"
git push
```

---

## Branch Protection Rules

### Configure Branch Protection for `main`

**For ALL repositories, apply these rules:**

Navigate to: `https://github.com/eaterybook-platform/{repo}/settings/branches`

Click "Add rule" for `main` branch:

```yaml
Branch name pattern: main

Protection Rules:
  ? Require a pull request before merging
    - Required approvals: 2
    - ? Dismiss stale pull request approvals when new commits are pushed
    - ? Require review from Code Owners
    - ? Restrict who can dismiss pull request reviews (Admins only)
    - ? Allow specified actors to bypass required pull requests (Release managers only)
  
  ? Require status checks to pass before merging
    - ? Require branches to be up to date before merging
    - Required status checks:
      - CI Build
      - Unit Tests
      - Integration Tests
      - Code Quality (SonarCloud)
      - Security Scan (CodeQL)
  
  ? Require conversation resolution before merging
  
  ? Require signed commits
  
  ? Require linear history (no merge commits)
  
  ? Require deployments to succeed before merging (for production deployments)
  
  ? Lock branch (prevent force pushes and deletions)
  
  ? Do not allow bypassing the above settings
  
  ? Restrict who can push to matching branches
    - Allowed: @eaterybook-platform/devops-team (for hotfixes)
  
  ? Allow force pushes: Never
  
  ? Allow deletions: Never
```

### Configure Branch Protection for `develop` (Optional)

```yaml
Branch name pattern: develop

Protection Rules:
  ? Require a pull request before merging
    - Required approvals: 1
    - ? Require review from Code Owners
  
  ? Require status checks to pass before merging
    - Required status checks:
      - CI Build
      - Unit Tests
  
  ? Require conversation resolution before merging
  
  ? Do not allow bypassing the above settings (for admins)
```

### Apply Branch Protection via GitHub CLI

```bash
# Apply to User Service repository
gh api repos/eaterybook-platform/eaterybook-user-service/branches/main/protection \
  -X PUT \
  -f required_status_checks[strict]=true \
  -f required_status_checks[contexts][]=CI \
  -f required_status_checks[contexts][]=CodeQL \
  -f required_pull_request_reviews[required_approving_review_count]=2 \
  -f required_pull_request_reviews[dismiss_stale_reviews]=true \
  -f required_pull_request_reviews[require_code_owner_reviews]=true \
  -f enforce_admins=true \
  -f required_linear_history=true \
  -f allow_force_pushes=false \
  -f allow_deletions=false
```

---

## Code Quality Tools

### Code Quality Pipeline

```mermaid
graph LR
    subgraph Developer["Developer Workflow"]
        Code["Write Code"]
        Commit["Git Commit"]
        Push["Git Push"]
    end
    
    subgraph PreCommit["Pre-commit Hooks (Husky)"]
        Lint["Run Linter"]
        Format["Run Formatter"]
        Tests["Run Unit Tests"]
    end
    
    subgraph CI["GitHub Actions CI"]
        Build["Build Project"]
        UnitTests["Unit Tests"]
        IntTests["Integration Tests"]
    end
    
    subgraph QualityChecks["Quality Checks"]
        SonarCloud["SonarCloud<br/>Code Quality"]
        CodeQL["CodeQL<br/>Security Scan"]
        Dependabot["Dependabot<br/>Dependency Check"]
        Coverage["Code Coverage<br/>80% Minimum"]
    end
    
    subgraph Results["Results"]
        Pass["? All Checks Pass"]
        Fail["? Checks Failed"]
        Merge["Merge to main"]
    end
    
    Code --> Commit
    Commit --> Lint
    Lint --> Format
    Format --> Tests
    Tests --> Push
    
    Push --> CI
    CI --> Build
    Build --> UnitTests
    UnitTests --> IntTests
    
    IntTests --> SonarCloud
    IntTests --> CodeQL
    IntTests --> Dependabot
    IntTests --> Coverage
    
    SonarCloud --> Pass
    CodeQL --> Pass
    Dependabot --> Pass
    Coverage --> Pass
    
    SonarCloud --> Fail
    CodeQL --> Fail
    Dependabot --> Fail
    Coverage --> Fail
    
    Pass --> Merge
    Fail --> Code
    
    style Developer fill:#e3f2fd
    style PreCommit fill:#fff3e0
    style CI fill:#e8f5e9
    style QualityChecks fill:#f3e5f5
    style Pass fill:#c8e6c9
    style Fail fill:#ffcdd2
```

### 1. SonarCloud Integration

**Setup for each repository:**

1. Go to https://sonarcloud.io
2. Sign in with GitHub
3. Create new organization: `eaterybook-platform`
4. Add repositories (one-time setup):
   - eaterybook-user-service
   - eaterybook-restaurant-service
   - eaterybook-reservation-service
   - etc.

5. Get SonarCloud token:
   - Go to https://sonarcloud.io/account/security
   - Generate token: `SONAR_TOKEN`

6. Add token to GitHub repository secrets:
```bash
gh secret set SONAR_TOKEN --body "your-sonarcloud-token" \
  --repo eaterybook-platform/eaterybook-user-service
```

7. Create `sonar-project.properties` in each .NET repository:
```bash
cd eaterybook-user-service
cat > sonar-project.properties << 'EOF'
sonar.organization=eaterybook-platform
sonar.projectKey=eaterybook-platform_eaterybook-user-service
sonar.projectName=EateryBook User Service
sonar.sources=src
sonar.tests=tests
sonar.exclusions=**/bin/**,**/obj/**,**/wwwroot/lib/**
sonar.test.exclusions=**/bin/**,**/obj/**
sonar.cs.opencover.reportsPaths=**/coverage.opencover.xml
sonar.cs.vstest.reportsPaths=**/*.trx
sonar.coverage.exclusions=**/*Tests.cs,**/Program.cs,**/Startup.cs
EOF

git add sonar-project.properties
git commit -m "chore: add SonarCloud configuration"
git push
```

### 2. CodeQL Security Scanning

**Setup for each repository:**

```bash
cd eaterybook-user-service
mkdir -p .github/workflows

cat > .github/workflows/codeql-analysis.yml << 'EOF'
name: "CodeQL"

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 6 * * 1'  # Every Monday at 6 AM

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest
    permissions:
      actions: read
      contents: read
      security-events: write

    strategy:
      fail-fast: false
      matrix:
        language: [ 'csharp' ]

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}

    - name: Autobuild
      uses: github/codeql-action/autobuild@v2

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2
EOF

git add .github/workflows/codeql-analysis.yml
git commit -m "ci: add CodeQL security scanning"
git push
```

### 3. Dependabot Configuration

**Create `.github/dependabot.yml` in each repository:**

```bash
cd eaterybook-user-service
cat > .github/dependabot.yml << 'EOF'
version: 2
updates:
  # NuGet package updates
  - package-ecosystem: "nuget"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      time: "06:00"
    open-pull-requests-limit: 10
    reviewers:
      - "eaterybook-platform/backend-team"
    assignees:
      - "lead-backend-engineer"
    labels:
      - "dependencies"
      - "automated"
    commit-message:
      prefix: "chore"
      include: "scope"
  
  # Docker updates
  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      time: "06:00"
    reviewers:
      - "eaterybook-platform/devops-team"
    labels:
      - "dependencies"
      - "docker"
  
  # GitHub Actions updates
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
    reviewers:
      - "eaterybook-platform/devops-team"
    labels:
      - "dependencies"
      - "github-actions"
EOF

git add .github/dependabot.yml
git commit -m "chore: add Dependabot configuration"
git push
```

### 4. Super-Linter Integration

**Create `.github/workflows/linter.yml`:**

```bash
cat > .github/workflows/linter.yml << 'EOF'
name: Lint Code Base

on:
  pull_request:
    branches: [ main, develop ]

jobs:
  lint:
    name: Lint Code Base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v3
        with:
          fetch-depth: 0

      - name: Lint Code Base
        uses: github/super-linter@v5
        env:
          VALIDATE_ALL_CODEBASE: false
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          VALIDATE_CSHARP: true
          VALIDATE_DOCKERFILE: true
          VALIDATE_YAML: true
          VALIDATE_JSON: true
          VALIDATE_MARKDOWN: true
EOF

git add .github/workflows/linter.yml
git commit -m "ci: add Super-Linter"
git push
```

---

## Secrets Management

### GitHub Secrets Configuration

**Organization-level secrets (apply to all repositories):**

Navigate to: `https://github.com/organizations/eaterybook-platform/settings/secrets/actions`

**Required Secrets:**

```yaml
Azure Credentials:
  AZURE_CREDENTIALS:
    value: |
      {
        "clientId": "xxx",
        "clientSecret": "xxx",
        "subscriptionId": "xxx",
        "tenantId": "xxx"
      }
  AZURE_SUBSCRIPTION_ID: "xxx"
  AZURE_TENANT_ID: "xxx"

Docker Registry:
  DOCKER_USERNAME: "eaterybook"
  DOCKER_PASSWORD: "xxx"
  ACR_USERNAME: "eaterybook"
  ACR_PASSWORD: "xxx"

Code Quality:
  SONAR_TOKEN: "xxx"
  CODECOV_TOKEN: "xxx"

Database:
  SQL_SERVER_CONNECTION_STRING: "Server=xxx;Database=xxx;User Id=xxx;Password=xxx;"
  
Notifications:
  SENDGRID_API_KEY: "xxx"
  TWILIO_ACCOUNT_SID: "xxx"
  TWILIO_AUTH_TOKEN: "xxx"

External APIs:
  GOOGLE_OAUTH_CLIENT_ID: "xxx"
  GOOGLE_OAUTH_CLIENT_SECRET: "xxx"
  GOOGLE_MAPS_API_KEY: "xxx"
```

### Add Secrets via GitHub CLI

```bash
# Azure credentials
gh secret set AZURE_CREDENTIALS --body "$(cat azure-credentials.json)" --org eaterybook-platform

# Docker registry
gh secret set DOCKER_PASSWORD --body "your-password" --org eaterybook-platform

# SonarCloud token
gh secret set SONAR_TOKEN --body "your-sonar-token" --org eaterybook-platform
```

---

## CI/CD Workflows

### Standard CI Workflow Template

**Create `.github/workflows/ci.yml` in each .NET repository:**

```yaml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

env:
  DOTNET_VERSION: '10.0.x'
  SOLUTION_PATH: './src/EateryBook.UserService.sln'

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: ${{ env.DOTNET_VERSION }}
    
    - name: Restore dependencies
      run: dotnet restore ${{ env.SOLUTION_PATH }}
    
    - name: Build
      run: dotnet build ${{ env.SOLUTION_PATH }} --no-restore --configuration Release
    
    - name: Run unit tests
      run: dotnet test ${{ env.SOLUTION_PATH }} --no-build --configuration Release --filter "Category=Unit" --logger "trx;LogFileName=test-results.trx"
    
    - name: Run integration tests
      run: dotnet test ${{ env.SOLUTION_PATH }} --no-build --configuration Release --filter "Category=Integration" --logger "trx;LogFileName=integration-results.trx"
    
    - name: Code coverage
      run: dotnet test ${{ env.SOLUTION_PATH }} --no-build --configuration Release --collect:"XPlat Code Coverage" --results-directory ./coverage
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        directory: ./coverage
```

---

## Verification Checklist

### Repository Setup Verification

```bash
# Check all repositories created
gh repo list eaterybook-platform --limit 100

# Expected output:
# eaterybook-platform/eaterybook-user-service
# eaterybook-platform/eaterybook-restaurant-service
# eaterybook-platform/eaterybook-reservation-service
# eaterybook-platform/eaterybook-notification-worker
# eaterybook-platform/eaterybook-search-indexer-worker
# eaterybook-platform/eaterybook-web
# eaterybook-platform/eaterybook-database
# eaterybook-platform/eaterybook-infrastructure
# eaterybook-platform/eaterybook-shared-contracts
# eaterybook-platform/eaterybook-common
# eaterybook-platform/eaterybook-github-actions
```

### Team Verification

```bash
# List all teams
gh api orgs/eaterybook-platform/teams --jq '.[].name'

# Expected output:
# engineering
# backend-team
# backend-user-team
# backend-restaurant-team
# backend-reservation-team
# frontend-team
# database-team
# devops-team
# qa-team
# architecture-team
```

### CODEOWNERS Verification

```bash
# Check CODEOWNERS exists in all repos
for repo in user-service restaurant-service reservation-service; do
  gh api repos/eaterybook-platform/eaterybook-$repo/contents/.github/CODEOWNERS \
    --jq '.name'
done
```

### Branch Protection Verification

```bash
# Check branch protection on main
gh api repos/eaterybook-platform/eaterybook-user-service/branches/main/protection \
  --jq '.required_pull_request_reviews.required_approving_review_count'

# Expected output: 2
```

### Secrets Verification

```bash
# List organization secrets
gh api orgs/eaterybook-platform/actions/secrets --jq '.[].name'

# Expected output:
# AZURE_CREDENTIALS
# AZURE_SUBSCRIPTION_ID
# DOCKER_PASSWORD
# SONAR_TOKEN
# etc.
```

---

## Troubleshooting

### Common Issues

**Issue:** CODEOWNERS not working  
**Solution:** Ensure team names use correct format: `@org/team-name`

**Issue:** Branch protection not enforcing  
**Solution:** Check "Do not allow bypassing" is enabled for admins

**Issue:** Secrets not accessible in workflows  
**Solution:** Verify secret names match exactly (case-sensitive)

**Issue:** CodeQL scan failing  
**Solution:** Ensure `.NET SDK` is installed in workflow before build

---

## Next Steps

1. ? Complete repository setup
2. ? Configure teams and ownership
3. ? Set up branch protection
4. ? Configure code quality tools
5. ? Populate repositories with code (use .NET 10 Solution Guide)
6. ? Test CI/CD workflows
7. ? Train team on Git workflows

---

**Document Version:** 1.0  
**Last Updated:** February 8, 2026  
**Next Review:** March 8, 2026  
**Owner:** DevOps Lead

---

**End of GitHub Setup Guide**
