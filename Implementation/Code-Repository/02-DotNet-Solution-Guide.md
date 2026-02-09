# .NET 10 Backend Solution Creation Guide
## EateryBook Platform - Microservice Solution Template

**Version:** 1.0  
**Last Updated:** February 8, 2026  
**Owner:** CTO + Lead Backend Engineer  
**Audience:** Backend Engineers, Architects

---

## ?? Table of Contents

1. [Prerequisites](#prerequisites)
2. [Solution Structure](#solution-structure)
3. [Namespace Conventions](#namespace-conventions)
4. [Project Templates](#project-templates)
5. [Creation Scripts](#creation-scripts)
6. [Project Dependencies](#project-dependencies)
7. [Configuration Files](#configuration-files)
8. [Development Tools](#development-tools)
9. [Next Steps](#next-steps)

---

## Prerequisites

### Required Tools

| Tool | Version | Purpose | Download |
|------|---------|---------|----------|
| **.NET SDK** | 10.0.0+ | Build and run .NET applications | https://dotnet.microsoft.com/download |
| **Visual Studio 2022** | 17.12+ | Primary IDE (optional) | https://visualstudio.microsoft.com/ |
| **JetBrains Rider** | 2024.3+ | Alternative IDE (optional) | https://www.jetbrains.com/rider/ |
| **VS Code** | Latest | Lightweight editor (optional) | https://code.visualstudio.com/ |
| **Git** | 2.40+ | Version control | https://git-scm.com/ |
| **Docker Desktop** | Latest | Local development | https://www.docker.com/products/docker-desktop |
| **Azure CLI** | Latest | Azure integration | https://docs.microsoft.com/en-us/cli/azure/install-azure-cli |
| **SQL Server Management Studio** | Latest | Database management | https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms |

### Verify Installation

```bash
# Check .NET version
dotnet --version
# Expected: 10.0.xxx

# Check installed SDKs
dotnet --list-sdks

# Check installed runtimes
dotnet --list-runtimes

# Check Git version
git --version

# Check Docker version
docker --version

# Check Azure CLI version
az --version
```

---

## Solution Structure

### Adapter-Based Clean Architecture

```mermaid
graph TB
    subgraph External["External World"]
        Client["HTTP Client"]
        DB["SQL Server"]
        Cache["Redis"]
        Queue["Service Bus"]
    end
    
    subgraph ApiLayer["API Layer (Entry Point)"]
        Controllers["Controllers<br/>HTTP Endpoints"]
        Middleware["Middleware<br/>Auth, Logging, Error Handling"]
        Startup["Program.cs<br/>DI Configuration"]
    end
    
    subgraph ApplicationLayer["Application Layer (Orchestration)"]
        Interfaces["Interfaces<br/>IUserService, IRestaurantService"]
        Orchestrators["Orchestrators<br/>Business Workflow Coordination"]
        Validators["Validators<br/>FluentValidation"]
    end
    
    subgraph ServicesAdapter["Services Adapter (Business Logic)"]
        ServiceImpl["Service Implementations<br/>Business Rules Enforcement"]
        ServiceDTOs["Service DTOs<br/>Data Transfer Objects"]
    end
    
    subgraph InfraAdapter["Infrastructure Adapter (External)"]
        Repos["Repositories<br/>Data Access"]
        DbContext["EF Core DbContext"]
        Messaging["Messaging<br/>Azure Service Bus"]
        Caching["Caching<br/>Redis"]
    end
    
    subgraph DomainLayer["Domain Layer (Pure Business Logic)"]
        Entities["Entities<br/>User, Restaurant, Reservation"]
        ValueObjects["Value Objects<br/>Email, Address, ConfirmationNumber"]
        Rules["Business Rules<br/>UR-001, RR-001, RS-001"]
        Exceptions["Domain Exceptions"]
    end
    
    Client --> Controllers
    Controllers --> Middleware
    Middleware --> Startup
    
    Controllers --> Orchestrators
    Orchestrators --> Interfaces
    Interfaces --> ServiceImpl
    
    ServiceImpl --> Entities
    ServiceImpl --> ValueObjects
    ServiceImpl --> Rules
    
    Orchestrators --> Validators
    
    ServiceImpl --> Repos
    Repos --> DbContext
    DbContext --> DB
    
    ServiceImpl --> Messaging
    Messaging --> Queue
    
    ServiceImpl --> Caching
    Caching --> Cache
    
    Rules -.->|Throws| Exceptions
    
    style External fill:#ffebee
    style ApiLayer fill:#e3f2fd
    style ApplicationLayer fill:#fff3e0
    style ServicesAdapter fill:#e8f5e9
    style InfraAdapter fill:#f3e5f5
    style DomainLayer fill:#c8e6c9
    
    classDef noDependency fill:#c8e6c9,stroke:#4caf50,stroke-width:3px
    class DomainLayer noDependency
```

**Key Architecture Principles:**

1. **Dependency Inversion:** All dependencies point inward toward the Domain
2. **Domain Isolation:** Domain layer has ZERO external dependencies
3. **Adapter Pattern:** Infrastructure and Services are adapters
4. **Interface Segregation:** Small, focused interfaces in Application layer
5. **Single Responsibility:** Each layer has one clear purpose

### Each microservice follows this structure:

```
EateryBook.{Domain}Service/
?
??? src/
?   ??? EateryBook.{Domain}Service.Domain/           # Pure business logic (no dependencies)
?   ?   ??? Entities/
?   ?   ??? ValueObjects/
?   ?   ??? Rules/
?   ?   ??? Exceptions/
?   ?
?   ??? EateryBook.{Domain}Service.Application/      # Orchestration layer
?   ?   ??? Interfaces/
?   ?   ??? Orchestrators/
?   ?   ??? Validators/
?   ?
?   ??? EateryBook.{Domain}Service.Services/         # Service adapters (business logic)
?   ?   ??? DTOs/
?   ?   ??? Implementations/
?   ?   ??? DependencyInjection.cs
?   ?
?   ??? EateryBook.{Domain}Service.Infrastructure/   # Infrastructure adapters
?   ?   ??? Persistence/
?   ?   ?   ??? Context/
?   ?   ?   ??? Repositories/
?   ?   ?   ??? Configurations/
?   ?   ??? Messaging/
?   ?   ??? Caching/
?   ?   ??? DTOs/
?   ?   ??? DependencyInjection.cs
?   ?
?   ??? EateryBook.{Domain}Service.Api/              # Startup + API layer
?       ??? Controllers/
?       ??? Middleware/
?       ??? Workers/
?       ??? Program.cs
?       ??? appsettings.json
?       ??? appsettings.Development.json
?
??? tests/
?   ??? EateryBook.{Domain}Service.UnitTests/
?   ??? EateryBook.{Domain}Service.IntegrationTests/
?   ??? EateryBook.{Domain}Service.E2ETests/
?
??? .github/
?   ??? CODEOWNERS
?   ??? workflows/
?   ??? pull_request_template.md
?
??? docs/
?   ??? architecture.md
?   ??? api.md
?
??? Directory.Build.props                            # Shared build properties
??? .editorconfig                                    # Code style rules
??? .gitignore
??? .dockerignore
??? Dockerfile
??? docker-compose.yml
??? README.md
??? EateryBook.{Domain}Service.sln
```

---

## Namespace Conventions

### Pattern: `<Domain>.<Solution>.<Project>.<FolderStructure>`

**Examples:**

```csharp
// Domain layer
namespace EateryBook.UserService.Domain.Entities;
namespace EateryBook.UserService.Domain.ValueObjects;
namespace EateryBook.UserService.Domain.Rules;

// Application layer
namespace EateryBook.UserService.Application.Interfaces;
namespace EateryBook.UserService.Application.Orchestrators;

// Services adapter
namespace EateryBook.UserService.Services.DTOs;
namespace EateryBook.UserService.Services.Implementations;

// Infrastructure adapter
namespace EateryBook.UserService.Infrastructure.Persistence.Context;
namespace EateryBook.UserService.Infrastructure.Persistence.Repositories;
namespace EateryBook.UserService.Infrastructure.Messaging;
namespace EateryBook.UserService.Infrastructure.Caching;

// API layer
namespace EateryBook.UserService.Api.Controllers;
namespace EateryBook.UserService.Api.Middleware;

// Tests
namespace EateryBook.UserService.UnitTests.Domain.Entities;
namespace EateryBook.UserService.IntegrationTests.Infrastructure.Persistence;
```

---

## Project Templates

### Parameters

```yaml
Parameters:
  DomainName: User | Restaurant | Reservation | Notification | SearchIndexer
  SolutionName: UserService | RestaurantService | ReservationService | NotificationWorker | SearchIndexerWorker
  Port: 5001 | 5002 | 5003 | 5004 | 5005
  DatabaseName: EateryBook_Users | EateryBook_Restaurants | EateryBook_Reservations
```

---

## Creation Scripts

### Solution Creation Flow

```mermaid
graph TB
    Start([Run Script])
    
    subgraph Input["Script Parameters"]
        Domain["Domain Name<br/>(User, Restaurant, Reservation)"]
        Solution["Solution Name<br/>(UserService, RestaurantService)"]
        Port["HTTP Port<br/>(5001, 5002, 5003)"]
    end
    
    subgraph CreateSolution["Create Solution Structure"]
        SolutionFile["Create .sln File"]
        SrcDir["Create src/ Directory"]
        TestDir["Create tests/ Directory"]
    end
    
    subgraph CreateProjects["Create Projects (5 total)"]
        Domain_P["1. Domain Project<br/>(Class Library)"]
        App_P["2. Application Project<br/>(Class Library)"]
        Svc_P["3. Services Project<br/>(Class Library)"]
        Infra_P["4. Infrastructure Project<br/>(Class Library)"]
        Api_P["5. API Project<br/>(Web API)"]
    end
    
    subgraph CreateTests["Create Test Projects"]
        Unit_P["Unit Tests<br/>(xUnit)"]
        Int_P["Integration Tests<br/>(xUnit + WebApplicationFactory)"]
    end
    
    subgraph AddRefs["Add Project References"]
        Refs["Set up dependency chain:<br/>API ? Infra ? Services ? App ? Domain"]
    end
    
    subgraph AddPackages["Add NuGet Packages"]
        EF["Entity Framework Core"]
        FluentV["FluentValidation"]
        Swagger["Swashbuckle (Swagger)"]
        Testing["xUnit, FluentAssertions, Moq"]
    end
    
    subgraph CreateConfig["Create Configuration Files"]
        EditorConfig[".editorconfig"]
        DirBuild["Directory.Build.props"]
        Docker["Dockerfile + docker-compose.yml"]
        Readme["README.md"]
    end
    
    subgraph Finalize["Finalize"]
        Restore["dotnet restore"]
        Build["dotnet build"]
        Success["? Solution Ready!"]
    end
    
    Start --> Input
    Input --> Domain
    Domain --> Solution
    Solution --> Port
    
    Port --> CreateSolution
    CreateSolution --> SolutionFile
    SolutionFile --> SrcDir
    SrcDir --> TestDir
    
    TestDir --> CreateProjects
    CreateProjects --> Domain_P
    Domain_P --> App_P
    App_P --> Svc_P
    Svc_P --> Infra_P
    Infra_P --> Api_P
    
    Api_P --> CreateTests
    CreateTests --> Unit_P
    Unit_P --> Int_P
    
    Int_P --> AddRefs
    AddRefs --> Refs
    
    Refs --> AddPackages
    AddPackages --> EF
    EF --> FluentV
    FluentV --> Swagger
    Swagger --> Testing
    
    Testing --> CreateConfig
    CreateConfig --> EditorConfig
    EditorConfig --> DirBuild
    DirBuild --> Docker
    Docker --> Readme
    
    Readme --> Finalize
    Finalize --> Restore
    Restore --> Build
    Build --> Success
    
    style Input fill:#e3f2fd
    style CreateSolution fill:#fff3e0
    style CreateProjects fill:#e8f5e9
    style CreateTests fill:#f3e5f5
    style AddRefs fill:#fff9c4
    style AddPackages fill:#fce4ec
    style CreateConfig fill:#e1f5fe
    style Success fill:#c8e6c9
```

### PowerShell Script (Windows)

Save as `Create-EateryBookService.ps1`:

```powershell
<#
.SYNOPSIS
    Creates a new EateryBook microservice with clean architecture
.DESCRIPTION
    Scaffolds a complete .NET 10 microservice solution with clean architecture layers
.PARAMETER DomainName
    The domain name (e.g., User, Restaurant, Reservation)
.PARAMETER SolutionName
    The solution name (e.g., UserService, RestaurantService)
.PARAMETER Port
    HTTP port for the service (e.g., 5001, 5002, 5003)
.EXAMPLE
    .\Create-EateryBookService.ps1 -DomainName User -SolutionName UserService -Port 5001
#>

param(
    [Parameter(Mandatory=$true)]
    [ValidateSet("User", "Restaurant", "Reservation", "Notification", "SearchIndexer")]
    [string]$DomainName,
    
    [Parameter(Mandatory=$true)]
    [string]$SolutionName,
    
    [Parameter(Mandatory=$true)]
    [ValidateRange(5000, 6000)]
    [int]$Port
)

# Configuration
$RootNamespace = "EateryBook"
$FullSolutionName = "$RootNamespace.$SolutionName"
$SolutionDir = "eaterybook-" + $SolutionName.ToLower()

Write-Host "Creating EateryBook $SolutionName..." -ForegroundColor Green
Write-Host "Domain: $DomainName" -ForegroundColor Cyan
Write-Host "Port: $Port" -ForegroundColor Cyan

# Create solution directory
New-Item -ItemType Directory -Force -Path $SolutionDir | Out-Null
Set-Location $SolutionDir

# Create solution file
Write-Host "`nCreating solution..." -ForegroundColor Yellow
dotnet new sln -n $FullSolutionName

# Create src directory
New-Item -ItemType Directory -Force -Path "src" | Out-Null

# 1. Create Domain project (Class Library)
Write-Host "`nCreating Domain project..." -ForegroundColor Yellow
$DomainProject = "$FullSolutionName.Domain"
dotnet new classlib -n $DomainProject -o "src/$DomainProject" -f net10.0

# Create Domain folders
$DomainFolders = @("Entities", "ValueObjects", "Rules", "Exceptions")
foreach ($folder in $DomainFolders) {
    New-Item -ItemType Directory -Force -Path "src/$DomainProject/$folder" | Out-Null
}

# Remove default Class1.cs
Remove-Item "src/$DomainProject/Class1.cs" -ErrorAction SilentlyContinue

# Add Domain project to solution
dotnet sln add "src/$DomainProject/$DomainProject.csproj"

# 2. Create Application project (Class Library)
Write-Host "`nCreating Application project..." -ForegroundColor Yellow
$ApplicationProject = "$FullSolutionName.Application"
dotnet new classlib -n $ApplicationProject -o "src/$ApplicationProject" -f net10.0

# Create Application folders
$ApplicationFolders = @("Interfaces", "Orchestrators", "Validators")
foreach ($folder in $ApplicationFolders) {
    New-Item -ItemType Directory -Force -Path "src/$ApplicationProject/$folder" | Out-Null
}

# Remove default Class1.cs
Remove-Item "src/$ApplicationProject/Class1.cs" -ErrorAction SilentlyContinue

# Add Application project to solution
dotnet sln add "src/$ApplicationProject/$ApplicationProject.csproj"

# Add reference: Application -> Domain
dotnet add "src/$ApplicationProject/$ApplicationProject.csproj" reference "src/$DomainProject/$DomainProject.csproj"

# 3. Create Services project (Class Library)
Write-Host "`nCreating Services adapter project..." -ForegroundColor Yellow
$ServicesProject = "$FullSolutionName.Services"
dotnet new classlib -n $ServicesProject -o "src/$ServicesProject" -f net10.0

# Create Services folders
$ServicesFolders = @("DTOs", "Implementations")
foreach ($folder in $ServicesFolders) {
    New-Item -ItemType Directory -Force -Path "src/$ServicesProject/$folder" | Out-Null
}

# Remove default Class1.cs
Remove-Item "src/$ServicesProject/Class1.cs" -ErrorAction SilentlyContinue

# Add Services project to solution
dotnet sln add "src/$ServicesProject/$ServicesProject.csproj"

# Add references: Services -> Application, Domain
dotnet add "src/$ServicesProject/$ServicesProject.csproj" reference "src/$ApplicationProject/$ApplicationProject.csproj"
dotnet add "src/$ServicesProject/$ServicesProject.csproj" reference "src/$DomainProject/$DomainProject.csproj"

# 4. Create Infrastructure project (Class Library)
Write-Host "`nCreating Infrastructure adapter project..." -ForegroundColor Yellow
$InfrastructureProject = "$FullSolutionName.Infrastructure"
dotnet new classlib -n $InfrastructureProject -o "src/$InfrastructureProject" -f net10.0

# Create Infrastructure folders
$InfraFolders = @("Persistence/Context", "Persistence/Repositories", "Persistence/Configurations", "Messaging", "Caching", "DTOs")
foreach ($folder in $InfraFolders) {
    New-Item -ItemType Directory -Force -Path "src/$InfrastructureProject/$folder" | Out-Null
}

# Remove default Class1.cs
Remove-Item "src/$InfrastructureProject/Class1.cs" -ErrorAction SilentlyContinue

# Add Infrastructure project to solution
dotnet sln add "src/$InfrastructureProject/$InfrastructureProject.csproj"

# Add references: Infrastructure -> Application, Domain
dotnet add "src/$InfrastructureProject/$InfrastructureProject.csproj" reference "src/$ApplicationProject/$ApplicationProject.csproj"
dotnet add "src/$InfrastructureProject/$InfrastructureProject.csproj" reference "src/$DomainProject/$DomainProject.csproj"

# Add EF Core packages to Infrastructure
dotnet add "src/$InfrastructureProject/$InfrastructureProject.csproj" package Microsoft.EntityFrameworkCore.SqlServer
dotnet add "src/$InfrastructureProject/$InfrastructureProject.csproj" package Microsoft.EntityFrameworkCore.Design

# 5. Create API project (Web API)
Write-Host "`nCreating API project..." -ForegroundColor Yellow
$ApiProject = "$FullSolutionName.Api"
dotnet new webapi -n $ApiProject -o "src/$ApiProject" -f net10.0

# Create API folders
$ApiFolders = @("Controllers", "Middleware", "Workers")
foreach ($folder in $ApiFolders) {
    New-Item -ItemType Directory -Force -Path "src/$ApiProject/$folder" | Out-Null
}

# Remove default WeatherForecast files
Remove-Item "src/$ApiProject/WeatherForecast.cs" -ErrorAction SilentlyContinue
Remove-Item "src/$ApiProject/Controllers/WeatherForecastController.cs" -ErrorAction SilentlyContinue

# Add API project to solution
dotnet sln add "src/$ApiProject/$ApiProject.csproj"

# Add references: API -> All other projects
dotnet add "src/$ApiProject/$ApiProject.csproj" reference "src/$ApplicationProject/$ApplicationProject.csproj"
dotnet add "src/$ApiProject/$ApiProject.csproj" reference "src/$ServicesProject/$ServicesProject.csproj"
dotnet add "src/$ApiProject/$ApiProject.csproj" reference "src/$InfrastructureProject/$InfrastructureProject.csproj"

# Create tests directory
New-Item -ItemType Directory -Force -Path "tests" | Out-Null

# 6. Create Unit Tests project
Write-Host "`nCreating Unit Tests project..." -ForegroundColor Yellow
$UnitTestsProject = "$FullSolutionName.UnitTests"
dotnet new xunit -n $UnitTestsProject -o "tests/$UnitTestsProject" -f net10.0

# Add Unit Tests project to solution
dotnet sln add "tests/$UnitTestsProject/$UnitTestsProject.csproj"

# Add test packages
dotnet add "tests/$UnitTestsProject/$UnitTestsProject.csproj" package FluentAssertions
dotnet add "tests/$UnitTestsProject/$UnitTestsProject.csproj" package Moq
dotnet add "tests/$UnitTestsProject/$UnitTestsProject.csproj" package coverlet.collector

# Add references to all projects
dotnet add "tests/$UnitTestsProject/$UnitTestsProject.csproj" reference "src/$DomainProject/$DomainProject.csproj"
dotnet add "tests/$UnitTestsProject/$UnitTestsProject.csproj" reference "src/$ApplicationProject/$ApplicationProject.csproj"
dotnet add "tests/$UnitTestsProject/$UnitTestsProject.csproj" reference "src/$ServicesProject/$ServicesProject.csproj"
dotnet add "tests/$UnitTestsProject/$UnitTestsProject.csproj" reference "src/$InfrastructureProject/$InfrastructureProject.csproj"
dotnet add "tests/$UnitTestsProject/$UnitTestsProject.csproj" reference "src/$ApiProject/$ApiProject.csproj"

# 7. Create Integration Tests project
Write-Host "`nCreating Integration Tests project..." -ForegroundColor Yellow
$IntegrationTestsProject = "$FullSolutionName.IntegrationTests"
dotnet new xunit -n $IntegrationTestsProject -o "tests/$IntegrationTestsProject" -f net10.0

dotnet sln add "tests/$IntegrationTestsProject/$IntegrationTestsProject.csproj"

# Add test packages
dotnet add "tests/$IntegrationTestsProject/$IntegrationTestsProject.csproj" package FluentAssertions
dotnet add "tests/$IntegrationTestsProject/$IntegrationTestsProject.csproj" package Moq
dotnet add "tests/$IntegrationTestsProject/$IntegrationTestsProject.csproj" package Microsoft.AspNetCore.Mvc.Testing
dotnet add "tests/$IntegrationTestsProject/$IntegrationTestsProject.csproj" package coverlet.collector

# Add references
dotnet add "tests/$IntegrationTestsProject/$IntegrationTestsProject.csproj" reference "src/$ApiProject/$ApiProject.csproj"

# Create Directory.Build.props
Write-Host "`nCreating Directory.Build.props..." -ForegroundColor Yellow
@"
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <EnableNETAnalyzers>true</EnableNETAnalyzers>
    <AnalysisLevel>latest</AnalysisLevel>
  </PropertyGroup>
  
  <ItemGroup>
    <PackageReference Include="Microsoft.Extensions.Logging.Abstractions" Version="10.0.0" />
  </ItemGroup>
</Project>
"@ | Out-File -FilePath "Directory.Build.props" -Encoding UTF8

# Create .editorconfig
Write-Host "`nCreating .editorconfig..." -ForegroundColor Yellow
@"
root = true

[*]
charset = utf-8
insert_final_newline = true
trim_trailing_whitespace = true

[*.cs]
indent_style = space
indent_size = 4

# C# Code Style Rules
csharp_new_line_before_open_brace = all
csharp_new_line_before_else = true
csharp_new_line_before_catch = true
csharp_new_line_before_finally = true

# Naming Conventions
dotnet_naming_rule.interfaces_should_be_prefixed_with_i.severity = error
dotnet_naming_rule.interfaces_should_be_prefixed_with_i.symbols = interface
dotnet_naming_rule.interfaces_should_be_prefixed_with_i.style = begins_with_i

dotnet_naming_symbols.interface.applicable_kinds = interface
dotnet_naming_style.begins_with_i.required_prefix = I
dotnet_naming_style.begins_with_i.capitalization = pascal_case

[*.json]
indent_style = space
indent_size = 2

[*.yml]
indent_style = space
indent_size = 2
"@ | Out-File -FilePath ".editorconfig" -Encoding UTF8

# Create Dockerfile
Write-Host "`nCreating Dockerfile..." -ForegroundColor Yellow
@"
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Copy solution and project files
COPY ["$FullSolutionName.sln", "./"]
COPY ["src/$DomainProject/$DomainProject.csproj", "src/$DomainProject/"]
COPY ["src/$ApplicationProject/$ApplicationProject.csproj", "src/$ApplicationProject/"]
COPY ["src/$ServicesProject/$ServicesProject.csproj", "src/$ServicesProject/"]
COPY ["src/$InfrastructureProject/$InfrastructureProject.csproj", "src/$InfrastructureProject/"]
COPY ["src/$ApiProject/$ApiProject.csproj", "src/$ApiProject/"]

# Restore dependencies
RUN dotnet restore

# Copy everything else
COPY . .

# Build
WORKDIR /src/src/$ApiProject
RUN dotnet build -c Release -o /app/build

# Publish
FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

# Final stage
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
COPY --from=publish /app/publish .

# Environment variables
ENV ASPNETCORE_URLS=http://+:$Port
ENV ASPNETCORE_ENVIRONMENT=Production

EXPOSE $Port

ENTRYPOINT ["dotnet", "$ApiProject.dll"]
"@ | Out-File -FilePath "Dockerfile" -Encoding UTF8

# Create docker-compose.yml
Write-Host "`nCreating docker-compose.yml..." -ForegroundColor Yellow
@"
version: '3.8'

services:
  $($SolutionName.ToLower()):
    image: $($SolutionName.ToLower()):latest
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "$Port:$Port"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=Server=sql-server;Database=$($DomainName)DB;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True
    depends_on:
      - sql-server
      - redis
    networks:
      - eaterybook

  sql-server:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong@Passw0rd
    ports:
      - "1433:1433"
    networks:
      - eaterybook

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - eaterybook

networks:
  eaterybook:
    driver: bridge
"@ | Out-File -FilePath "docker-compose.yml" -Encoding UTF8

# Create README.md
Write-Host "`nCreating README.md..." -ForegroundColor Yellow
@"
# $FullSolutionName

$DomainName domain microservice for the EateryBook platform.

## Architecture

- **Domain:** $DomainName management
- **Tech Stack:** .NET 10, ASP.NET Core, Entity Framework Core
- **Database:** Azure SQL Database
- **Port:** $Port

## Quick Start

\`\`\`bash
# Restore dependencies
dotnet restore

# Build
dotnet build

# Run
dotnet run --project src/$ApiProject/$ApiProject.csproj

# Run tests
dotnet test

# Run with Docker
docker-compose up
\`\`\`

## Project Structure

\`\`\`
$FullSolutionName/
??? src/
?   ??? $DomainProject/           # Pure business logic
?   ??? $ApplicationProject/      # Orchestration layer
?   ??? $ServicesProject/         # Service adapters
?   ??? $InfrastructureProject/   # Infrastructure adapters
?   ??? $ApiProject/              # API + Startup
??? tests/
    ??? $UnitTestsProject/
    ??? $IntegrationTestsProject/
\`\`\`

## Team

- **Owner:** @eaterybook-platform/backend-$($DomainName.ToLower())-team
- **Tech Lead:** @lead-backend-engineer

## Links

- [Architecture Documentation](/docs/architecture.md)
- [API Documentation](http://localhost:$Port/swagger)
- [Sprint Board](https://github.com/orgs/eaterybook-platform/projects/1)
"@ | Out-File -FilePath "README.md" -Encoding UTF8

# Restore all projects
Write-Host "`nRestoring NuGet packages..." -ForegroundColor Yellow
dotnet restore

# Build solution
Write-Host "`nBuilding solution..." -ForegroundColor Yellow
dotnet build

Write-Host "`n? Solution created successfully!" -ForegroundColor Green
Write-Host "`nNext steps:" -ForegroundColor Cyan
Write-Host "1. cd $SolutionDir" -ForegroundColor White
Write-Host "2. Open in Visual Studio or Rider: $FullSolutionName.sln" -ForegroundColor White
Write-Host "3. Start coding!" -ForegroundColor White
Write-Host "`nAPI will run on: http://localhost:$Port" -ForegroundColor Yellow
```

### Bash Script (Linux/macOS)

Save as `create-eaterybook-service.sh`:

```bash
#!/bin/bash

# create-eaterybook-service.sh
# Creates a new EateryBook microservice with clean architecture

set -e

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
NC='\033[0m' # No Color

# Function to print colored output
print_info() {
    echo -e "${CYAN}$1${NC}"
}

print_success() {
    echo -e "${GREEN}$1${NC}"
}

print_warning() {
    echo -e "${YELLOW}$1${NC}"
}

print_error() {
    echo -e "${RED}$1${NC}"
}

# Check if required parameters are provided
if [ $# -ne 3 ]; then
    print_error "Usage: $0 <DomainName> <SolutionName> <Port>"
    print_info "Example: $0 User UserService 5001"
    exit 1
fi

DOMAIN_NAME=$1
SOLUTION_NAME=$2
PORT=$3

# Validate domain name
case $DOMAIN_NAME in
    User|Restaurant|Reservation|Notification|SearchIndexer)
        ;;
    *)
        print_error "Invalid domain name. Must be: User, Restaurant, Reservation, Notification, or SearchIndexer"
        exit 1
        ;;
esac

# Validate port
if ! [[ "$PORT" =~ ^[0-9]+$ ]] || [ "$PORT" -lt 5000 ] || [ "$PORT" -gt 6000 ]; then
    print_error "Port must be a number between 5000 and 6000"
    exit 1
fi

# Configuration
ROOT_NAMESPACE="EateryBook"
FULL_SOLUTION_NAME="${ROOT_NAMESPACE}.${SOLUTION_NAME}"
SOLUTION_DIR="eaterybook-$(echo $SOLUTION_NAME | tr '[:upper:]' '[:lower:]')"

print_success "Creating EateryBook $SOLUTION_NAME..."
print_info "Domain: $DOMAIN_NAME"
print_info "Port: $PORT"

# Create solution directory
mkdir -p "$SOLUTION_DIR"
cd "$SOLUTION_DIR"

# Create solution file
print_warning "\nCreating solution..."
dotnet new sln -n "$FULL_SOLUTION_NAME"

# Create src directory
mkdir -p src

# Project names
DOMAIN_PROJECT="${FULL_SOLUTION_NAME}.Domain"
APPLICATION_PROJECT="${FULL_SOLUTION_NAME}.Application"
SERVICES_PROJECT="${FULL_SOLUTION_NAME}.Services"
INFRASTRUCTURE_PROJECT="${FULL_SOLUTION_NAME}.Infrastructure"
API_PROJECT="${FULL_SOLUTION_NAME}.Api"
UNIT_TESTS_PROJECT="${FULL_SOLUTION_NAME}.UnitTests"
INTEGRATION_TESTS_PROJECT="${FULL_SOLUTION_NAME}.IntegrationTests"

# 1. Create Domain project
print_warning "\nCreating Domain project..."
dotnet new classlib -n "$DOMAIN_PROJECT" -o "src/$DOMAIN_PROJECT" -f net10.0

# Create Domain folders
mkdir -p "src/$DOMAIN_PROJECT"/{Entities,ValueObjects,Rules,Exceptions}
rm -f "src/$DOMAIN_PROJECT/Class1.cs"

dotnet sln add "src/$DOMAIN_PROJECT/$DOMAIN_PROJECT.csproj"

# 2. Create Application project
print_warning "\nCreating Application project..."
dotnet new classlib -n "$APPLICATION_PROJECT" -o "src/$APPLICATION_PROJECT" -f net10.0

mkdir -p "src/$APPLICATION_PROJECT"/{Interfaces,Orchestrators,Validators}
rm -f "src/$APPLICATION_PROJECT/Class1.cs"

dotnet sln add "src/$APPLICATION_PROJECT/$APPLICATION_PROJECT.csproj"
dotnet add "src/$APPLICATION_PROJECT/$APPLICATION_PROJECT.csproj" reference "src/$DOMAIN_PROJECT/$DOMAIN_PROJECT.csproj"

# 3. Create Services project
print_warning "\nCreating Services adapter project..."
dotnet new classlib -n "$SERVICES_PROJECT" -o "src/$SERVICES_PROJECT" -f net10.0

mkdir -p "src/$SERVICES_PROJECT"/{DTOs,Implementations}
rm -f "src/$SERVICES_PROJECT/Class1.cs"

dotnet sln add "src/$SERVICES_PROJECT/$SERVICES_PROJECT.csproj"
dotnet add "src/$SERVICES_PROJECT/$SERVICES_PROJECT.csproj" reference "src/$APPLICATION_PROJECT/$APPLICATION_PROJECT.csproj"
dotnet add "src/$SERVICES_PROJECT/$SERVICES_PROJECT.csproj" reference "src/$DOMAIN_PROJECT/$DOMAIN_PROJECT.csproj"

# 4. Create Infrastructure project
print_warning "\nCreating Infrastructure adapter project..."
dotnet new classlib -n "$INFRASTRUCTURE_PROJECT" -o "src/$INFRASTRUCTURE_PROJECT" -f net10.0

mkdir -p "src/$INFRASTRUCTURE_PROJECT"/Persistence/{Context,Repositories,Configurations}
mkdir -p "src/$INFRASTRUCTURE_PROJECT"/{Messaging,Caching,DTOs}
rm -f "src/$INFRASTRUCTURE_PROJECT/Class1.cs"

dotnet sln add "src/$INFRASTRUCTURE_PROJECT/$INFRASTRUCTURE_PROJECT.csproj"
dotnet add "src/$INFRASTRUCTURE_PROJECT/$INFRASTRUCTURE_PROJECT.csproj" reference "src/$APPLICATION_PROJECT/$APPLICATION_PROJECT.csproj"
dotnet add "src/$INFRASTRUCTURE_PROJECT/$INFRASTRUCTURE_PROJECT.csproj" reference "src/$DOMAIN_PROJECT/$DOMAIN_PROJECT.csproj"

# Add EF Core packages
dotnet add "src/$INFRASTRUCTURE_PROJECT/$INFRASTRUCTURE_PROJECT.csproj" package Microsoft.EntityFrameworkCore.SqlServer
dotnet add "src/$INFRASTRUCTURE_PROJECT/$INFRASTRUCTURE_PROJECT.csproj" package Microsoft.EntityFrameworkCore.Design

# 5. Create API project
print_warning "\nCreating API project..."
dotnet new webapi -n "$API_PROJECT" -o "src/$API_PROJECT" -f net10.0

mkdir -p "src/$API_PROJECT"/{Controllers,Middleware,Workers}
rm -f "src/$API_PROJECT/WeatherForecast.cs"
rm -f "src/$API_PROJECT/Controllers/WeatherForecastController.cs"

dotnet sln add "src/$API_PROJECT/$API_PROJECT.csproj"
dotnet add "src/$API_PROJECT/$API_PROJECT.csproj" reference "src/$APPLICATION_PROJECT/$APPLICATION_PROJECT.csproj"
dotnet add "src/$API_PROJECT/$API_PROJECT.csproj" reference "src/$SERVICES_PROJECT/$SERVICES_PROJECT.csproj"
dotnet add "src/$API_PROJECT/$API_PROJECT.csproj" reference "src/$INFRASTRUCTURE_PROJECT/$INFRASTRUCTURE_PROJECT.csproj"

# Create tests directory
mkdir -p tests

# 6. Create Unit Tests project
print_warning "\nCreating Unit Tests project..."
dotnet new xunit -n "$UNIT_TESTS_PROJECT" -o "tests/$UNIT_TESTS_PROJECT" -f net10.0

dotnet sln add "tests/$UNIT_TESTS_PROJECT/$UNIT_TESTS_PROJECT.csproj"

dotnet add "tests/$UNIT_TESTS_PROJECT/$UNIT_TESTS_PROJECT.csproj" package FluentAssertions
dotnet add "tests/$UNIT_TESTS_PROJECT/$UNIT_TESTS_PROJECT.csproj" package Moq
dotnet add "tests/$UNIT_TESTS_PROJECT/$UNIT_TESTS_PROJECT.csproj" package coverlet.collector

dotnet add "tests/$UNIT_TESTS_PROJECT/$UNIT_TESTS_PROJECT.csproj" reference "src/$DOMAIN_PROJECT/$DOMAIN_PROJECT.csproj"
dotnet add "tests/$UNIT_TESTS_PROJECT/$UNIT_TESTS_PROJECT.csproj" reference "src/$APPLICATION_PROJECT/$APPLICATION_PROJECT.csproj"
dotnet add "tests/$UNIT_TESTS_PROJECT/$UNIT_TESTS_PROJECT.csproj" reference "src/$SERVICES_PROJECT/$SERVICES_PROJECT.csproj"
dotnet add "tests/$UNIT_TESTS_PROJECT/$UNIT_TESTS_PROJECT.csproj" reference "src/$INFRASTRUCTURE_PROJECT/$INFRASTRUCTURE_PROJECT.csproj"
dotnet add "tests/$UNIT_TESTS_PROJECT/$UNIT_TESTS_PROJECT.csproj" reference "src/$API_PROJECT/$API_PROJECT.csproj"

# 7. Create Integration Tests project
print_warning "\nCreating Integration Tests project..."
dotnet new xunit -n "$INTEGRATION_TESTS_PROJECT" -o "tests/$INTEGRATION_TESTS_PROJECT" -f net10.0

dotnet sln add "tests/$INTEGRATION_TESTS_PROJECT/$INTEGRATION_TESTS_PROJECT.csproj"

dotnet add "tests/$INTEGRATION_TESTS_PROJECT/$INTEGRATION_TESTS_PROJECT.csproj" package FluentAssertions
dotnet add "tests/$INTEGRATION_TESTS_PROJECT/$INTEGRATION_TESTS_PROJECT.csproj" package Moq
dotnet add "tests/$INTEGRATION_TESTS_PROJECT/$INTEGRATION_TESTS_PROJECT.csproj" package Microsoft.AspNetCore.Mvc.Testing
dotnet add "tests/$INTEGRATION_TESTS_PROJECT/$INTEGRATION_TESTS_PROJECT.csproj" package coverlet.collector

dotnet add "tests/$INTEGRATION_TESTS_PROJECT/$INTEGRATION_TESTS_PROJECT.csproj" reference "src/$ApiProject/$ApiProject.csproj"

# Create Directory.Build.props
print_warning "\nCreating Directory.Build.props..."
cat > Directory.Build.props << 'EOFPROPS'
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <EnableNETAnalyzers>true</EnableNETAnalyzers>
    <AnalysisLevel>latest</AnalysisLevel>
  </PropertyGroup>
  
  <ItemGroup>
    <PackageReference Include="Microsoft.Extensions.Logging.Abstractions" Version="10.0.0" />
  </ItemGroup>
</Project>
EOFPROPS

# Create .editorconfig
print_warning "\nCreating .editorconfig..."
cat > .editorconfig << 'EOFEDITOR'
root = true

[*]
charset = utf-8
insert_final_newline = true
trim_trailing_whitespace = true

[*.cs]
indent_style = space
indent_size = 4

# C# Code Style Rules
csharp_new_line_before_open_brace = all
csharp_new_line_before_else = true
csharp_new_line_before_catch = true
csharp_new_line_before_finally = true

# Naming Conventions
dotnet_naming_rule.interfaces_should_be_prefixed_with_i.severity = error
dotnet_naming_rule.interfaces_should_be_prefixed_with_i.symbols = interface
dotnet_naming_rule.interfaces_should_be_prefixed_with_i.style = begins_with_i

dotnet_naming_symbols.interface.applicable_kinds = interface
dotnet_naming_style.begins_with_i.required_prefix = I
dotnet_naming_style.begins_with_i.capitalization = pascal_case

[*.json]
indent_style = space
indent_size = 2

[*.yml]
indent_style = space
indent_size = 2
EOFEDITOR

# Create Dockerfile
print_warning "\nCreating Dockerfile..."
cat > Dockerfile << EOFDOCKER
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Copy solution and project files
COPY ["${FULL_SOLUTION_NAME}.sln", "./"]
COPY ["src/${DOMAIN_PROJECT}/${DOMAIN_PROJECT}.csproj", "src/${DOMAIN_PROJECT}/"]
COPY ["src/${APPLICATION_PROJECT}/${APPLICATION_PROJECT}.csproj", "src/${APPLICATION_PROJECT}/"]
COPY ["src/${SERVICES_PROJECT}/${SERVICES_PROJECT}.csproj", "src/${SERVICES_PROJECT}/"]
COPY ["src/${INFRASTRUCTURE_PROJECT}/${INFRASTRUCTURE_PROJECT}.csproj", "src/${INFRASTRUCTURE_PROJECT}/"]
COPY ["src/${API_PROJECT}/${API_PROJECT}.csproj", "src/${API_PROJECT}/"]

# Restore dependencies
RUN dotnet restore

# Copy everything else
COPY . .

# Build
WORKDIR /src/src/${API_PROJECT}
RUN dotnet build -c Release -o /app/build

# Publish
FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

# Final stage
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
COPY --from=publish /app/publish .

# Environment variables
ENV ASPNETCORE_URLS=http://+:${PORT}
ENV ASPNETCORE_ENVIRONMENT=Production

EXPOSE ${PORT}

ENTRYPOINT ["dotnet", "${API_PROJECT}.dll"]
EOFDOCKER

# Create docker-compose.yml
print_warning "\nCreating docker-compose.yml..."
SOLUTION_NAME_LOWER=$(echo $SOLUTION_NAME | tr '[:upper:]' '[:lower:]')
cat > docker-compose.yml << EOFCOMPOSE
version: '3.8'

services:
  ${SOLUTION_NAME_LOWER}:
    image: ${SOLUTION_NAME_LOWER}:latest
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "${PORT}:${PORT}"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=Server=sql-server;Database=${DOMAIN_NAME}DB;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True
    depends_on:
      - sql-server
      - redis
    networks:
      - eaterybook

  sql-server:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong@Passw0rd
    ports:
      - "1433:1433"
    networks:
      - eaterybook

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - eaterybook

networks:
  eaterybook:
    driver: bridge
EOFCOMPOSE

# Create README.md
print_warning "\nCreating README.md..."
cat > README.md << EOFREADME
# ${FULL_SOLUTION_NAME}

${DOMAIN_NAME} domain microservice for the EateryBook platform.

## Architecture

- **Domain:** ${DOMAIN_NAME} management
- **Tech Stack:** .NET 10, ASP.NET Core, Entity Framework Core
- **Database:** Azure SQL Database
- **Port:** ${PORT}

## Quick Start

\`\`\`bash
# Restore dependencies
dotnet restore

# Build
dotnet build

# Run
dotnet run --project src/${API_PROJECT}/${API_PROJECT}.csproj

# Run tests
dotnet test

# Run with Docker
docker-compose up
\`\`\`

## Project Structure

\`\`\`
${FULL_SOLUTION_NAME}/
??? src/
?   ??? ${DOMAIN_PROJECT}/           # Pure business logic
?   ??? ${APPLICATION_PROJECT}/      # Orchestration layer
?   ??? ${SERVICES_PROJECT}/         # Service adapters
?   ??? ${INFRASTRUCTURE_PROJECT}/   # Infrastructure adapters
?   ??? ${API_PROJECT}/              # API + Startup
??? tests/
    ??? ${UNIT_TESTS_PROJECT}/
    ??? ${INTEGRATION_TESTS_PROJECT}/
\`\`\`

## Team

- **Owner:** @eaterybook-platform/backend-${DOMAIN_NAME,,}-team
- **Tech Lead:** @lead-backend-engineer

## Links

- [Architecture Documentation](/docs/architecture.md)
- [API Documentation](http://localhost:${PORT}/swagger)
- [Sprint Board](https://github.com/orgs/eaterybook-platform/projects/1)
EOFREADME

# Restore all projects
print_warning "\nRestoring NuGet packages..."
dotnet restore

# Build solution
print_warning "\nBuilding solution..."
dotnet build

print_success "\n? Solution created successfully!"
print_info "\nNext steps:"
print_info "1. cd $SOLUTION_DIR"
print_info "2. Open in Visual Studio or Rider: ${FULL_SOLUTION_NAME}.sln"
print_info "3. Start coding!"
print_warning "\nAPI will run on: http://localhost:${PORT}"
```

Make the script executable:
```bash
chmod +x create-eaterybook-service.sh
```

---

## Usage Examples

### Create User Service

**Windows (PowerShell):**
```powershell
.\Create-EateryBookService.ps1 -DomainName User -SolutionName UserService -Port 5001
```

**Linux/macOS (Bash):**
```bash
./create-eaterybook-service.sh User UserService 5001
```

### Create Restaurant Service

**Windows:**
```powershell
.\Create-EateryBookService.ps1 -DomainName Restaurant -SolutionName RestaurantService -Port 5002
```

**Linux/macOS:**
```bash
./create-eaterybook-service.sh Restaurant RestaurantService 5002
```

### Create Reservation Service

**Windows:**
```powershell
.\Create-EateryBookService.ps1 -DomainName Reservation -SolutionName ReservationService -Port 5003
```

**Linux/macOS:**
```bash
./create-eaterybook-service.sh Reservation ReservationService 5003
```

---

## Project Dependencies

### Diagram

```mermaid
graph TB
    subgraph Tests["Test Projects"]
        UnitTests["Unit Tests<br/>EateryBook.UserService.UnitTests"]
        IntTests["Integration Tests<br/>EateryBook.UserService.IntegrationTests"]
    end
    
    subgraph Api["API Layer"]
        ApiProject["API Project<br/>EateryBook.UserService.Api<br/>• Controllers<br/>• Middleware<br/>• Program.cs"]
    end
    
    subgraph Adapters["Adapter Layers"]
        Services["Services Adapter<br/>EateryBook.UserService.Services<br/>• Business Logic<br/>• Service DTOs"]
        
        Infrastructure["Infrastructure Adapter<br/>EateryBook.UserService.Infrastructure<br/>• EF Core Context<br/>• Repositories<br/>• External APIs"]
    end
    
    subgraph Core["Core Layers"]
        Application["Application Layer<br/>EateryBook.UserService.Application<br/>• Interfaces<br/>• Orchestrators<br/>• Validators"]
        
        Domain["Domain Layer<br/>EateryBook.UserService.Domain<br/>• Entities<br/>• Value Objects<br/>• Business Rules<br/>• ? NO DEPENDENCIES"]
    end
    
    subgraph External["External NuGet Packages"]
        EF["EntityFrameworkCore<br/>SqlServer + Design"]
        Validation["FluentValidation"]
        Swagger["Swashbuckle.AspNetCore"]
        Identity["Microsoft.AspNetCore.Identity"]
        JWT["JwtBearer"]
    end
    
    UnitTests -.->|Tests| Domain
    UnitTests -.->|Tests| Application
    UnitTests -.->|Tests| Services
    UnitTests -.->|Tests| Infrastructure
    
    IntTests -.->|Tests| ApiProject
    
    ApiProject --> Application
    ApiProject --> Services
    ApiProject --> Infrastructure
    ApiProject --> Swagger
    ApiProject --> Identity
    ApiProject --> JWT
    
    Services --> Application
    Services --> Domain
    Services --> Validation
    
    Infrastructure --> Application
    Infrastructure --> Domain
    Infrastructure --> EF
    
    Application --> Domain
    
    style Domain fill:#c8e6c9,stroke:#4caf50,stroke-width:4px
    style Application fill:#e3f2fd
    style Services fill:#e8f5e9
    style Infrastructure fill:#f3e5f5
    style ApiProject fill:#fff3e0
    style Tests fill:#fce4ec
    style External fill:#ffebee
    
    classDef noDeps fill:#c8e6c9,stroke:#4caf50,stroke-width:4px
    class Domain noDeps
```

**Dependency Rules:**

1. **Domain Layer (Zero Dependencies)**
   ```xml
   <!-- EateryBook.UserService.Domain.csproj -->
   <ItemGroup>
     <!-- NO external dependencies except .NET Base Class Library -->
   </ItemGroup>
   ```

2. **Application Layer (Depends on Domain only)**
   ```xml
   <!-- EateryBook.UserService.Application.csproj -->
   <ItemGroup>
     <ProjectReference Include="..\EateryBook.UserService.Domain\EateryBook.UserService.Domain.csproj" />
   </ItemGroup>
   ```

3. **Services Adapter (Depends on Application + Domain)**
   ```xml
   <!-- EateryBook.UserService.Services.csproj -->
   <ItemGroup>
     <ProjectReference Include="..\EateryBook.UserService.Application\EateryBook.UserService.Application.csproj" />
     <ProjectReference Include="..\EateryBook.UserService.Domain\EateryBook.UserService.Domain.csproj" />
     <PackageReference Include="FluentValidation" Version="11.9.0" />
   </ItemGroup>
   ```

4. **Infrastructure Adapter (Depends on Application + Domain)**
   ```xml
   <!-- EateryBook.UserService.Infrastructure.csproj -->
   <ItemGroup>
     <ProjectReference Include="..\EateryBook.UserService.Application\EateryBook.UserService.Application.csproj" />
     <ProjectReference Include="..\EateryBook.UserService.Domain\EateryBook.UserService.Domain.csproj" />
     <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.0" />
   </ItemGroup>
   ```

5. **API Layer (Depends on ALL layers)**
   ```xml
   <!-- EateryBook.UserService.Api.csproj -->
   <ItemGroup>
     <ProjectReference Include="..\EateryBook.UserService.Application\EateryBook.UserService.Application.csproj" />
     <ProjectReference Include="..\EateryBook.UserService.Services\EateryBook.UserService.Services.csproj" />
     <ProjectReference Include="..\EateryBook.UserService.Infrastructure\EateryBook.UserService.Infrastructure.csproj" />
   </ItemGroup>
   ```

### Package Dependencies

**Domain Project:**
- No external dependencies (pure business logic)

**Application Project:**
- Domain project reference
- `Microsoft.Extensions.Logging.Abstractions`

**Services Project:**
- Domain project reference
- Application project reference
- `FluentValidation`
- `AutoMapper`

**Infrastructure Project:**
- Domain project reference
- Application project reference
- `Microsoft.EntityFrameworkCore.SqlServer`
- `Microsoft.EntityFrameworkCore.Design`
- `Azure.Identity`
- `Azure.Messaging.ServiceBus`
- `StackExchange.Redis`

**API Project:**
- All project references
- `Swashbuckle.AspNetCore` (Swagger)
- `Microsoft.AspNetCore.Authentication.JwtBearer`
- `Serilog.AspNetCore`

---

## Configuration Files

### appsettings.json Template

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=EateryBook_Users;User Id=sa;Password=YourPassword;TrustServerCertificate=True"
  },
  "Redis": {
    "ConnectionString": "localhost:6379"
  },
  "ServiceBus": {
    "ConnectionString": ""
  },
  "JwtSettings": {
    "Secret": "",
    "Issuer": "https://api.eaterybook.com",
    "Audience": "https://api.eaterybook.com",
    "ExpiryMinutes": 15
  },
  "AllowedHosts": "*"
}
```

---

## Development Tools

### Required

- .NET SDK 10.0+
- Visual Studio 2022 17.12+ OR JetBrains Rider 2024.3+
- Git 2.40+
- Docker Desktop

### Recommended Extensions

**Visual Studio:**
- ReSharper (optional)
- CodeMaid
- GhostDoc

**VS Code:**
- C# Dev Kit
- NuGet Gallery
- Docker
- REST Client

---

## Next Steps

1. ? Run creation script
2. ? Implement Domain entities
3. ? Create Application interfaces
4. ? Implement Service adapters
5. ? Implement Infrastructure adapters
6. ? Create API controllers
7. ? Write unit tests
8. ? Write integration tests
9. ? Configure CI/CD

---

**Document Version:** 1.0  
**Last Updated:** February 8, 2026  
**Next Review:** March 8, 2026  
**Owner:** Lead Backend Engineer

---

**End of .NET 10 Solution Creation Guide**
