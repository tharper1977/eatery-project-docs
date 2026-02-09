# Phase 1: MVP Development
## Technical Work Breakdown

**Timeline:** Months 4-12 (9 months)  
**Focus:** Build scalable, secure, performant platform  
**Team:** 4 ? 13 engineers

---

## Table of Contents

1. [Technical Objectives](#technical-objectives)
2. [Architecture Overview](#architecture-overview)
3. [Domain: User Management (Technical)](#domain-user-management-technical)
4. [Domain: Restaurant Management (Technical)](#domain-restaurant-management-technical)
5. [Domain: Reservation Management (Technical)](#domain-reservation-management-technical)
6. [Domain: Search & Discovery (Technical)](#domain-search--discovery-technical)
7. [Domain: Notifications (Technical)](#domain-notifications-technical)
8. [Domain: Admin Portal (Technical)](#domain-admin-portal-technical)
9. [Cross-Cutting Concerns](#cross-cutting-concerns)
10. [Performance Optimization](#performance-optimization)

---

## Technical Objectives

### Primary Goals

1. **Scalability:** Support 10,000+ concurrent users
2. **Reliability:** 99.9% uptime SLA
3. **Performance:** API < 500ms, Page load < 2 seconds
4. **Security:** OWASP Top 10 compliance, SOC 2 ready
5. **Maintainability:** 80%+ test coverage, clean architecture

### Technical Success Criteria

- ? **All APIs functional:** RESTful endpoints with Swagger docs
- ? **Database optimized:** Queries < 100ms, indexes on all FKs
- ? **Frontend responsive:** Mobile-first, works on all devices
- ? **CI/CD automated:** Deploy to staging on every merge
- ? **Monitoring active:** Real-time alerts, dashboards
- ? **Security hardened:** Penetration test passed

---

## Architecture Overview

### System Architecture

```mermaid
graph TB
    subgraph Frontend["FRONTEND LAYER"]
        Web["React 18 + TypeScript + Next.js<br/>Redux Toolkit + React Query<br/>Material-UI Components"]
    end
    
    subgraph API["API GATEWAY LAYER"]
        Gateway["Azure Application Gateway / APIM<br/>Rate Limiting, Auth, Load Balancing"]
    end
    
    subgraph Services["MICROSERVICES LAYER"]
        UserSvc["User Service<br/>.NET 10"]
        RestSvc["Restaurant Service<br/>.NET 10"]
        ResSvc["Reservation Service<br/>.NET 10"]
        
        UserDB[("SQL Server<br/>User Database")]
        RestDB[("SQL Server<br/>Restaurant Database")]
        ResDB[("SQL Server<br/>Reservation Database")]
        
        UserSvc --> UserDB
        RestSvc --> RestDB
        ResSvc --> ResDB
    end
    
    subgraph Shared["SHARED SERVICES LAYER"]
        Redis[("Redis<br/>Cache")]
        Elastic[("Elasticsearch<br/>Search")]
        ServiceBus["Azure Service Bus<br/>Message Queue"]
        Blob[("Azure Blob Storage<br/>Media Files")]
        SendGrid["SendGrid<br/>Email Service"]
        Twilio["Twilio<br/>SMS Service"]
    end
    
    Web -->|HTTPS| Gateway
    Gateway --> UserSvc
    Gateway --> RestSvc
    Gateway --> ResSvc
    
    UserSvc --> Redis
    RestSvc --> Redis
    ResSvc --> Redis
    
    RestSvc --> Elastic
    
    ResSvc --> ServiceBus
    ServiceBus --> SendGrid
    ServiceBus --> Twilio
    
    RestSvc --> Blob
    
    style Frontend fill:#e1f5ff
    style API fill:#fff4e1
    style Services fill:#e8f5e9
    style Shared fill:#f3e5f5
```

### Clean Architecture (Adapter-Based Microservices)

**Each microservice follows:**

```mermaid
graph TB
    subgraph Startup["Startup Layer"]
        Entry["Program.cs<br/>Entry Point + DI Configuration<br/>Wires Up All Dependencies<br/>Background Workers"]
    end
    
    subgraph API["API / Middleware Layer"]
        Controllers["Controllers<br/>HTTP Endpoints"]
        Middleware["Middleware Pipeline<br/>Auth, Logging, Exception Handling"]
    end
    
    subgraph Adapters["Adapters Layer (Parallel & Mutually Exclusive)"]
        ServiceAdapters["Service Adapters<br/>Business Logic<br/>Owns DTOs & IoC"]
        InfraAdapters["Infrastructure Adapters<br/>EF Core, External APIs<br/>Owns DTOs & IoC"]
    end
    
    subgraph Application["Application Layer (Orchestrator)"]
        Interfaces["Interfaces (Contracts)<br/>IUserService, IReservationOrchestrator"]
        Orchestration["Orchestration Logic<br/>Coordinates Adapters"]
        InfraValidation["Infrastructure Validations<br/>DB Constraints, Rate Limits"]
    end
    
    subgraph Domain["Domain Layer (Pure Business Logic)"]
        Entities["Entities<br/>User, Restaurant, Reservation"]
        ValueObjects["Value Objects<br/>Email, ConfirmationNumber"]
        DomainRules["Domain Rules<br/>[Required], [MaxLength]<br/>NO Infrastructure Dependencies"]
    end
    
    Entry --> Controllers
    Entry --> Middleware
    Entry --> ServiceAdapters
    Entry --> InfraAdapters
    
    Controllers --> Middleware
    Middleware --> Interfaces
    
    ServiceAdapters -.->|Implements| Interfaces
    InfraAdapters -.->|Implements| Interfaces
    
    ServiceAdapters --> Application
    InfraAdapters --> Application
    
    Interfaces --> Orchestration
    Orchestration --> InfraValidation
    
    Application --> Entities
    ServiceAdapters --> Entities
    InfraAdapters --> Entities
    
    Entities --> ValueObjects
    Entities --> DomainRules
    
    style Startup fill:#e3f2fd
    style API fill:#fff3e0
    style Adapters fill:#e8f5e9
    style Application fill:#f3e5f5
    style Domain fill:#ffebee
```

### Architecture Principles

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

**Key Rule:** Services and Infrastructure are **parallel and mutually exclusive**
- Neither depends on the other
- Both implement Application interfaces
- Both depend on Domain for entities
- Both depend on Application for contracts
- Startup depends on both for DI registration

**Detailed Flow:**

1. **Domain Layer** (Innermost - Zero Dependencies)
   - Pure business entities: `User`, `Restaurant`, `Reservation`
   - Value objects: `Email`, `ConfirmationNumber`, `Address`
   - Validation attributes: `[Required]`, `[MaxLength]`, `[Range]`
   - Business rules and invariants
   - NO infrastructure, NO frameworks, NO external dependencies
   - Example: `public class Reservation { [Required] public Guid UserId { get; set; } }`

2. **Application Layer** (Orchestrator - Depends on Domain Only)
   - Defines service interfaces (contracts): `IUserService`, `IReservationOrchestrator`
   - Orchestrates execution flow: coordinates multiple adapters
   - Infrastructure validations: rate limits, DB constraints, external API limits
   - Does NOT implement interfaces (adapters do)
   - Example: `public interface IReservationOrchestrator { Task<Result> CreateAsync(...); }`

3. **Services & Infrastructure** (Adapters - Parallel & Mutually Exclusive)
   
   **Service Adapters:**
   - Business logic implementations
   - Implements Application interfaces
   - Owns its DTOs (CreateReservationRequest, ReservationDto)
   - Owns its IoC registration (DependencyInjection.cs)
   - Depends on: Application (interfaces) + Domain (entities)
   - Does NOT depend on Infrastructure adapters
   - Example: `ReservationBusinessAdapter : IReservationOrchestrator`

   **Infrastructure Adapters:**
   - External system integrations (EF Core, SendGrid, Twilio, Azure Service Bus)
   - Implements Application interfaces
   - Owns its DTOs (DbDto, MessageDto)
   - Owns its IoC registration (DependencyInjection.cs)
   - Depends on: Application (interfaces) + Domain (entities)
   - Does NOT depend on Service adapters
   - Example: `SqlServerAdapter : IReservationRepository`

4. **API / Middleware Layer**
   - Controllers: Expose HTTP endpoints
   - Middleware pipeline: Cross-cutting concerns
     - Authentication/Authorization (JWT validation)
     - Request logging (Serilog)
     - Exception handling (global handler)
     - Response formatting (JSON serialization)
     - Rate limiting (prevent abuse)
   - Pre-processing: Validate, authenticate, log
   - Post-processing: Format, log, add headers

5. **Startup Layer** (Outermost - Depends on Everything)
   - `Program.cs` entry point
   - Dependency injection configuration
   - Registers all adapters (calls their DependencyInjection.cs)
   - Background workers: Database migrations, cache warming, health checks
   - Wires up Application interfaces to Adapter implementations
   - Example: `services.AddScoped<IReservationOrchestrator, ReservationBusinessAdapter>()`

### Example: Reservation Creation Flow

```mermaid
sequenceDiagram
    participant Client
    participant Middleware
    participant Controller
    participant AppInterface as Application Interface
    participant ServiceAdapter as Service Adapter
    participant InfraAdapter as Infrastructure Adapter
    participant Domain
    
    Client->>Middleware: POST /api/reservations
    Middleware->>Middleware: Pre-Process<br/>(Auth, Logging)
    Middleware->>Controller: Forward Request
    
    Controller->>AppInterface: IReservationOrchestrator<br/>.CreateReservationAsync(dto)
    
    Note over AppInterface: Orchestration Layer
    
    AppInterface->>ServiceAdapter: ValidateBusinessRules(request)
    ServiceAdapter->>Domain: Check Entity Invariants
    Domain-->>ServiceAdapter: Validation Result
    ServiceAdapter-->>AppInterface: ? Valid
    
    AppInterface->>InfraAdapter: FindAvailableTable(criteria)
    InfraAdapter->>InfraAdapter: Execute SQL (with locks)
    InfraAdapter-->>AppInterface: Available Table
    
    AppInterface->>ServiceAdapter: CreateReservation(data)
    ServiceAdapter->>Domain: new Reservation(...)
    Domain->>Domain: Apply Domain Rules
    Domain-->>ServiceAdapter: Valid Entity
    
    ServiceAdapter->>InfraAdapter: IRepository.Save(reservation)
    InfraAdapter->>InfraAdapter: EF Core SaveChanges
    InfraAdapter-->>ServiceAdapter: Saved
    ServiceAdapter-->>AppInterface: Reservation Created
    
    AppInterface->>InfraAdapter: IMessageQueue.Publish(notification)
    InfraAdapter-->>AppInterface: Queued
    
    AppInterface-->>Controller: Result<Reservation>
    Controller-->>Middleware: Response DTO
    Middleware->>Middleware: Post-Process<br/>(Log, Headers)
    Middleware-->>Client: 201 Created
    
    Note over ServiceAdapter,InfraAdapter: Service and Infrastructure<br/>are mutually exclusive<br/>(never call each other)
```

### Architecture Benefits

? **Clear Separation:** Services and Infrastructure don't depend on each other  
? **Testability:** Mock adapters easily (they implement interfaces)  
? **Flexibility:** Swap implementations without breaking orchestration  
? **Scalability:** Add new adapters without touching existing code  
? **Maintainability:** Clear boundaries, single responsibility  
? **Pure Domain:** Business logic has zero infrastructure dependencies  

### Project Structure

```
EateryBook.ReservationService/
?
??? EateryBook.ReservationService.Domain/         # Innermost (No Dependencies)
?   ??? Entities/
?   ?   ??? Reservation.cs                        # Domain entity
?   ?   ??? Table.cs
?   ?   ??? TimeSlot.cs
?   ??? ValueObjects/
?   ?   ??? ConfirmationNumber.cs
?   ?   ??? Email.cs
?   ??? Rules/
?       ??? ReservationBusinessRules.cs           # [Required], [Range], etc.
?
??? EateryBook.ReservationService.Application/    # Orchestrator (Depends on Domain)
?   ??? Interfaces/                               # Service contracts
?   ?   ??? IReservationOrchestrator.cs
?   ?   ??? IReservationRepository.cs
?   ?   ??? IAvailabilityService.cs
?   ?   ??? INotificationQueue.cs
?   ??? Orchestrators/                            # Coordination logic
?   ?   ??? ReservationOrchestrator.cs
?   ??? Validators/                               # Infrastructure validations
?       ??? ReservationInfrastructureValidator.cs
?
??? EateryBook.ReservationService.Services/       # Service Adapter (Parallel)
?   ??? ReservationBusinessAdapter.cs             # Implements IReservationOrchestrator
?   ??? AvailabilityCalculationAdapter.cs         # Business logic
?   ??? DTOs/                                     # Adapter-owned DTOs
?   ?   ??? CreateReservationRequest.cs
?   ?   ??? ReservationDto.cs
?   ?   ??? TimeSlotDto.cs
?   ??? DependencyInjection.cs                    # IoC: services.AddScoped<I, Impl>()
?
??? EateryBook.ReservationService.Infrastructure/ # Infrastructure Adapter (Parallel)
?   ??? Persistence/
?   ?   ??? SqlServerAdapter.cs                   # Implements IReservationRepository
?   ?   ??? ReservationDbContext.cs
?   ?   ??? DTOs/
?   ?       ??? ReservationDbDto.cs
?   ??? Messaging/
?   ?   ??? ServiceBusAdapter.cs                  # Implements INotificationQueue
?   ?   ??? DTOs/
?   ?       ??? NotificationMessage.cs
?   ??? Caching/
?   ?   ??? RedisAdapter.cs                       # Implements ICacheService
?   ??? DependencyInjection.cs                    # IoC: services.AddScoped<I, Impl>()
?
??? EateryBook.ReservationService.Api/            # Startup & API Layer
    ??? Program.cs                                # Entry point + DI wiring
    ??? Controllers/                              # HTTP endpoints
    ?   ??? ReservationsController.cs
    ??? Middleware/                               # Request/Response processing
    ?   ??? AuthenticationMiddleware.cs
    ?   ??? ExceptionHandlingMiddleware.cs
    ?   ??? LoggingMiddleware.cs
    ??? Workers/                                  # Background initialization
        ??? DatabaseMigrationWorker.cs
```

### Dependency Injection Registration

**Program.cs (Startup):**
```csharp
// Domain - no registration (no dependencies)

// Application - register orchestrators
builder.Services.AddScoped<IReservationOrchestrator, ReservationOrchestrator>();

// Services Adapter - call its DI registration
builder.Services.AddServiceAdapters();

// Infrastructure Adapter - call its DI registration
builder.Services.AddInfrastructureAdapters(builder.Configuration);

// API - controllers and middleware
builder.Services.AddControllers();
```

**Services/DependencyInjection.cs:**
```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddServiceAdapters(
        this IServiceCollection services)
    {
        services.AddScoped<IReservationOrchestrator, ReservationBusinessAdapter>();
        services.AddScoped<IAvailabilityService, AvailabilityCalculationAdapter>();
        
        return services;
    }
}
```

**Infrastructure/DependencyInjection.cs:**
```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructureAdapters(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // Database
        services.AddDbContext<ReservationDbContext>(options =>
            options.UseSqlServer(configuration.GetConnectionString("Database")));
        
        services.AddScoped<IReservationRepository, SqlServerAdapter>();
        
        // Messaging
        services.AddSingleton<INotificationQueue, ServiceBusAdapter>();
        
        // Caching
        services.AddStackExchangeRedisCache(options =>
            options.Configuration = configuration.GetConnectionString("Redis"));
        
        services.AddScoped<ICacheService, RedisAdapter>();
        
        return services;
    }
}
```

---

## Domain: User Management (Technical)

### Technology Stack
- **.NET 10 C#** (backend API)
- **ASP.NET Core Identity** (authentication)
- **JWT Bearer Tokens** (authentication)
- **Azure SQL Server** (data storage)
- **React + TypeScript** (frontend)

---

### Epic: USER-001 - Authentication & Authorization

#### Technical Architecture

**Authentication Flow:**

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant UserManager
    participant TokenService
    participant Database
    
    User->>Frontend: Submit credentials
    Frontend->>API: POST /api/auth/login
    API->>UserManager: ValidateCredentials()
    UserManager->>Database: Query user
    Database-->>UserManager: User data
    UserManager->>UserManager: CheckPasswordAsync()
    UserManager-->>API: Validation result
    
    alt Credentials Valid
        API->>TokenService: GenerateTokens(user)
        TokenService-->>API: Access + Refresh tokens
        API-->>Frontend: 200 OK + tokens
        Frontend->>Frontend: Store in HttpOnly cookies
        Frontend-->>User: Login success
    else Credentials Invalid
        API-->>Frontend: 401 Unauthorized
        Frontend-->>User: Login failed
    end
    
    Note over Frontend,API: Subsequent Requests
    User->>Frontend: Access protected resource
    Frontend->>API: Request + Authorization: Bearer {token}
    API->>API: Validate JWT token
    
    alt Token Valid
        API->>Database: Fetch protected data
        Database-->>API: Data
        API-->>Frontend: 200 OK + data
        Frontend-->>User: Display data
    else Token Invalid/Expired
        API-->>Frontend: 401 Unauthorized
        Frontend->>API: Refresh token request
        API->>TokenService: ValidateRefreshToken()
        TokenService-->>API: New access token
        API-->>Frontend: New tokens
        Frontend->>Frontend: Update stored tokens
    end
```

#### Story: USER-001-F01-S01 - Basic Email Registration

**Technical Implementation:**

**Database Schema:**
```sql
CREATE TABLE [dbo].[Users] (
    [UserId] uniqueidentifier PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    [Email] nvarchar(255) NOT NULL UNIQUE,
    [PasswordHash] nvarchar(max) NOT NULL,
    [EmailConfirmed] bit NOT NULL DEFAULT 0,
    [PhoneNumber] nvarchar(20),
    [PhoneNumberConfirmed] bit NOT NULL DEFAULT 0,
    [TwoFactorEnabled] bit NOT NULL DEFAULT 0,
    [LockoutEnd] datetimeoffset,
    [LockoutEnabled] bit NOT NULL DEFAULT 1,
    [AccessFailedCount] int NOT NULL DEFAULT 0,
    [CreatedAt] datetime2 NOT NULL DEFAULT SYSUTCDATETIME(),
    [ModifiedAt] datetime2 NOT NULL DEFAULT SYSUTCDATETIME(),
    
    -- Temporal table for audit
    [SysStartTime] datetime2 GENERATED ALWAYS AS ROW START NOT NULL,
    [SysEndTime] datetime2 GENERATED ALWAYS AS ROW END NOT NULL,
    PERIOD FOR SYSTEM_TIME ([SysStartTime], [SysEndTime])
)
WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = [dbo].[UsersHistory]));

CREATE NONCLUSTERED INDEX IX_Users_Email ON [dbo].[Users]([Email]);
CREATE NONCLUSTERED INDEX IX_Users_CreatedAt ON [dbo].[Users]([CreatedAt]);
```

**C# Entity:**
```csharp
public class User : IdentityUser<Guid>
{
    public Guid UserId { get; set; }
    public string Email { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime ModifiedAt { get; set; }
    
    // Navigation properties
    public UserProfile Profile { get; set; }
    public ICollection<UserPreference> Preferences { get; set; }
    public ICollection<Reservation> Reservations { get; set; }
}
```

**API Endpoint:**
```csharp
[ApiController]
[Route("api/auth")]
public class AuthenticationController : ControllerBase
{
    private readonly UserManager<User> _userManager;
    private readonly ITokenService _tokenService;
    
    [HttpPost("register")]
    [ProducesResponseType(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<UserDto>> Register(
        [FromBody] RegisterRequest request)
    {
        // Validate request
        if (!ModelState.IsValid)
            return BadRequest(ModelState);
        
        // Check if email exists
        var existingUser = await _userManager.FindByEmailAsync(request.Email);
        if (existingUser != null)
            return BadRequest(new { Error = "Email already registered" });
        
        // Validate age (18+)
        var age = DateTime.UtcNow.Year - request.DateOfBirth.Year;
        if (age < 18)
            return BadRequest(new { Error = "Must be 18 or older" });
        
        // Create user
        var user = new User
        {
            UserId = Guid.NewGuid(),
            Email = request.Email,
            UserName = request.Email,
            EmailConfirmed = false,
            CreatedAt = DateTime.UtcNow
        };
        
        var result = await _userManager.CreateAsync(user, request.Password);
        if (!result.Succeeded)
            return BadRequest(new { Errors = result.Errors });
        
        // Send verification email
        var token = await _userManager.GenerateEmailConfirmationTokenAsync(user);
        await _emailService.SendVerificationEmailAsync(user.Email, token);
        
        return CreatedAtAction(nameof(GetUser), new { id = user.UserId }, 
            new UserDto(user));
    }
}
```

**Request/Response Models:**
```csharp
public record RegisterRequest(
    string Email,
    string Password,
    string FirstName,
    string LastName,
    DateTime DateOfBirth
);

public record UserDto(
    Guid UserId,
    string Email,
    string FirstName,
    string LastName,
    bool EmailConfirmed
);
```

---

#### Story: USER-001-F01-S02 - JWT Token Generation

**Technical Implementation:**

**Token Service:**
```csharp
public class TokenService : ITokenService
{
    private readonly IConfiguration _configuration;
    
    public TokenPair GenerateTokens(User user)
    {
        var accessToken = GenerateAccessToken(user);
        var refreshToken = GenerateRefreshToken();
        
        return new TokenPair(accessToken, refreshToken);
    }
    
    private string GenerateAccessToken(User user)
    {
        var claims = new[]
        {
            new Claim(ClaimTypes.NameIdentifier, user.UserId.ToString()),
            new Claim(ClaimTypes.Email, user.Email),
            new Claim("email_verified", user.EmailConfirmed.ToString())
        };
        
        var key = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(_configuration["Jwt:Secret"]));
        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
        
        var token = new JwtSecurityToken(
            issuer: _configuration["Jwt:Issuer"],
            audience: _configuration["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(15),
            signingCredentials: creds
        );
        
        return new JwtSecurityTokenHandler().WriteToken(token);
    }
    
    private string GenerateRefreshToken()
    {
        var randomBytes = new byte[64];
        using var rng = RandomNumberGenerator.Create();
        rng.GetBytes(randomBytes);
        return Convert.ToBase64String(randomBytes);
    }
}
```

**Token Configuration (appsettings.json):**
```json
{
  "Jwt": {
    "Secret": "stored-in-azure-key-vault",
    "Issuer": "https://api.eaterybook.com",
    "Audience": "https://eaterybook.com",
    "AccessTokenExpirationMinutes": 15,
    "RefreshTokenExpirationDays": 7
  }
}
```

**Program.cs Configuration:**
```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = builder.Configuration["Jwt:Issuer"],
        ValidAudience = builder.Configuration["Jwt:Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Secret"]))
    };
});
```

---

## Domain: Restaurant Management (Technical)

### Epic: REST-001 - Restaurant Onboarding & Profiles

#### Story: REST-001-F02-S02 - Location & Address with Geocoding

**Technical Implementation:**

**Google Maps Geocoding API Integration:**

```csharp
public class GoogleMapsGeocodingService : IGeocodingService
{
    private readonly HttpClient _httpClient;
    private readonly string _apiKey;
    
    public async Task<GeocodingResult> GeocodeAddressAsync(string address)
    {
        var encodedAddress = Uri.EscapeDataString(address);
        var url = $"https://maps.googleapis.com/maps/api/geocode/json?" +
                  $"address={encodedAddress}&key={_apiKey}";
        
        var response = await _httpClient.GetAsync(url);
        response.EnsureSuccessStatusCode();
        
        var json = await response.Content.ReadAsStringAsync();
        var result = JsonSerializer.Deserialize<GoogleGeocodingResponse>(json);
        
        if (result.Status != "OK" || result.Results.Length == 0)
            throw new GeocodingException("Address not found");
        
        var location = result.Results[0];
        return new GeocodingResult
        {
            FormattedAddress = location.FormattedAddress,
            Latitude = location.Geometry.Location.Lat,
            Longitude = location.Geometry.Location.Lng,
            City = GetAddressComponent(location, "locality"),
            State = GetAddressComponent(location, "administrative_area_level_1"),
            ZipCode = GetAddressComponent(location, "postal_code"),
            Country = GetAddressComponent(location, "country")
        };
    }
    
    private string GetAddressComponent(
        GoogleGeocodingResult result, string type)
    {
        return result.AddressComponents
            .FirstOrDefault(c => c.Types.Contains(type))
            ?.LongName ?? string.Empty;
    }
}
```

**Database Schema:**
```sql
CREATE TABLE [dbo].[Restaurants] (
    [RestaurantId] uniqueidentifier PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    [Name] nvarchar(200) NOT NULL,
    [Description] nvarchar(2000),
    [Address] nvarchar(500) NOT NULL,
    [City] nvarchar(100) NOT NULL,
    [State] nvarchar(50) NOT NULL,
    [ZipCode] nvarchar(20) NOT NULL,
    [Latitude] decimal(10, 8) NOT NULL,
    [Longitude] decimal(11, 8) NOT NULL,
    [PhoneNumber] nvarchar(20),
    [Email] nvarchar(255),
    [Website] nvarchar(500),
    [PriceRange] tinyint NOT NULL, -- 1=$, 2=$$, 3=$$$, 4=$$$$
    [Capacity] int NOT NULL,
    [IsActive] bit NOT NULL DEFAULT 1,
    [CreatedAt] datetime2 NOT NULL DEFAULT SYSUTCDATETIME(),
    [ModifiedAt] datetime2 NOT NULL DEFAULT SYSUTCDATETIME(),
    
    -- Spatial index for geolocation queries
    [Location] geography AS geography::Point([Latitude], [Longitude], 4326) PERSISTED,
    
    -- Temporal table
    [SysStartTime] datetime2 GENERATED ALWAYS AS ROW START NOT NULL,
    [SysEndTime] datetime2 GENERATED ALWAYS AS ROW END NOT NULL,
    PERIOD FOR SYSTEM_TIME ([SysStartTime], [SysEndTime])
)
WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = [dbo].[RestaurantsHistory]));

CREATE SPATIAL INDEX SIX_Restaurants_Location 
    ON [dbo].[Restaurants]([Location])
    WITH (GRIDS = (MEDIUM, MEDIUM, MEDIUM, MEDIUM));

CREATE NONCLUSTERED INDEX IX_Restaurants_City 
    ON [dbo].[Restaurants]([City]);
CREATE NONCLUSTERED INDEX IX_Restaurants_IsActive 
    ON [dbo].[Restaurants]([IsActive]);
```

---

## Domain: Reservation Management (Technical)

### Epic: RES-001 - Core Reservation Engine

#### Reservation Creation Flow

```mermaid
flowchart TD
    Start([User Requests Reservation]) --> Validate{Validate<br/>Business Rules}
    
    Validate -->|RS-001: Time| CheckTime{1 hour advance?<br/>< 90 days?}
    CheckTime -->|No| Error1[Return Error:<br/>Invalid Time]
    CheckTime -->|Yes| CheckHours{Restaurant<br/>Open?}
    
    CheckHours -->|No| Error2[Return Error:<br/>Restaurant Closed]
    CheckHours -->|Yes| CheckCapacity{Party Size<br/>Valid?}
    
    CheckCapacity -->|No| Error3[Return Error:<br/>Exceeds Capacity]
    CheckCapacity -->|Yes| StartTx[Begin Transaction<br/>IsolationLevel.Serializable]
    
    StartTx --> LockTable[Find & Lock Available Table<br/>WITH UPDLOCK, ROWLOCK]
    
    LockTable --> TableFound{Table<br/>Available?}
    TableFound -->|No| Rollback1[Rollback Transaction]
    Rollback1 --> Error4[Return Error:<br/>No Tables Available]
    
    TableFound -->|Yes| CreateRes[Create Reservation Record]
    CreateRes --> GenConf[Generate Confirmation Number]
    GenConf --> SaveDB[Save to Database]
    
    SaveDB --> SaveSuccess{Save<br/>Success?}
    SaveSuccess -->|No| Rollback2[Rollback Transaction]
    Rollback2 --> Error5[Return Error:<br/>Database Error]
    
    SaveSuccess -->|Yes| Commit[Commit Transaction]
    Commit --> QueueNotif[Queue Confirmation Notifications]
    QueueNotif --> Success[Return Success:<br/>Reservation Created]
    
    Error1 --> End([End])
    Error2 --> End
    Error3 --> End
    Error4 --> End
    Error5 --> End
    Success --> End
    
    style Start fill:#e3f2fd
    style Validate fill:#fff3e0
    style StartTx fill:#f3e5f5
    style LockTable fill:#ffebee
    style Commit fill:#e8f5e9
    style Success fill:#c8e6c9
    style Error1 fill:#ffcdd2
    style Error2 fill:#ffcdd2
    style Error3 fill:#ffcdd2
    style Error4 fill:#ffcdd2
    style Error5 fill:#ffcdd2
```

#### Double-Booking Prevention Architecture

```mermaid
graph LR
    subgraph Request1["Request 1<br/>(User A)"]
        R1[Request Table 5<br/>6:00 PM]
    end
    
    subgraph Request2["Request 2<br/>(User B)"]
        R2[Request Table 5<br/>6:00 PM]
    end
    
    subgraph Database["SQL Server Database"]
        Lock["Row-Level Lock<br/>WITH (UPDLOCK, ROWLOCK)"]
        Table5[("Table 5<br/>Status: Available")]
    end
    
    R1 -->|1. Acquire Lock| Lock
    Lock -.->|Locked| Table5
    R2 -->|2. Wait for Lock| Lock
    
    Lock -->|3. Check Availability| Table5
    Table5 -->|Available| Update1[4. Update:<br/>Table 5 ? Reserved]
    Update1 -->|5. Release Lock| Complete1[Request 1: SUCCESS]
    
    Complete1 -.->|6. Acquire Lock| Lock
    Lock -->|7. Check Availability| Table5
    Table5 -->|Reserved| Complete2[Request 2: FAIL<br/>Table No Longer Available]
    
    style Request1 fill:#e3f2fd
    style Request2 fill:#fff3e0
    style Database fill:#f3e5f5
    style Lock fill:#ffebee
    style Complete1 fill:#c8e6c9
    style Complete2 fill:#ffcdd2
```

#### Story: RES-001-F02-S03 - Table Reservation Locking

**Technical Implementation:**

**Preventing Double-Bookings with SQL Server Row Locking:**
```csharp
public class ReservationService : IReservationService
{
    private readonly ApplicationDbContext _context;
    
    public async Task<Result<Reservation>> CreateReservationAsync(
        CreateReservationRequest request)
    {
        using var transaction = await _context.Database
            .BeginTransactionAsync(IsolationLevel.Serializable);
        
        try
        {
            // Step 1: Validate business rules
            var validation = await ValidateReservationAsync(request);
            if (!validation.IsValid)
                return Result<Reservation>.Failure(validation.Errors);
            
            // Step 2: Find available table with row lock
            var availableTable = await FindAvailableTableAsync(
                request.RestaurantId,
                request.DateTime,
                request.PartySize);
            
            if (availableTable == null)
                return Result<Reservation>.Failure(
                    "No tables available for requested time");
            
            // Step 3: Create reservation
            var reservation = new Reservation
            {
                ReservationId = Guid.NewGuid(),
                UserId = request.UserId,
                RestaurantId = request.RestaurantId,
                TableId = availableTable.TableId,
                ReservationDateTime = request.DateTime,
                PartySize = request.PartySize,
                Status = ReservationStatus.Pending,
                ConfirmationNumber = GenerateConfirmationNumber(),
                CreatedAt = DateTime.UtcNow
            };
            
            _context.Reservations.Add(reservation);
            await _context.SaveChangesAsync();
            
            // Step 4: Commit transaction
            await transaction.CommitAsync();
            
            // Step 5: Queue notifications (outside transaction)
            await _notificationQueue.QueueConfirmationAsync(reservation.ReservationId);
            
            return Result<Reservation>.Success(reservation);
        }
        catch (DbUpdateException ex)
        {
            await transaction.RollbackAsync();
            
            // Check if it's a concurrency issue
            if (ex.InnerException?.Message.Contains("deadlock") == true)
            {
                // Retry logic (up to 3 times)
                // ... retry implementation
            }
            
            return Result<Reservation>.Failure(
                "Unable to create reservation. Please try again.");
        }
    }
    
    private async Task<Table?> FindAvailableTableAsync(
        Guid restaurantId, DateTime dateTime, int partySize)
    {
        // SQL query with UPDLOCK hint to lock rows during read
        var sql = @"
            SELECT TOP 1 t.*
            FROM Tables t WITH (UPDLOCK, ROWLOCK)
            WHERE t.RestaurantId = @RestaurantId
              AND t.Capacity >= @PartySize
              AND t.IsActive = 1
              AND NOT EXISTS (
                  SELECT 1
                  FROM Reservations r WITH (NOLOCK)
                  WHERE r.TableId = t.TableId
                    AND r.Status IN ('Pending', 'Confirmed', 'Seated')
                    AND (
                        -- Check for overlap with existing reservations
                        (r.ReservationDateTime <= @DateTime 
                         AND DATEADD(MINUTE, @Duration + @Buffer, r.ReservationDateTime) > @DateTime)
                        OR
                        (r.ReservationDateTime < DATEADD(MINUTE, @Duration, @DateTime)
                         AND r.ReservationDateTime >= @DateTime)
                    )
              )
            ORDER BY t.Capacity ASC"; // Smallest table first
        
        return await _context.Tables
            .FromSqlRaw(sql,
                new SqlParameter("@RestaurantId", restaurantId),
                new SqlParameter("@PartySize", partySize),
                new SqlParameter("@DateTime", dateTime),
                new SqlParameter("@Duration", 120), // 2 hours default
                new SqlParameter("@Buffer", 30)) // 30-min buffer
            .FirstOrDefaultAsync();
    }
}
```

**Confirmation Number Generation:**
```csharp
private string GenerateConfirmationNumber()
{
    const string chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789"; // Exclude confusing chars
    var random = new Random();
    var code = new char[8];
    
    for (int i = 0; i < 8; i++)
    {
        code[i] = chars[random.Next(chars.Length)];
    }
    
    // Check uniqueness
    var confirmationNumber = new string(code);
    while (_context.Reservations.Any(r => r.ConfirmationNumber == confirmationNumber))
    {
        // Regenerate if collision
        for (int i = 0; i < 8; i++)
        {
            code[i] = chars[random.Next(chars.Length)];
        }
        confirmationNumber = new string(code);
    }
    
    return confirmationNumber;
}
```

---

### Epic: RES-002 - Availability Calculation System

#### Availability Calculation Architecture

```mermaid
flowchart LR
    subgraph Client["Client Request"]
        Search[Search:<br/>Restaurant + Date + Party Size]
    end
    
    subgraph Cache["Redis Cache Layer"]
        CheckCache{Cache<br/>Hit?}
        CacheStore[(Cached Availability<br/>TTL: 5 minutes)]
    end
    
    subgraph Calculation["Availability Service"]
        CallSP[Call Stored Procedure:<br/>usp_GetAvailableTimeSlots]
        Generate[Generate Time Slots<br/>30-min intervals]
        CheckTables[Check Table Availability<br/>for Each Slot]
        Buffer[Apply 30-min Buffer<br/>Between Reservations]
    end
    
    subgraph Database["SQL Server"]
        Hours[(Operating Hours)]
        Tables[(Tables)]
        Reservations[(Existing Reservations)]
    end
    
    Search --> CheckCache
    CheckCache -->|Hit| ReturnCached[Return Cached Results]
    CheckCache -->|Miss| CallSP
    
    CallSP --> Hours
    CallSP --> Tables
    CallSP --> Reservations
    
    Hours --> Generate
    Tables --> CheckTables
    Reservations --> CheckTables
    
    Generate --> CheckTables
    CheckTables --> Buffer
    Buffer --> Results[Available Time Slots]
    Results --> CacheStore
    Results --> Client
    ReturnCached --> Client
    
    style Client fill:#e3f2fd
    style Cache fill:#fff3e0
    style Calculation fill:#f3e5f5
    style Database fill:#e8f5e9
    style CacheStore fill:#ffecb3
```

#### Time Slot Generation Logic

```mermaid
gantt
    title Restaurant Time Slots (6:00 PM Example)
    dateFormat HH:mm
    axisFormat %H:%M
    
    section Table 1
    Reservation A (4 people) :done, r1, 18:00, 2h
    Buffer Time             :crit, b1, 20:00, 30m
    Available               :active, a1, 20:30, 1h
    
    section Table 2
    Available               :active, a2, 18:00, 2h
    Reservation B (2 people) :done, r2, 20:00, 2h
    Buffer Time             :crit, b2, 22:00, 30m
    
    section Table 3
    Available               :active, a3, 18:00, 4h
```

**Time Slot Calculation:**
- **Reservation Duration:** 2 hours (configurable)
- **Buffer Time:** 30 minutes (table turnover)
- **Time Slot Interval:** 30 minutes
- **Available Slot:** No overlapping reservations + buffer

#### Story: RES-002-F02-S01 - Check Slot Availability

**Technical Implementation:**

**Stored Procedure for Performance:**

```sql
CREATE PROCEDURE [dbo].[usp_GetAvailableTimeSlots]
    @RestaurantId uniqueidentifier,
    @Date date,
    @PartySize int
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Get restaurant operating hours for the given date
    DECLARE @DayOfWeek int = DATEPART(WEEKDAY, @Date);
    DECLARE @OpenTime time, @CloseTime time;
    
    SELECT @OpenTime = OpenTime, @CloseTime = CloseTime
    FROM RestaurantOperatingHours
    WHERE RestaurantId = @RestaurantId
      AND DayOfWeek = @DayOfWeek
      AND IsActive = 1;
    
    -- If closed, return empty
    IF @OpenTime IS NULL OR @CloseTime IS NULL
        RETURN;
    
    -- Generate 30-minute time slots
    WITH TimeSlots AS (
        SELECT DATEADD(MINUTE, number * 30, 
                       CAST(@Date AS datetime) + CAST(@OpenTime AS datetime)) AS SlotTime
        FROM master..spt_values
        WHERE type = 'P'
          AND DATEADD(MINUTE, number * 30, CAST(@OpenTime AS datetime)) < CAST(@CloseTime AS datetime)
    ),
    AvailableTables AS (
        SELECT 
            ts.SlotTime,
            COUNT(DISTINCT t.TableId) AS AvailableTableCount
        FROM TimeSlots ts
        CROSS JOIN Tables t
        WHERE t.RestaurantId = @RestaurantId
          AND t.Capacity >= @PartySize
          AND t.IsActive = 1
          AND NOT EXISTS (
              SELECT 1
              FROM Reservations r
              WHERE r.TableId = t.TableId
                AND r.Status IN ('Pending', 'Confirmed', 'Seated')
                AND r.ReservationDateTime <= ts.SlotTime
                AND DATEADD(MINUTE, 150, r.ReservationDateTime) > ts.SlotTime
                -- 150 = 120 min (duration) + 30 min (buffer)
          )
        GROUP BY ts.SlotTime
    )
    SELECT 
        SlotTime,
        AvailableTableCount,
        CASE 
            WHEN AvailableTableCount > 0 THEN 1 
            ELSE 0 
        END AS IsAvailable
    FROM AvailableTables
    ORDER BY SlotTime;
END
```

**C# Service Layer:**
```csharp
public class AvailabilityService : IAvailabilityService
{
    private readonly ApplicationDbContext _context;
    private readonly IDistributedCache _cache;
    
    public async Task<List<TimeSlotDto>> GetAvailableTimeSlotsAsync(
        Guid restaurantId, DateTime date, int partySize)
    {
        // Check cache first
        var cacheKey = $"availability:{restaurantId}:{date:yyyy-MM-dd}:{partySize}";
        var cached = await _cache.GetStringAsync(cacheKey);
        
        if (cached != null)
            return JsonSerializer.Deserialize<List<TimeSlotDto>>(cached);
        
        // Call stored procedure
        var slots = await _context.TimeSlots
            .FromSqlRaw("EXEC usp_GetAvailableTimeSlots @RestaurantId, @Date, @PartySize",
                new SqlParameter("@RestaurantId", restaurantId),
                new SqlParameter("@Date", date.Date),
                new SqlParameter("@PartySize", partySize))
            .ToListAsync();
        
        // Cache for 5 minutes
        var options = new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
        };
        await _cache.SetStringAsync(cacheKey, 
            JsonSerializer.Serialize(slots), options);
        
        return slots;
    }
}
```

---

## Domain: Search & Discovery (Technical)

### Epic: SEARCH-001 - Restaurant Search Engine

#### Search Architecture with Elasticsearch

```mermaid
flowchart TB
    subgraph User["User Interface"]
        SearchBox[Search Box:<br/>'Italian restaurants near me']
        Filters[Filters:<br/>Cuisine, Price, Distance]
        Results[Search Results<br/>with Highlighting]
    end
    
    subgraph API["Search API Service"]
        Receive[Receive Search Request]
        BuildQuery[Build Elasticsearch Query]
        Execute[Execute Search]
        Transform[Transform Results<br/>to DTOs]
    end
    
    subgraph Elastic["Elasticsearch Cluster"]
        Index[("restaurants Index<br/>Shards: 3<br/>Replicas: 1")]
        Analyzer[Custom Analyzer:<br/>Synonyms, Stemming]
        Score[Relevance Scoring:<br/>Name boost: 2x]
    end
    
    subgraph Indexing["Real-Time Indexing"]
        RestaurantEvent[Restaurant Created/Updated]
        EventBus[Azure Service Bus]
        IndexWorker[Indexing Worker Service]
    end
    
    SearchBox --> Receive
    Filters --> Receive
    Receive --> BuildQuery
    BuildQuery --> Execute
    
    Execute --> Analyzer
    Analyzer --> Index
    Index --> Score
    Score --> Transform
    Transform --> Results
    
    RestaurantEvent --> EventBus
    EventBus --> IndexWorker
    IndexWorker --> Index
    
    style User fill:#e3f2fd
    style API fill:#fff4e1
    style Elastic fill:#f3e5f5
    style Indexing fill:#e8f5e9
```

#### Geolocation Search Flow

```mermaid
flowchart LR
    subgraph Input["User Input"]
        Location[User Location:<br/>Lat: 30.2672<br/>Lon: -97.7431]
        Radius[Search Radius:<br/>10 miles]
    end
    
    subgraph Query["Geo Query"]
        GeoFilter[Geo Distance Filter:<br/>Point within radius]
        DistanceCalc[Calculate Distance:<br/>Haversine formula]
    end
    
    subgraph Results["Search Results"]
        Sort[Sort by:<br/>1. Relevance<br/>2. Distance]
        Display[Display:<br/>Name, Cuisine<br/>1.2 miles away]
    end
    
    subgraph Database["SQL Server"]
        Spatial[Spatial Index:<br/>Geography column]
    end
    
    Location --> GeoFilter
    Radius --> GeoFilter
    GeoFilter --> Elastic
    
    Elastic[("Elasticsearch<br/>geo_point field")] --> DistanceCalc
    DistanceCalc --> Sort
    Sort --> Display
    
    Note1[Fallback to SQL:<br/>If Elasticsearch unavailable] -.-> Spatial
    Spatial -.-> DistanceCalc
    
    style Input fill:#e3f2fd
    style Query fill:#fff3e0
    style Results fill:#e8f5e9
    style Database fill:#f3e5f5
```

#### Story: SEARCH-001-F01-S03 - Real-Time Restaurant Indexing

**Technical Implementation:**

**Elasticsearch Index Mapping:**

```json
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "restaurant_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "asciifolding", "restaurant_synonym"]
        }
      },
      "filter": {
        "restaurant_synonym": {
          "type": "synonym",
          "synonyms": [
            "pizza => pizzeria",
            "cafe => coffee shop",
            "bar => pub, tavern"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "restaurantId": { "type": "keyword" },
      "name": {
        "type": "text",
        "analyzer": "restaurant_analyzer",
        "fields": {
          "keyword": { "type": "keyword" },
          "suggest": { "type": "completion" }
        }
      },
      "description": {
        "type": "text",
        "analyzer": "restaurant_analyzer"
      },
      "cuisineTypes": { "type": "keyword" },
      "priceRange": { "type": "integer" },
      "location": { "type": "geo_point" },
      "address": { "type": "text" },
      "city": { "type": "keyword" },
      "state": { "type": "keyword" },
      "capacity": { "type": "integer" },
      "isActive": { "type": "boolean" },
      "createdAt": { "type": "date" }
    }
  }
}
```

**Indexing Service:**
```csharp
public class RestaurantIndexingService : IRestaurantIndexingService
{
    private readonly IElasticClient _elasticClient;
    
    public async Task IndexRestaurantAsync(Restaurant restaurant)
    {
        var document = new RestaurantDocument
        {
            RestaurantId = restaurant.RestaurantId.ToString(),
            Name = restaurant.Name,
            Description = restaurant.Description,
            CuisineTypes = restaurant.Cuisines.Select(c => c.Name).ToArray(),
            PriceRange = (int)restaurant.PriceRange,
            Location = new GeoLocation(restaurant.Latitude, restaurant.Longitude),
            Address = restaurant.Address,
            City = restaurant.City,
            State = restaurant.State,
            Capacity = restaurant.Capacity,
            IsActive = restaurant.IsActive,
            CreatedAt = restaurant.CreatedAt
        };
        
        var response = await _elasticClient.IndexDocumentAsync(document);
        
        if (!response.IsValid)
            throw new IndexingException($"Failed to index restaurant: {response.ServerError}");
    }
    
    public async Task<SearchResult<RestaurantDocument>> SearchAsync(
        SearchRequest request)
    {
        var searchResponse = await _elasticClient.SearchAsync<RestaurantDocument>(s => s
            .Index("restaurants")
            .From(request.Skip)
            .Size(request.Take)
            .Query(q => q
                .Bool(b => b
                    .Must(
                        // Full-text search on name and description
                        m => m.MultiMatch(mm => mm
                            .Query(request.Query)
                            .Fields(f => f
                                .Field(r => r.Name, boost: 2.0)
                                .Field(r => r.Description)
                            )
                        )
                    )
                    .Filter(
                        // Cuisine filter
                        f => request.CuisineTypes.Any() 
                            ? f.Terms(t => t.Field(r => r.CuisineTypes).Terms(request.CuisineTypes))
                            : f.MatchAll(),
                        // Price filter
                        f => request.PriceRanges.Any()
                            ? f.Terms(t => t.Field(r => r.PriceRange).Terms(request.PriceRanges))
                            : f.MatchAll(),
                        // Active only
                        f => f.Term(t => t.Field(r => r.IsActive).Value(true)),
                        // Geolocation filter
                        f => request.Latitude.HasValue && request.Longitude.HasValue
                            ? f.GeoDistance(g => g
                                .Field(r => r.Location)
                                .Location(request.Latitude.Value, request.Longitude.Value)
                                .Distance($"{request.RadiusMiles ?? 10}mi")
                            )
                            : f.MatchAll()
                    )
                )
            )
            .Sort(ss => ss
                .Descending(SortSpecialField.Score) // Relevance first
                .Ascending(r => r.Name.Suffix("keyword")) // Then alphabetical
            )
        );
        
        return new SearchResult<RestaurantDocument>
        {
            Results = searchResponse.Documents.ToList(),
            TotalCount = searchResponse.Total,
            Page = request.Page,
            PageSize = request.PageSize
        };
    }
}
```

---

## Domain: Notifications (Technical)

### Epic: NOTIF-003 - Notification Scheduling & Queue

#### Notification System Architecture

```mermaid
flowchart TB
    subgraph Triggers["Event Triggers"]
        ResCreated[Reservation Created]
        ResCancelled[Reservation Cancelled]
        ResModified[Reservation Modified]
        Scheduler[Scheduled Time<br/>24h / 2h before]
    end
    
    subgraph Queue["Azure Service Bus"]
        ImmediateQ[notifications-immediate<br/>Queue]
        ScheduledQ[notifications-scheduled<br/>Queue]
        DeadLetterQ[Dead Letter Queue<br/>Max retries: 3]
    end
    
    subgraph Worker["Notification Worker Service"]
        Processor[Message Processor<br/>Background Service]
        Channels{Check User<br/>Preferences}
        Retry{Retry<br/>Logic}
    end
    
    subgraph Delivery["Delivery Services"]
        EmailSvc[Email Service<br/>SendGrid]
        SmsSvc[SMS Service<br/>Twilio]
    end
    
    subgraph Tracking["Tracking & Monitoring"]
        DB[(Notification Log<br/>SQL Server)]
        Webhook[SendGrid Webhook<br/>Delivery Status]
        Alerts[Azure Monitor<br/>Failure Alerts]
    end
    
    ResCreated --> ImmediateQ
    ResCancelled --> ImmediateQ
    ResModified --> ImmediateQ
    Scheduler --> ScheduledQ
    
    ImmediateQ --> Processor
    ScheduledQ --> Processor
    
    Processor --> Channels
    Channels -->|Email Enabled| EmailSvc
    Channels -->|SMS Enabled| SmsSvc
    
    EmailSvc --> Success{Delivery<br/>Success?}
    SmsSvc --> Success
    
    Success -->|Yes| DB
    Success -->|No| Retry
    
    Retry -->|Attempt < 3| Processor
    Retry -->|Attempt >= 3| DeadLetterQ
    
    DB --> Webhook
    Webhook --> DB
    DeadLetterQ --> Alerts
    
    style Triggers fill:#e3f2fd
    style Queue fill:#fff3e0
    style Worker fill:#f3e5f5
    style Delivery fill:#e8f5e9
    style Tracking fill:#ffebee
```

#### Notification Lifecycle Flow

```mermaid
stateDiagram-v2
    [*] --> Queued: Reservation Event
    
    Queued --> Processing: Worker Picks Up
    
    Processing --> CheckPreferences: Load User Settings
    
    CheckPreferences --> SendEmail: Email Enabled
    CheckPreferences --> SendSMS: SMS Enabled
    CheckPreferences --> Both: Both Enabled
    CheckPreferences --> Skip: All Disabled
    
    SendEmail --> Sent: Success
    SendSMS --> Sent: Success
    Both --> Sent: Success
    
    SendEmail --> Failed: Error
    SendSMS --> Failed: Error
    Both --> Failed: Error
    
    Failed --> Retry1: Attempt 1
    Retry1 --> Processing: Delay 1 min
    
    Failed --> Retry2: Attempt 2
    Retry2 --> Processing: Delay 5 min
    
    Failed --> Retry3: Attempt 3
    Retry3 --> Processing: Delay 15 min
    
    Failed --> DeadLetter: Max Retries Exceeded
    
    Sent --> Delivered: Confirmed
    Sent --> Opened: User Opened
    Opened --> Clicked: User Clicked Link
    
    Delivered --> [*]
    Clicked --> [*]
    DeadLetter --> [*]
    Skip --> [*]
    
    note right of Queued
        Messages stored in
        Azure Service Bus
    end note
    
    note right of DeadLetter
        Alert sent to
        Operations Team
    end note
```

#### Reminder Scheduling Logic

```mermaid
timeline
    title Reservation Notification Timeline
    section Booking
        T-0 : Reservation Created
            : Confirmation Email Sent (< 30 sec)
            : Confirmation SMS Sent (< 10 sec)
            : Schedule 24h Reminder
            : Schedule 2h Reminder
    section 24 Hours Before
        T-24h : 24-Hour Reminder Email
              : 24-Hour Reminder SMS
              : "Tomorrow at 7:00 PM"
    section 2 Hours Before
        T-2h : 2-Hour Reminder Email
             : 2-Hour Reminder SMS
             : "Today at 7:00 PM"
             : Include directions
    section At Reservation Time
        T-0 : Guest arrives (ideally)
            : Mark as Seated
    section After Dining
        T+2h : Mark as Completed
             : (Phase 2: Request review)
```

#### Story: NOTIF-003-F01-S03 - Notification Worker Service

**Technical Implementation:**
