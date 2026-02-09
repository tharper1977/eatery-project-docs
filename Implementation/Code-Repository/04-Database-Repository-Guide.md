# Database Repository Creation Guide
## EateryBook Platform - SQL Server DACPAC Projects

**Version:** 1.0  
**Last Updated:** February 8, 2026  
**Owner:** Lead Database Engineer  
**Audience:** Database Engineers, Backend Engineers

---

## ?? Prerequisites

### Required Tools

| Tool | Version | Purpose |
|------|---------|---------|
| **SQL Server Management Studio** | 19.x+ | Database management |
| **Azure Data Studio** | Latest | Cross-platform DB tool |
| **SQL Server Data Tools** | Latest | DACPAC project development |
| **Visual Studio 2022** | 17.12+ | DACPAC project IDE |
| **.NET SDK** | 10.0+ | Build DACPAC projects |
| **sqlpackage** | Latest | Command-line DACPAC tool |

### Install sqlpackage

```bash
# Windows (via Winget)
winget install Microsoft.SqlPackage

# macOS/Linux
dotnet tool install -g microsoft.sqlpackage
```

---

## Repository Structure

### Visual Overview

```mermaid
graph TB
    subgraph DatabaseRepo["eaterybook-database Repository"]
        Solution["EateryBook.Database.sln"]
        
        subgraph UserDB["User Database"]
            UserProj["EateryBook.UserDatabase.sqlproj"]
            UserTables["Tables/"]
            UserSPs["StoredProcedures/"]
            UserViews["Views/"]
            UserFuncs["Functions/"]
            UserSec["Security/"]
        end
        
        subgraph RestaurantDB["Restaurant Database"]
            RestProj["EateryBook.RestaurantDatabase.sqlproj"]
            RestTables["Tables/"]
            RestSPs["StoredProcedures/"]
            RestViews["Views/"]
            RestFuncs["Functions/"]
            RestSec["Security/"]
        end
        
        subgraph ReservationDB["Reservation Database"]
            ResProj["EateryBook.ReservationDatabase.sqlproj"]
            ResTables["Tables/"]
            ResSPs["StoredProcedures/"]
            ResViews["Views/"]
            ResFuncs["Functions/"]
            ResSec["Security/"]
        end
        
        subgraph Migrations["Migrations"]
            MigScripts["Scripts/"]
            MigReadme["README.md"]
        end
        
        subgraph GitHub["GitHub Configuration"]
            Workflows[".github/workflows/"]
            DeployYML["deploy-database.yml"]
        end
        
        Solution --> UserProj
        Solution --> RestProj
        Solution --> ResProj
        
        UserProj --> UserTables
        UserProj --> UserSPs
        UserProj --> UserViews
        UserProj --> UserFuncs
        UserProj --> UserSec
        
        RestProj --> RestTables
        RestProj --> RestSPs
        RestProj --> RestViews
        RestProj --> RestFuncs
        RestProj --> RestSec
        
        ResProj --> ResTables
        ResProj --> ResSPs
        ResProj --> ResViews
        ResProj --> ResFuncs
        ResProj --> ResSec
        
        Migrations --> MigScripts
        Migrations --> MigReadme
        
        Workflows --> DeployYML
    end
    
    style UserDB fill:#e8f5e9
    style RestaurantDB fill:#fff3e0
    style ReservationDB fill:#f3e5f5
    style Migrations fill:#e1f5fe
    style GitHub fill:#fff9c4
```

### Directory Tree

```
eaterybook-database/
?
??? EateryBook.UserDatabase/                   # User domain database
?   ??? Tables/
?   ?   ??? Users.sql
?   ?   ??? UserProfiles.sql
?   ?   ??? UserPreferences.sql
?   ?   ??? UserOAuthProviders.sql
?   ?   ??? UserLoginHistory.sql
?   ??? StoredProcedures/
?   ?   ??? usp_GetUserById.sql
?   ?   ??? usp_CreateUser.sql
?   ?   ??? usp_UpdateUserProfile.sql
?   ??? Views/
?   ?   ??? vw_ActiveUsers.sql
?   ??? Functions/
?   ?   ??? fn_IsUserActive.sql
?   ??? Security/
?   ?   ??? UserSchema.sql
?   ??? EateryBook.UserDatabase.sqlproj
?
??? EateryBook.RestaurantDatabase/             # Restaurant domain database
?   ??? Tables/
?   ?   ??? Restaurants.sql
?   ?   ??? Tables.sql
?   ?   ??? RestaurantOperatingHours.sql
?   ?   ??? RestaurantCuisines.sql
?   ?   ??? RestaurantPhotos.sql
?   ??? StoredProcedures/
?   ?   ??? usp_GetRestaurantById.sql
?   ?   ??? usp_CreateRestaurant.sql
?   ?   ??? usp_GetRestaurantsByLocation.sql
?   ??? Views/
?   ?   ??? vw_ActiveRestaurants.sql
?   ??? Functions/
?   ?   ??? fn_CalculateDistance.sql
?   ?   ??? fn_IsRestaurantOpen.sql
?   ??? EateryBook.RestaurantDatabase.sqlproj
?
??? EateryBook.ReservationDatabase/            # Reservation domain database
?   ??? Tables/
?   ?   ??? Reservations.sql
?   ?   ??? ReservationHistory.sql
?   ?   ??? NotificationSchedule.sql
?   ?   ??? NotificationLog.sql
?   ??? StoredProcedures/
?   ?   ??? usp_GetAvailableTimeSlots.sql
?   ?   ??? usp_CreateReservation.sql
?   ?   ??? usp_ModifyReservation.sql
?   ?   ??? usp_CancelReservation.sql
?   ??? Views/
?   ?   ??? vw_UpcomingReservations.sql
?   ??? Functions/
?   ?   ??? fn_GenerateConfirmationNumber.sql
?   ??? EateryBook.ReservationDatabase.sqlproj
?
??? Migrations/                                 # Migration scripts
?   ??? Scripts/
?       ??? 001_CreateUserTables.sql
?       ??? 002_CreateRestaurantTables.sql
?       ??? 003_CreateReservationTables.sql
?       ??? README.md
?
??? .github/workflows/
?   ??? deploy-database.yml
?
??? README.md
??? eaterybook-database.sln
```

---

## Naming Conventions

### Database Objects

```yaml
Tables: PascalCase, Plural
  Examples: Users, Restaurants, Reservations

Columns: PascalCase, Singular
  Examples: UserId, FirstName, Email
  
Primary Keys: PK_{TableName}
  Examples: PK_Users, PK_Restaurants

Foreign Keys: FK_{TableName}_{ReferencedTable}_{ColumnName}
  Examples: FK_Reservations_Users_UserId

Indexes: IX_{TableName}_{ColumnName(s)}
  Examples: IX_Users_Email, IX_Restaurants_Location

Unique Constraints: UQ_{TableName}_{ColumnName(s)}
  Examples: UQ_Users_Email

Stored Procedures: usp_{Action}{Entity}
  Examples: usp_GetUserById, usp_CreateReservation

Views: vw_{Description}
  Examples: vw_ActiveUsers, vw_UpcomingReservations

Functions: fn_{Description}
  Examples: fn_CalculateDistance, fn_IsRestaurantOpen

Schemas: Domain name (User, Restaurant, Reservation)
```

---

## Creation Script

### PowerShell Script

```powershell
<#
.SYNOPSIS
    Creates EateryBook database repository with 3 DACPAC projects
.DESCRIPTION
    Scaffolds database repository with User, Restaurant, and Reservation databases
.EXAMPLE
    .\Create-EateryBookDatabase.ps1
#>

$SolutionName = "eaterybook-database"

Write-Host "Creating EateryBook Database Repository..." -ForegroundColor Green

# Create root directory
New-Item -ItemType Directory -Force -Path $SolutionName | Out-Null
Set-Location $SolutionName

# Create solution file
dotnet new sln -n EateryBook.Database

# Database projects
$Projects = @(
    @{ Name = "EateryBook.UserDatabase"; Description = "User domain database" },
    @{ Name = "EateryBook.RestaurantDatabase"; Description = "Restaurant domain database" },
    @{ Name = "EateryBook.ReservationDatabase"; Description = "Reservation domain database" }
)

foreach ($Project in $Projects) {
    $ProjectName = $Project.Name
    $ProjectPath = $ProjectName
    
    Write-Host "`nCreating $ProjectName..." -ForegroundColor Yellow
    
    # Create project directory
    New-Item -ItemType Directory -Force -Path $ProjectPath | Out-Null
    
    # Create folder structure
    New-Item -ItemType Directory -Force -Path "$ProjectPath/Tables" | Out-Null
    New-Item -ItemType Directory -Force -Path "$ProjectPath/StoredProcedures" | Out-Null
    New-Item -ItemType Directory -Force -Path "$ProjectPath/Views" | Out-Null
    New-Item -ItemType Directory -Force -Path "$ProjectPath/Functions" | Out-Null
    New-Item -ItemType Directory -Force -Path "$ProjectPath/Security" | Out-Null
    
    # Create .sqlproj file (SQL Server Database Project)
    $SqlProjContent = @"
<?xml version="1.0" encoding="utf-8"?>
<Project DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003" ToolsVersion="4.0">
  <PropertyGroup>
    <Configuration Condition=" '`$(Configuration)' == '' ">Debug</Configuration>
    <Platform Condition=" '`$(Platform)' == '' ">AnyCPU</Platform>
    <Name>$ProjectName</Name>
    <SchemaVersion>2.0</SchemaVersion>
    <ProjectVersion>4.1</ProjectVersion>
    <ProjectGuid>{$(New-Guid)}</ProjectGuid>
    <DSP>Microsoft.Data.Tools.Schema.Sql.Sql160DatabaseSchemaProvider</DSP>
    <OutputType>Database</OutputType>
    <RootPath>
    </RootPath>
    <RootNamespace>$ProjectName</RootNamespace>
    <AssemblyName>$ProjectName</AssemblyName>
    <ModelCollation>1033, CI</ModelCollation>
    <DefaultFileStructure>BySchemaAndSchemaType</DefaultFileStructure>
    <DeployToDatabase>True</DeployToDatabase>
    <TargetFrameworkVersion>v4.7.2</TargetFrameworkVersion>
    <TargetLanguage>CS</TargetLanguage>
    <AppDesignerFolder>Properties</AppDesignerFolder>
    <SqlServerVerification>False</SqlServerVerification>
    <IncludeCompositeObjects>True</IncludeCompositeObjects>
    <TargetDatabaseSet>True</TargetDatabaseSet>
  </PropertyGroup>
  <PropertyGroup Condition=" '`$(Configuration)|`$(Platform)' == 'Release|AnyCPU' ">
    <OutputPath>bin\Release\</OutputPath>
    <BuildScriptName>`$(MSBuildProjectName).sql</BuildScriptName>
    <TreatWarningsAsErrors>False</TreatWarningsAsErrors>
    <DebugType>pdbonly</DebugType>
    <Optimize>true</Optimize>
    <DefineDebug>false</DefineDebug>
    <DefineTrace>true</DefineTrace>
    <ErrorReport>prompt</ErrorReport>
    <WarningLevel>4</WarningLevel>
  </PropertyGroup>
  <PropertyGroup Condition=" '`$(Configuration)|`$(Platform)' == 'Debug|AnyCPU' ">
    <OutputPath>bin\Debug\</OutputPath>
    <BuildScriptName>`$(MSBuildProjectName).sql</BuildScriptName>
    <TreatWarningsAsErrors>false</TreatWarningsAsErrors>
    <DebugSymbols>true</DebugSymbols>
    <DebugType>full</DebugType>
    <Optimize>false</Optimize>
    <DefineDebug>true</DefineDebug>
    <DefineTrace>true</DefineTrace>
    <ErrorReport>prompt</ErrorReport>
    <WarningLevel>4</WarningLevel>
  </PropertyGroup>
  <PropertyGroup>
    <VisualStudioVersion Condition="'`$(VisualStudioVersion)' == ''">11.0</VisualStudioVersion>
    <SSDTExists Condition="Exists('`$(MSBuildExtensionsPath)\Microsoft\VisualStudio\v`$(VisualStudioVersion)\SSDT\Microsoft.Data.Tools.Schema.SqlTasks.targets')">True</SSDTExists>
    <VisualStudioVersion Condition="'`$(SSDTExists)' == ''">11.0</VisualStudioVersion>
  </PropertyGroup>
  <Import Condition="'`$(SQLDBExtensionsRefPath)' != ''" Project="`$(SQLDBExtensionsRefPath)\Microsoft.Data.Tools.Schema.SqlTasks.targets" />
  <Import Condition="'`$(SQLDBExtensionsRefPath)' == ''" Project="`$(MSBuildExtensionsPath)\Microsoft\VisualStudio\v`$(VisualStudioVersion)\SSDT\Microsoft.Data.Tools.Schema.SqlTasks.targets" />
  <ItemGroup>
    <Folder Include="Properties" />
    <Folder Include="Tables\" />
    <Folder Include="StoredProcedures\" />
    <Folder Include="Views\" />
    <Folder Include="Functions\" />
    <Folder Include="Security\" />
  </ItemGroup>
</Project>
"@
    
    $SqlProjContent | Out-File -FilePath "$ProjectPath/$ProjectName.sqlproj" -Encoding UTF8
    
    # Add project to solution
    dotnet sln add "$ProjectPath/$ProjectName.sqlproj"
}

# Create Migrations directory
New-Item -ItemType Directory -Force -Path "Migrations/Scripts" | Out-Null

# Create migration template
@"
# EateryBook Database Migrations

## Migration Script Naming Convention

\`\`\`
{Number}_{Description}.sql

Examples:
001_CreateUserTables.sql
002_CreateRestaurantTables.sql
003_CreateReservationTables.sql
004_AddUserPhoneNumber.sql
\`\`\`

## Running Migrations

\`\`\`bash
# Using sqlcmd
sqlcmd -S localhost -d EateryBook_Users -i 001_CreateUserTables.sql

# Using Azure Data Studio
# File > Open File > Execute
\`\`\`

## Migration Template

\`\`\`sql
/*
Migration: {Number}_{Description}
Date: {Date}
Author: {Author}
Description: {Description}
*/

BEGIN TRANSACTION;

-- Migration code here

COMMIT TRANSACTION;
\`\`\`
"@ | Out-File -FilePath "Migrations/README.md" -Encoding UTF8

# Create main README
@"
# EateryBook Database Repository

SQL Server database projects (DACPAC) for EateryBook platform.

## Projects

1. **EateryBook.UserDatabase** - User domain database
2. **EateryBook.RestaurantDatabase** - Restaurant domain database
3. **EateryBook.ReservationDatabase** - Reservation domain database

## Prerequisites

- SQL Server 2022 or Azure SQL Database
- SQL Server Data Tools (SSDT)
- Visual Studio 2022 with database workload
- sqlpackage CLI tool

## Build DACPAC

\`\`\`bash
# Build all projects
dotnet build

# Build specific project
msbuild EateryBook.UserDatabase/EateryBook.UserDatabase.sqlproj /p:Configuration=Release
\`\`\`

## Deploy DACPAC

\`\`\`bash
# Deploy User Database
sqlpackage /Action:Publish \
  /SourceFile:EateryBook.UserDatabase/bin/Release/EateryBook.UserDatabase.dacpac \
  /TargetConnectionString:"Server=localhost;Database=EateryBook_Users;User Id=sa;Password=YourPassword;"

# Deploy Restaurant Database
sqlpackage /Action:Publish \
  /SourceFile:EateryBook.RestaurantDatabase/bin/Release/EateryBook.RestaurantDatabase.dacpac \
  /TargetConnectionString:"Server=localhost;Database=EateryBook_Restaurants;User Id=sa;Password=YourPassword;"

# Deploy Reservation Database
sqlpackage /Action:Publish \
  /SourceFile:EateryBook.ReservationDatabase/bin/Release/EateryBook.ReservationDatabase.dacpac \
  /TargetConnectionString:"Server=localhost;Database=EateryBook_Reservations;User Id=sa;Password=YourPassword;"
\`\`\`

## Naming Conventions

- **Tables:** PascalCase, Plural (e.g., \`Users\`, \`Restaurants\`)
- **Columns:** PascalCase, Singular (e.g., \`UserId\`, \`FirstName\`)
- **Stored Procedures:** \`usp_{Action}{Entity}\` (e.g., \`usp_GetUserById\`)
- **Views:** \`vw_{Description}\` (e.g., \`vw_ActiveUsers\`)
- **Functions:** \`fn_{Description}\` (e.g., \`fn_CalculateDistance\`)

## Team

- **Owner:** @eaterybook-platform/database-team
- **Tech Lead:** @lead-database-engineer
"@ | Out-File -FilePath "README.md" -Encoding UTF8

Write-Host "`n? Database repository created successfully!" -ForegroundColor Green
Write-Host "Next steps:" -ForegroundColor Cyan
Write-Host "1. Open EateryBook.Database.sln in Visual Studio" -ForegroundColor White
Write-Host "2. Add table definitions" -ForegroundColor White
Write-Host "3. Build DACPAC files" -ForegroundColor White
Write-Host "4. Deploy to SQL Server" -ForegroundColor White
```

### Bash Script

```bash
#!/bin/bash
# create-eaterybook-database.sh

SOLUTION_NAME="eaterybook-database"

echo "Creating EateryBook Database Repository..."

mkdir -p $SOLUTION_NAME
cd $SOLUTION_NAME

# Create solution
dotnet new sln -n EateryBook.Database

# Database projects
PROJECTS=("EateryBook.UserDatabase" "EateryBook.RestaurantDatabase" "EateryBook.ReservationDatabase")

for PROJECT in "${PROJECTS[@]}"; do
    echo "Creating $PROJECT..."
    
    mkdir -p $PROJECT/{Tables,StoredProcedures,Views,Functions,Security}
    
    # Create .sqlproj file (simplified for bash)
    cat > $PROJECT/$PROJECT.sqlproj << EOFPROJ
<?xml version="1.0" encoding="utf-8"?>
<Project DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003" ToolsVersion="4.0">
  <PropertyGroup>
    <Name>$PROJECT</Name>
    <DSP>Microsoft.Data.Tools.Schema.Sql.Sql160DatabaseSchemaProvider</DSP>
    <OutputType>Database</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <Folder Include="Tables\" />
    <Folder Include="StoredProcedures\" />
    <Folder Include="Views\" />
    <Folder Include="Functions\" />
    <Folder Include="Security\" />
  </ItemGroup>
</Project>
EOFPROJ
    
    dotnet sln add $PROJECT/$PROJECT.sqlproj
done

mkdir -p Migrations/Scripts

echo "? Database repository created successfully!"
```

---

## Example Table Definitions

### Database Schema Relationships

```mermaid
erDiagram
    Users ||--o{ UserProfiles : has
    Users ||--o{ UserPreferences : has
    Users ||--o{ UserOAuthProviders : has
    Users ||--o{ UserLoginHistory : has
    Users ||--o{ Reservations : makes
    
    Restaurants ||--o{ Tables : contains
    Restaurants ||--o{ RestaurantOperatingHours : has
    Restaurants ||--o{ RestaurantCuisines : serves
    Restaurants ||--o{ RestaurantPhotos : has
    Restaurants ||--o{ Reservations : receives
    
    Tables ||--o{ Reservations : assigned_to
    
    Reservations ||--o{ ReservationHistory : tracked_in
    Reservations ||--o{ NotificationSchedule : triggers
    
    NotificationSchedule ||--o{ NotificationLog : creates
    
    Users {
        uniqueidentifier UserId PK
        nvarchar Email UK
        nvarchar PasswordHash
        bit EmailConfirmed
        datetime2 CreatedAt
    }
    
    Restaurants {
        uniqueidentifier RestaurantId PK
        nvarchar Name
        decimal Latitude
        decimal Longitude
        geography Location
        int Capacity
    }
    
    Reservations {
        uniqueidentifier ReservationId PK
        uniqueidentifier UserId FK
        uniqueidentifier RestaurantId FK
        uniqueidentifier TableId FK
        datetime2 ReservationDateTime
        nvarchar Status
        nvarchar ConfirmationNumber UK
    }
    
    Tables {
        uniqueidentifier TableId PK
        uniqueidentifier RestaurantId FK
        int TableNumber
        int Capacity
    }
```

### Users Table

```sql
-- EateryBook.UserDatabase/Tables/Users.sql

CREATE TABLE [dbo].[Users]
(
    [UserId]            UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID(),
    [Email]             NVARCHAR(256)       NOT NULL,
    [PasswordHash]      NVARCHAR(MAX)       NULL, -- NULL for OAuth users
    [EmailConfirmed]    BIT                 NOT NULL DEFAULT 0,
    [PhoneNumber]       NVARCHAR(20)        NULL,
    [TwoFactorEnabled]  BIT                 NOT NULL DEFAULT 0,
    [LockoutEnd]        DATETIMEOFFSET(7)   NULL,
    [AccessFailedCount] INT                 NOT NULL DEFAULT 0,
    [CreatedAt]         DATETIME2(7)        NOT NULL DEFAULT SYSDATETIME(),
    [ModifiedAt]        DATETIME2(7)        NOT NULL DEFAULT SYSDATETIME(),
    [IsActive]          BIT                 NOT NULL DEFAULT 1,
    
    CONSTRAINT [PK_Users] PRIMARY KEY CLUSTERED ([UserId] ASC),
    CONSTRAINT [UQ_Users_Email] UNIQUE NONCLUSTERED ([Email] ASC)
);

GO

CREATE NONCLUSTERED INDEX [IX_Users_Email] ON [dbo].[Users] ([Email] ASC);
CREATE NONCLUSTERED INDEX [IX_Users_CreatedAt] ON [dbo].[Users] ([CreatedAt] DESC);

GO
```

### Restaurants Table

```sql
-- EateryBook.RestaurantDatabase/Tables/Restaurants.sql

CREATE TABLE [dbo].[Restaurants]
(
    [RestaurantId]      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID(),
    [Name]              NVARCHAR(200)       NOT NULL,
    [Description]       NVARCHAR(MAX)       NULL,
    [PhoneNumber]       NVARCHAR(20)        NOT NULL,
    [Email]             NVARCHAR(256)       NOT NULL,
    [Address]           NVARCHAR(500)       NOT NULL,
    [City]              NVARCHAR(100)       NOT NULL,
    [State]             NVARCHAR(50)        NOT NULL,
    [ZipCode]           NVARCHAR(10)        NOT NULL,
    [Country]           NVARCHAR(50)        NOT NULL DEFAULT 'USA',
    [Latitude]          DECIMAL(10, 8)      NOT NULL,
    [Longitude]         DECIMAL(11, 8)      NOT NULL,
    [Location]          GEOGRAPHY           NULL, -- Computed geography point
    [Capacity]          INT                 NOT NULL,
    [PriceRange]        TINYINT             NOT NULL, -- 1-4 ($, $$, $$$, $$$$)
    [IsActive]          BIT                 NOT NULL DEFAULT 1,
    [CreatedAt]         DATETIME2(7)        NOT NULL DEFAULT SYSDATETIME(),
    [ModifiedAt]        DATETIME2(7)        NOT NULL DEFAULT SYSDATETIME(),
    
    CONSTRAINT [PK_Restaurants] PRIMARY KEY CLUSTERED ([RestaurantId] ASC),
    CONSTRAINT [CK_Restaurants_PriceRange] CHECK ([PriceRange] BETWEEN 1 AND 4)
);

GO

CREATE NONCLUSTERED INDEX [IX_Restaurants_City_State] ON [dbo].[Restaurants] ([City], [State]);
CREATE SPATIAL INDEX [SIX_Restaurants_Location] ON [dbo].[Restaurants] ([Location])
    WITH (GRIDS = (LEVEL_1 = MEDIUM, LEVEL_2 = MEDIUM, LEVEL_3 = MEDIUM, LEVEL_4 = MEDIUM));

GO
```

### Reservations Table

```sql
-- EateryBook.ReservationDatabase/Tables/Reservations.sql

CREATE TABLE [dbo].[Reservations]
(
    [ReservationId]         UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID(),
    [UserId]                UNIQUEIDENTIFIER    NOT NULL,
    [RestaurantId]          UNIQUEIDENTIFIER    NOT NULL,
    [TableId]               UNIQUEIDENTIFIER    NOT NULL,
    [ReservationDateTime]   DATETIME2(7)        NOT NULL,
    [PartySize]             TINYINT             NOT NULL,
    [Status]                NVARCHAR(20)        NOT NULL DEFAULT 'Pending',
    [ConfirmationNumber]    NVARCHAR(20)        NOT NULL,
    [SpecialRequests]       NVARCHAR(500)       NULL,
    [CreatedAt]             DATETIME2(7)        NOT NULL DEFAULT SYSDATETIME(),
    [ModifiedAt]            DATETIME2(7)        NOT NULL DEFAULT SYSDATETIME(),
    [ConfirmedAt]           DATETIME2(7)        NULL,
    [CancelledAt]           DATETIME2(7)        NULL,
    
    CONSTRAINT [PK_Reservations] PRIMARY KEY CLUSTERED ([ReservationId] ASC),
    CONSTRAINT [UQ_Reservations_ConfirmationNumber] UNIQUE NONCLUSTERED ([ConfirmationNumber]),
    CONSTRAINT [CK_Reservations_Status] CHECK ([Status] IN ('Pending', 'Confirmed', 'Seated', 'Completed', 'Cancelled', 'NoShow')),
    CONSTRAINT [CK_Reservations_PartySize] CHECK ([PartySize] BETWEEN 1 AND 20)
);

GO

CREATE NONCLUSTERED INDEX [IX_Reservations_UserId] ON [dbo].[Reservations] ([UserId]);
CREATE NONCLUSTERED INDEX [IX_Reservations_RestaurantId_DateTime] ON [dbo].[Reservations] ([RestaurantId], [ReservationDateTime]);
CREATE NONCLUSTERED INDEX [IX_Reservations_TableId_DateTime] ON [dbo].[Reservations] ([TableId], [ReservationDateTime])
    WHERE [Status] IN ('Pending', 'Confirmed');

GO
```

---

## Example Stored Procedure

```sql
-- EateryBook.ReservationDatabase/StoredProcedures/usp_GetAvailableTimeSlots.sql

CREATE PROCEDURE [dbo].[usp_GetAvailableTimeSlots]
    @RestaurantId       UNIQUEIDENTIFIER,
    @Date               DATE,
    @PartySize          TINYINT
AS
BEGIN
    SET NOCOUNT ON;
    
    /*
    Business Rules:
    - RS-001: 1 hour advance minimum, 90 days maximum
    - RS-004: No double-booking, 30-min buffer between reservations
    */
    
    DECLARE @StartTime TIME = '11:00:00';
    DECLARE @EndTime TIME = '22:00:00';
    DECLARE @SlotInterval INT = 30; -- minutes
    
    -- Generate time slots
    WITH TimeSlots AS (
        SELECT 
            CAST(@Date AS DATETIME2) + CAST(@StartTime AS DATETIME2) AS TimeSlot,
            @SlotInterval AS Interval
        UNION ALL
        SELECT 
            DATEADD(MINUTE, @SlotInterval, TimeSlot),
            @SlotInterval
        FROM TimeSlots
        WHERE DATEADD(MINUTE, @SlotInterval, TimeSlot) < CAST(@Date AS DATETIME2) + CAST(@EndTime AS DATETIME2)
    )
    
    SELECT 
        TimeSlot,
        COUNT(t.TableId) AS AvailableTablesCount
    FROM TimeSlots ts
    CROSS APPLY (
        -- Find tables that can accommodate party size
        SELECT TableId
        FROM [Tables] t
        WHERE t.RestaurantId = @RestaurantId
          AND t.Capacity >= @PartySize
          AND NOT EXISTS (
              -- Check for conflicting reservations
              SELECT 1
              FROM Reservations r
              WHERE r.TableId = t.TableId
                AND r.Status IN ('Pending', 'Confirmed')
                AND r.ReservationDateTime BETWEEN 
                    DATEADD(MINUTE, -90, ts.TimeSlot) AND 
                    DATEADD(MINUTE, 90, ts.TimeSlot)
          )
    ) t
    GROUP BY TimeSlot
    HAVING COUNT(t.TableId) > 0
    ORDER BY TimeSlot
    OPTION (MAXRECURSION 300);
END;
GO
```

---

## Deployment

### Deployment Workflow

```mermaid
graph TB
    subgraph Development["Development"]
        Dev[Developer]
        SSMS["SQL Server Management Studio"]
        VS["Visual Studio 2022"]
    end
    
    subgraph SourceControl["Source Control"]
        Git["Git Repository"]
        GitHub["GitHub"]
        PR["Pull Request"]
    end
    
    subgraph BuildProcess["Build Process"]
        CI["GitHub Actions CI"]
        Build["Build DACPAC"]
        Validate["Validate Schema"]
    end
    
    subgraph Deployment["Deployment"]
        sqlpkg["sqlpackage CLI"]
        DevDB["Development DB"]
        StagingDB["Staging DB"]
        ProdDB["Production DB"]
    end
    
    Dev -->|Create Tables| VS
    Dev -->|Test Locally| SSMS
    VS -->|Commit| Git
    Git -->|Push| GitHub
    GitHub -->|Create| PR
    PR -->|Triggers| CI
    
    CI -->|Build| Build
    Build -->|Generate| sqlpkg
    Build -->|Run| Validate
    
    Validate -->|Success| sqlpkg
    
    sqlpkg -->|Auto Deploy| DevDB
    sqlpkg -->|Manual Approval| StagingDB
    sqlpkg -->|Manual Approval + Backup| ProdDB
    
    style Development fill:#e3f2fd
    style SourceControl fill:#fff3e0
    style BuildProcess fill:#e8f5e9
    style Deployment fill:#f3e5f5
```

### Deployment Commands

#### Local Development

```bash
# Deploy to local SQL Server
sqlpackage /Action:Publish \
  /SourceFile:EateryBook.UserDatabase/bin/Release/EateryBook.UserDatabase.dacpac \
  /TargetConnectionString:"Server=localhost;Database=EateryBook_Users;Integrated Security=True;"
```

#### Azure SQL Database

```bash
# Deploy to Azure SQL
sqlpackage /Action:Publish \
  /SourceFile:EateryBook.UserDatabase/bin/Release/EateryBook.UserDatabase.dacpac \
  /TargetConnectionString:"Server=tcp:eaterybook.database.windows.net,1433;Database=EateryBook_Users;User ID=admin@eaterybook;Password=YourPassword;Encrypt=True;TrustServerCertificate=False;"
```

---

## Migration Process

### Migration Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git Repository
    participant CI as GitHub Actions
    participant Script as Migration Script
    participant DB as Target Database
    participant Log as Migration Log
    
    Dev->>Dev: Write Migration Script<br/>(001_Description.sql)
    Dev->>Git: Commit Migration Script
    Git->>CI: Trigger CI Pipeline
    
    CI->>CI: Validate SQL Syntax
    CI->>CI: Check Script Numbering
    
    alt Validation Success
        CI->>Script: Execute on Dev DB
        Script->>DB: BEGIN TRANSACTION
        Script->>DB: Apply Changes
        
        alt Success
            DB-->>Script: Changes Applied
            Script->>DB: COMMIT TRANSACTION
            Script->>Log: Log Success
            Log-->>CI: Migration Complete
            CI-->>Git: Update Status (Success)
        else Error
            DB-->>Script: Error Occurred
            Script->>DB: ROLLBACK TRANSACTION
            Script->>Log: Log Error
            Log-->>CI: Migration Failed
            CI-->>Git: Update Status (Failed)
            CI->>Dev: Notify Developer
        end
    else Validation Failed
        CI-->>Git: Update Status (Failed)
        CI->>Dev: Notify Developer
    end
    
    Note over Dev,Log: All migrations are tracked<br/>and can be rolled back
```

### Migration Script Template

```sql
/*
Migration: 001_CreateUserTables
Date: 2026-02-08
Author: Database Team
Description: Initial user tables creation with audit fields
*/

-- Check if migration already applied
IF NOT EXISTS (SELECT 1 FROM [dbo].[MigrationHistory] WHERE [MigrationId] = '001')
BEGIN
    BEGIN TRANSACTION;
    
    -- Create Users table
    CREATE TABLE [dbo].[Users]
    (
        [UserId] UNIQUEIDENTIFIER NOT NULL DEFAULT NEWID(),
        [Email] NVARCHAR(256) NOT NULL,
        [CreatedAt] DATETIME2(7) NOT NULL DEFAULT SYSDATETIME(),
        CONSTRAINT [PK_Users] PRIMARY KEY CLUSTERED ([UserId] ASC)
    );
    
    -- Record migration
    INSERT INTO [dbo].[MigrationHistory] ([MigrationId], [Description], [AppliedAt])
    VALUES ('001', 'CreateUserTables', SYSDATETIME());
    
    COMMIT TRANSACTION;
END;
GO
```

---

## Database Versioning Strategy

### Version Control Approach

```mermaid
graph LR
    subgraph VersionControl["Version Control"]
        Main["main branch"]
        Develop["develop branch"]
        Feature["feature/add-user-phone"]
    end
    
    subgraph DACPAC["DACPAC State"]
        v1["v1.0.0<br/>Initial Schema"]
        v1_1["v1.1.0<br/>Add Phone Column"]
        v1_2["v1.2.0<br/>Add Indexes"]
    end
    
    subgraph Migration["Migration Scripts"]
        m1["001_Initial.sql"]
        m2["002_AddPhone.sql"]
        m3["003_AddIndexes.sql"]
    end
    
    subgraph Databases["Database Environments"]
        DevDB["Development DB<br/>Latest"]
        StageDB["Staging DB<br/>v1.1.0"]
        ProdDB["Production DB<br/>v1.0.0"]
    end
    
    Feature -->|Merge| Develop
    Develop -->|Merge| Main
    
    Main --> v1
    Develop --> v1_1
    Feature --> v1_2
    
    v1 --> m1
    v1_1 --> m2
    v1_2 --> m3
    
    m3 --> DevDB
    m2 --> StageDB
    m1 --> ProdDB
    
    style VersionControl fill:#e3f2fd
    style DACPAC fill:#fff3e0
    style Migration fill:#e8f5e9
    style Databases fill:#f3e5f5
```

---

## Database Objects Organization

### Object Dependency Graph

```mermaid
graph TB
    subgraph Tables["Base Tables"]
        Users["Users"]
        Restaurants["Restaurants"]
        Tables_T["Tables"]
        Reservations["Reservations"]
    end
    
    subgraph Views["Views (Depend on Tables)"]
        vw_Active["vw_ActiveUsers"]
        vw_Rest["vw_ActiveRestaurants"]
        vw_Upcoming["vw_UpcomingReservations"]
    end
    
    subgraph Functions["Functions"]
        fn_Active["fn_IsUserActive"]
        fn_Open["fn_IsRestaurantOpen"]
        fn_Confirm["fn_GenerateConfirmationNumber"]
    end
    
    subgraph StoredProcs["Stored Procedures"]
        usp_Get["usp_GetUserById"]
        usp_Create["usp_CreateReservation"]
        usp_Available["usp_GetAvailableTimeSlots"]
    end
    
    Users --> vw_Active
    Users --> fn_Active
    Users --> usp_Get
    
    Restaurants --> vw_Rest
    Restaurants --> fn_Open
    Restaurants --> usp_Available
    
    Tables_T --> usp_Available
    
    Reservations --> vw_Upcoming
    Reservations --> usp_Create
    
    fn_Confirm --> usp_Create
    
    style Tables fill:#e8f5e9
    style Views fill:#e3f2fd
    style Functions fill:#fff3e0
    style StoredProcs fill:#f3e5f5
```

---

## Performance Optimization

### Index Strategy

```mermaid
graph TB
    subgraph TableDesign["Table Design"]
        PK["Primary Key<br/>(Clustered Index)"]
        UK["Unique Keys<br/>(Nonclustered Index)"]
        FK["Foreign Keys<br/>(Nonclustered Index)"]
    end
    
    subgraph QueryPatterns["Query Patterns"]
        Search["Search Queries<br/>(WHERE clauses)"]
        Sort["Sort Operations<br/>(ORDER BY)"]
        Join["Join Operations<br/>(ON clauses)"]
    end
    
    subgraph IndexTypes["Index Types"]
        Clustered["Clustered Index<br/>(1 per table)"]
        Nonclustered["Nonclustered Index<br/>(Multiple per table)"]
        Spatial["Spatial Index<br/>(Geography data)"]
        Filtered["Filtered Index<br/>(WHERE clause)"]
    end
    
    subgraph Performance["Performance Impact"]
        Read["Read Performance<br/>+50-90%"]
        Write["Write Performance<br/>-5-10%"]
        Storage["Storage Impact<br/>+10-20%"]
    end
    
    PK --> Clustered
    UK --> Nonclustered
    FK --> Nonclustered
    
    Search --> Nonclustered
    Sort --> Nonclustered
    Join --> Nonclustered
    
    Clustered --> Read
    Nonclustered --> Read
    Spatial --> Read
    Filtered --> Read
    
    Nonclustered --> Write
    Spatial --> Write
    Filtered --> Write
    
    Nonclustered --> Storage
    Spatial --> Storage
    
    style TableDesign fill:#e8f5e9
    style QueryPatterns fill:#fff3e0
    style IndexTypes fill:#e3f2fd
    style Performance fill:#f3e5f5
```

**Index Guidelines:**
- **Clustered Index:** Primary key (UserId, RestaurantId, ReservationId)
- **Nonclustered Index:** Foreign keys, frequently queried columns
- **Spatial Index:** Geography columns (restaurant locations)
- **Filtered Index:** Status-based queries (active records only)

---

## Data Archival Strategy

### Archive Process Flow

```mermaid
graph TB
    subgraph ActiveData["Active Database"]
        ActiveReservations["Reservations<br/>(Current + 30 days)"]
        ActiveHistory["ReservationHistory<br/>(Current + 30 days)"]
    end
    
    subgraph ArchivalProcess["Archival Process"]
        Job["SQL Server Agent Job<br/>(Runs Monthly)"]
        Identify["Identify Old Data<br/>(> 30 days old)"]
        Copy["Copy to Archive"]
        Verify["Verify Copy"]
        Delete["Delete from Active"]
    end
    
    subgraph ArchiveData["Archive Database"]
        ArchiveReservations["Reservations_Archive"]
        ArchiveHistory["ReservationHistory_Archive"]
        ArchiveLog["ArchiveLog<br/>(Audit Trail)"]
    end
    
    subgraph Restore["Restore Process"]
        Request["Restore Request"]
        Query["Query Archive"]
        CopyBack["Copy to Active"]
    end
    
    ActiveReservations --> Job
    ActiveHistory --> Job
    
    Job --> Identify
    Identify --> Copy
    Copy --> ArchiveReservations
    Copy --> ArchiveHistory
    Copy --> Verify
    Verify --> Delete
    Verify --> ArchiveLog
    
    Request --> Query
    Query --> ArchiveReservations
    Query --> ArchiveHistory
    Query --> CopyBack
    CopyBack --> ActiveReservations
    
    style ActiveData fill:#e8f5e9
    style ArchivalProcess fill:#fff3e0
    style ArchiveData fill:#e3f2fd
    style Restore fill:#f3e5f5
```

**Archival Schedule:**
- **Daily:** Completed reservations > 30 days old
- **Monthly:** Full data validation and cleanup
- **Yearly:** Archive database compression and optimization

---

## Backup and Recovery

### Backup Strategy

```mermaid
graph TB
    subgraph Databases["Production Databases"]
        UserDB["User Database"]
        RestDB["Restaurant Database"]
        ResDB["Reservation Database"]
    end
    
    subgraph BackupTypes["Backup Types"]
        Full["Full Backup<br/>(Daily 2 AM)"]
        Diff["Differential Backup<br/>(Every 6 hours)"]
        TLog["Transaction Log Backup<br/>(Every 15 minutes)"]
    end
    
    subgraph Storage["Backup Storage"]
        Primary["Primary Storage<br/>(Azure Blob - Hot)"]
        Secondary["Secondary Storage<br/>(Azure Blob - Cool)"]
        LongTerm["Long-term Archive<br/>(Azure Blob - Archive)"]
    end
    
    subgraph Recovery["Recovery Scenarios"]
        PITR["Point-in-Time Recovery<br/>(RTO: 15 min, RPO: 15 min)"]
        Full_Restore["Full Database Restore<br/>(RTO: 30 min, RPO: 0)"]
        DR["Disaster Recovery<br/>(RTO: 1 hour, RPO: 15 min)"]
    end
    
    UserDB --> Full
    RestDB --> Full
    ResDB --> Full
    
    UserDB --> Diff
    RestDB --> Diff
    ResDB --> Diff
    
    UserDB --> TLog
    RestDB --> TLog
    ResDB --> TLog
    
    Full --> Primary
    Diff --> Primary
    TLog --> Primary
    
    Primary --> Secondary
    Secondary --> LongTerm
    
    TLog --> PITR
    Full --> Full_Restore
    Diff --> Full_Restore
    Primary --> DR
    Secondary --> DR
    
    style Databases fill:#e8f5e9
    style BackupTypes fill:#fff3e0
    style Storage fill:#e3f2fd
    style Recovery fill:#f3e5f5
```

**Backup Retention:**
- **Full Backups:** 30 days (hot), 90 days (cool), 7 years (archive)
- **Differential Backups:** 7 days (hot)
- **Transaction Logs:** 30 days (hot)

---

## Security and Compliance

### Security Model

```mermaid
graph TB
    subgraph Authentication["Authentication Layer"]
        AzureAD["Azure AD<br/>Service Principal"]
        SQLAuth["SQL Authentication<br/>(Restricted)"]
    end
    
    subgraph Authorization["Authorization Layer"]
        DBRoles["Database Roles"]
        AppRole["db_application<br/>(App Access)"]
        AdminRole["db_admin<br/>(Admin Access)"]
        ReadRole["db_reader<br/>(Read-only)"]
    end
    
    subgraph DataProtection["Data Protection"]
        TDE["Transparent Data Encryption<br/>(At Rest)"]
        AlwaysEncrypt["Always Encrypted<br/>(PII Fields)"]
        MaskData["Dynamic Data Masking<br/>(Sensitive Data)"]
    end
    
    subgraph Auditing["Auditing & Compliance"]
        AzureAudit["Azure SQL Auditing"]
        ThreatDetect["Advanced Threat Detection"]
        VulnAssess["Vulnerability Assessment"]
        Temporal["Temporal Tables<br/>(Change History)"]
    end
    
    AzureAD --> DBRoles
    SQLAuth --> DBRoles
    
    DBRoles --> AppRole
    DBRoles --> AdminRole
    DBRoles --> ReadRole
    
    AppRole --> TDE
    AdminRole --> TDE
    ReadRole --> TDE
    
    TDE --> AlwaysEncrypt
    AlwaysEncrypt --> MaskData
    
    MaskData --> AzureAudit
    AzureAudit --> ThreatDetect
    ThreatDetect --> VulnAssess
    VulnAssess --> Temporal
    
    style Authentication fill:#e8f5e9
    style Authorization fill:#fff3e0
    style DataProtection fill:#e3f2fd
    style Auditing fill:#f3e5f5
```

**Security Checklist:**
- ? Transparent Data Encryption (TDE) enabled
- ? Always Encrypted for PII fields (Email, Phone, SSN)
- ? Dynamic Data Masking for credit cards
- ? Azure AD authentication (preferred)
- ? SQL Authentication (emergency only)
- ? Row-Level Security (multi-tenant scenarios)
- ? Azure SQL Auditing enabled
- ? Advanced Threat Protection enabled

---

## Next Steps

1. ? Run creation script
2. ? Define table schemas
3. ? Create stored procedures
4. ? Create views and functions
5. ? Build DACPAC files
6. ? Deploy to development SQL Server
7. ? Create migration scripts
8. ? Configure CI/CD

---

**Document Version:** 1.0  
**Last Updated:** February 8, 2026  
**Owner:** Lead Database Engineer

---

**End of Database Repository Guide**
