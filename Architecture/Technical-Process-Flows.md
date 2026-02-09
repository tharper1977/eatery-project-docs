# EateryBook Platform - Technical Process Flows
## Detailed Workflows & Operational Procedures

**Version:** 1.0  
**Last Updated:** February 8, 2026  
**Status:** Phase 1 MVP Process Flows  
**Owner:** CTO + Engineering Leads

---

## Table of Contents

1. [User Management Flows](#user-management-flows)
2. [Restaurant Management Flows](#restaurant-management-flows)
3. [Reservation Management Flows](#reservation-management-flows)
4. [Search & Discovery Flows](#search--discovery-flows)
5. [Notification Flows](#notification-flows)
6. [Payment Processing Flows (Phase 2)](#payment-processing-flows-phase-2)
7. [Admin Operations Flows](#admin-operations-flows)
8. [Background Job Flows](#background-job-flows)
9. [Error Handling & Recovery Flows](#error-handling--recovery-flows)
10. [Cache Management Flows](#cache-management-flows)

---

## User Management Flows

### Process Flow: User Registration (Email/Password)

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Frontend
    participant APIM as API Gateway
    participant UserService as User Service
    participant Validator
    participant UserManager as ASP.NET Identity
    participant Database as User DB
    participant KeyVault as Key Vault
    participant ServiceBus
    participant EmailWorker as Email Worker
    participant SendGrid
    
    User->>Frontend: Enter registration details
    Frontend->>Frontend: Client-side validation<br/>(email format, password strength)
    
    Frontend->>APIM: POST /api/auth/register<br/>{email, password, profile}
    APIM->>APIM: Rate limit check<br/>(1000 req/min)
    APIM->>APIM: JWT validation (if partial registration)
    
    APIM->>UserService: Forward request
    UserService->>Validator: Validate business rules
    
    Validator->>Validator: Check email format
    Validator->>Validator: Validate age (18+)
    Validator->>Validator: Password complexity check
    
    alt Validation fails
        Validator-->>UserService: Validation errors
        UserService-->>APIM: 400 Bad Request
        APIM-->>Frontend: Error details
        Frontend-->>User: Show validation errors
    else Validation passes
        Validator-->>UserService: Valid
        
        UserService->>Database: Check email uniqueness
        
        alt Email already exists
            Database-->>UserService: Email exists
            UserService-->>APIM: 409 Conflict
            APIM-->>Frontend: "Email already registered"
            Frontend-->>User: Show error + login link
        else Email available
            Database-->>UserService: Email available
            
            UserService->>KeyVault: Get password salt
            KeyVault-->>UserService: Salt value
            
            UserService->>UserManager: CreateAsync(user, password)
            UserManager->>UserManager: Hash password (BCrypt)
            UserManager->>Database: BEGIN TRANSACTION
            UserManager->>Database: INSERT INTO Users
            UserManager->>Database: INSERT INTO UserProfile
            UserManager->>Database: COMMIT TRANSACTION
            
            Database-->>UserManager: User created (UserId)
            UserManager-->>UserService: Success + UserId
            
            UserService->>UserManager: GenerateEmailConfirmationTokenAsync
            UserManager-->>UserService: Verification token
            
            UserService->>ServiceBus: Publish WelcomeEmailMessage<br/>{userId, email, token}
            ServiceBus-->>UserService: Queued
            
            UserService-->>APIM: 201 Created<br/>{userId, email, emailConfirmed: false}
            APIM-->>Frontend: Success response
            Frontend-->>User: "Check your email to verify"
            
            Note over ServiceBus,EmailWorker: Async email processing
            
            ServiceBus->>EmailWorker: Pull message
            EmailWorker->>EmailWorker: Build email template
            EmailWorker->>SendGrid: Send verification email<br/>Link: /verify-email?token={token}
            SendGrid-->>EmailWorker: Accepted (202)
            EmailWorker->>Database: Log notification<br/>(status: Sent)
        end
    end
```

### Process Flow: User Login with JWT

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Frontend
    participant APIM as API Gateway
    participant UserService as User Service
    participant UserManager as ASP.NET Identity
    participant Database as User DB
    participant TokenService
    participant Redis
    participant KeyVault
    
    User->>Frontend: Enter credentials
    Frontend->>APIM: POST /api/auth/login<br/>{email, password}
    
    APIM->>APIM: Rate limit check<br/>(Max 5 attempts per 15 min)
    APIM->>UserService: Forward request
    
    UserService->>Database: SELECT * FROM Users<br/>WHERE Email = @email
    
    alt User not found
        Database-->>UserService: No results
        UserService->>Database: Log failed attempt
        UserService-->>APIM: 401 Unauthorized
        APIM-->>Frontend: "Invalid credentials"
        Frontend-->>User: Show error
    else User found
        Database-->>UserService: User record
        
        UserService->>UserService: Check if account locked<br/>(LockoutEnd > NOW())
        
        alt Account locked
            UserService-->>APIM: 403 Forbidden
            APIM-->>Frontend: "Account locked. Try in X minutes"
            Frontend-->>User: Show lockout message
        else Account active
            UserService->>UserManager: CheckPasswordAsync(user, password)
            UserManager->>UserManager: Verify BCrypt hash
            
            alt Password incorrect
                UserManager-->>UserService: Failed
                UserService->>Database: UPDATE Users<br/>SET AccessFailedCount += 1
                
                alt AccessFailedCount >= 5
                    UserService->>Database: UPDATE Users<br/>SET LockoutEnd = NOW() + 15 minutes
                    UserService-->>APIM: 403 Forbidden<br/>"Account locked"
                else Still attempts remaining
                    UserService-->>APIM: 401 Unauthorized<br/>"X attempts remaining"
                end
                
                APIM-->>Frontend: Error response
                Frontend-->>User: Show error
            else Password correct
                UserManager-->>UserService: Success
                
                UserService->>Database: UPDATE Users SET<br/>AccessFailedCount = 0,<br/>LockoutEnd = NULL,<br/>LastLoginAt = NOW()
                
                UserService->>UserService: Check email verified
                
                alt Email not verified
                    UserService-->>APIM: 403 Forbidden<br/>"Please verify your email"
                    APIM-->>Frontend: Verification required
                    Frontend-->>User: Show resend verification button
                else Email verified
                    UserService->>KeyVault: Get JWT secret
                    KeyVault-->>UserService: Secret key
                    
                    UserService->>TokenService: GenerateTokens(user)
                    
                    TokenService->>TokenService: Create access token<br/>Claims: userId, email, roles<br/>Expiry: 15 minutes
                    
                    TokenService->>TokenService: Create refresh token<br/>Random 64-byte string<br/>Expiry: 7 days
                    
                    TokenService->>Redis: SETEX refresh:{userId}<br/>Value: {refreshToken}<br/>TTL: 7 days
                    
                    TokenService-->>UserService: {accessToken, refreshToken}
                    
                    UserService->>Database: Log successful login<br/>INSERT INTO UserLoginHistory
                    
                    UserService-->>APIM: 200 OK<br/>{accessToken, refreshToken, user}
                    APIM-->>Frontend: Success + tokens
                    
                    Frontend->>Frontend: Store tokens<br/>(HttpOnly cookies)
                    Frontend->>Frontend: Store user profile<br/>(Redux store)
                    
                    Frontend-->>User: Redirect to dashboard
                end
            end
        end
    end
```

### Process Flow: OAuth Social Login (Google)

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Frontend
    participant Google as Google OAuth
    participant APIM as API Gateway
    participant UserService as User Service
    participant Database as User DB
    participant TokenService
    participant ServiceBus
    
    User->>Frontend: Click "Sign in with Google"
    Frontend->>Google: Redirect to OAuth consent<br/>client_id, redirect_uri, scope
    
    Google->>User: Show consent screen
    User->>Google: Grant permissions
    
    Google->>Frontend: Redirect with auth code<br/>?code={authorization_code}
    
    Frontend->>APIM: POST /api/auth/oauth/google/callback<br/>{code}
    APIM->>UserService: Forward request
    
    UserService->>Google: Exchange code for tokens<br/>POST /oauth2/token
    Google-->>UserService: {access_token, id_token}
    
    UserService->>UserService: Decode id_token (JWT)<br/>Extract: email, name, picture
    
    UserService->>Database: SELECT * FROM Users<br/>WHERE Email = @email
    
    alt User exists (linking account)
        Database-->>UserService: Existing user
        
        UserService->>Database: INSERT INTO UserOAuthProviders<br/>{userId, provider: Google, providerId}
        
        UserService->>TokenService: GenerateTokens(user)
        TokenService-->>UserService: {accessToken, refreshToken}
        
        UserService-->>APIM: 200 OK + tokens
        APIM-->>Frontend: Success
        Frontend-->>User: Logged in
    else New user (registration)
        Database-->>UserService: No user found
        
        UserService->>Database: BEGIN TRANSACTION
        
        UserService->>Database: INSERT INTO Users<br/>{email, emailConfirmed: true}
        Database-->>UserService: UserId
        
        UserService->>Database: INSERT INTO UserProfile<br/>{firstName, lastName, pictureUrl}
        
        UserService->>Database: INSERT INTO UserOAuthProviders<br/>{userId, provider: Google, providerId}
        
        UserService->>Database: COMMIT TRANSACTION
        
        UserService->>ServiceBus: Publish WelcomeEmailMessage<br/>(no verification needed)
        
        UserService->>TokenService: GenerateTokens(user)
        TokenService-->>UserService: {accessToken, refreshToken}
        
        UserService-->>APIM: 201 Created + tokens
        APIM-->>Frontend: Success
        Frontend-->>User: Registration complete
    end
```

---

## Restaurant Management Flows

### Process Flow: Restaurant Onboarding Wizard

```mermaid
stateDiagram-v2
    [*] --> Step1_BasicInfo: Start Onboarding
    
    Step1_BasicInfo --> ValidationStep1: Submit
    ValidationStep1 --> Step1_BasicInfo: Validation Failed
    ValidationStep1 --> SaveDraft1: Save for Later
    ValidationStep1 --> Step2_Location: Valid
    
    Step2_Location --> Geocoding: Submit Address
    Geocoding --> GeocodingSuccess: Address Found
    Geocoding --> GeocodingFailed: Address Not Found
    GeocodingFailed --> Step2_Location: Retry
    GeocodingSuccess --> SaveDraft2: Save for Later
    GeocodingSuccess --> Step3_Hours: Continue
    
    Step3_Hours --> ValidationStep3: Submit
    ValidationStep3 --> Step3_Hours: Overlap Detected
    ValidationStep3 --> SaveDraft3: Save for Later
    ValidationStep3 --> Step4_Tables: Valid
    
    Step4_Tables --> ValidationStep4: Submit
    ValidationStep4 --> Step4_Tables: Invalid Capacity
    ValidationStep4 --> SaveDraft4: Save for Later
    ValidationStep4 --> Step5_Photos: Valid
    
    Step5_Photos --> UploadPhotos: Upload Images
    UploadPhotos --> BlobStorage: Store in Azure Blob
    BlobStorage --> SaveDraft5: Save for Later
    BlobStorage --> Step6_Review: Continue
    
    Step6_Review --> PublishCheck: Publish Restaurant
    PublishCheck --> ValidationFinal: Validate All Data
    ValidationFinal --> Step6_Review: Data Incomplete
    ValidationFinal --> PublishRestaurant: Complete
    
    PublishRestaurant --> IndexSearch: Index in Elasticsearch
    PublishRestaurant --> NotifyOwner: Send Confirmation Email
    PublishRestaurant --> [*]: Published
    
    SaveDraft1 --> [*]
    SaveDraft2 --> [*]
    SaveDraft3 --> [*]
    SaveDraft4 --> [*]
    SaveDraft5 --> [*]
    
    note right of Step1_BasicInfo
        Data: name, cuisine, price range,
        capacity, description
    end note
    
    note right of Geocoding
        External API: Google Maps
        Validates and enriches address
    end note
    
    note right of BlobStorage
        Images stored with CDN
        Thumbnails generated
    end note
```

### Process Flow: Address Geocoding & Validation

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Restaurant Admin
    participant Frontend
    participant APIM as API Gateway
    participant RestService as Restaurant Service
    participant GeocodingAdapter as Geocoding Adapter
    participant GoogleMaps as Google Maps API
    participant Database as Restaurant DB
    participant Cache as Redis
    
    Admin->>Frontend: Enter address<br/>"123 Main St, Austin, TX"
    
    Frontend->>Frontend: Debounce input (500ms)
    Frontend->>Frontend: Client validation<br/>(min length: 5 chars)
    
    Frontend->>APIM: POST /api/restaurants/validate-address<br/>{address}
    APIM->>RestService: Forward request
    
    RestService->>Cache: GET geocode:{addressHash}
    
    alt Cache hit
        Cache-->>RestService: Cached result
        RestService-->>APIM: 200 OK + geocoded data
        APIM-->>Frontend: Result
    else Cache miss
        RestService->>GeocodingAdapter: GeocodeAddressAsync(address)
        
        GeocodingAdapter->>GeocodingAdapter: URL encode address
        GeocodingAdapter->>GoogleMaps: GET /maps/api/geocode/json<br/>?address={encoded}&key={apiKey}
        
        alt Success
            GoogleMaps-->>GeocodingAdapter: 200 OK<br/>{status: OK, results: [...]}
            
            GeocodingAdapter->>GeocodingAdapter: Parse response<br/>Extract: lat, lon, components
            
            GeocodingAdapter->>GeocodingAdapter: Build GeocodingResult<br/>{formattedAddress, lat, lon,<br/>city, state, zipCode}
            
            GeocodingAdapter-->>RestService: Geocoded data
            
            RestService->>Cache: SETEX geocode:{addressHash}<br/>Value: result<br/>TTL: 7 days
            
            RestService->>Database: Log geocoding request<br/>(for analytics & billing)
            
            RestService-->>APIM: 200 OK<br/>{formatted address, coordinates,<br/>components, mapPreviewUrl}
            
            APIM-->>Frontend: Success
            
            Frontend->>Frontend: Show map preview<br/>(Google Maps embed)
            Frontend->>Frontend: Pre-fill city, state, zip
            Frontend-->>Admin: "Is this correct?"
            
        else Address not found
            GoogleMaps-->>GeocodingAdapter: {status: ZERO_RESULTS}
            GeocodingAdapter-->>RestService: GeocodingException
            RestService-->>APIM: 404 Not Found
            APIM-->>Frontend: "Address not recognized"
            Frontend-->>Admin: Show suggestions<br/>(nearby addresses)
            
        else API error
            GoogleMaps-->>GeocodingAdapter: 500 Server Error
            GeocodingAdapter-->>RestService: Exception
            RestService->>RestService: Log error
            RestService-->>APIM: 503 Service Unavailable
            APIM-->>Frontend: "Try again later"
            Frontend-->>Admin: Show retry button
        end
    end
```

---

## Reservation Management Flows

### Process Flow: Reservation Creation (Complete)

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Frontend
    participant APIM as API Gateway
    participant ResService as Reservation Service
    participant Orchestrator
    participant BusinessAdapter
    participant InfraAdapter
    participant Database as Reservation DB
    participant RestDB as Restaurant DB
    participant UserDB as User DB
    participant ServiceBus
    participant Cache as Redis
    
    User->>Frontend: Select date, time, party size
    Frontend->>APIM: GET /api/availability<br/>{restaurantId, date, partySize}
    
    Note over APIM,Cache: Check availability first (separate flow)
    
    APIM->>ResService: Check available slots
    ResService->>Cache: GET availability:{restaurantId}:{date}
    
    alt Cache hit
        Cache-->>ResService: Available time slots
    else Cache miss
        ResService->>Database: EXEC usp_GetAvailableTimeSlots
        Database-->>ResService: Time slots
        ResService->>Cache: SETEX (TTL: 5 min)
    end
    
    ResService-->>APIM: Available slots
    APIM-->>Frontend: Time slot list
    Frontend-->>User: Show available times
    
    User->>Frontend: Select time slot + confirm
    Frontend->>APIM: POST /api/reservations<br/>{restaurantId, dateTime, partySize}
    
    APIM->>APIM: Validate JWT token
    APIM->>APIM: Rate limit check<br/>(Max 10 concurrent per user)
    
    APIM->>ResService: Forward request
    ResService->>Orchestrator: CreateReservationAsync(request)
    
    Note over Orchestrator: Begin orchestration
    
    Orchestrator->>BusinessAdapter: ValidateBusinessRules(request)
    
    BusinessAdapter->>BusinessAdapter: Rule RS-001: Check time window<br/>(1 hour min, 90 days max)
    
    alt Time invalid
        BusinessAdapter-->>Orchestrator: Validation failed
        Orchestrator-->>APIM: 400 Bad Request<br/>"Must book 1-90 days ahead"
        APIM-->>Frontend: Error
        Frontend-->>User: Show error
    end
    
    BusinessAdapter->>RestDB: Check restaurant operating hours
    
    alt Restaurant closed
        RestDB-->>BusinessAdapter: Closed
        BusinessAdapter-->>Orchestrator: Validation failed
        Orchestrator-->>APIM: 400 Bad Request<br/>"Restaurant closed"
        APIM-->>Frontend: Error
        Frontend-->>User: Show error
    else Restaurant open
        RestDB-->>BusinessAdapter: Open
        
        BusinessAdapter->>BusinessAdapter: Rule RS-001: Validate party size<br/>(2-20 people)
        BusinessAdapter-->>Orchestrator: ? Valid
        
        Orchestrator->>InfraAdapter: BEGIN TRANSACTION<br/>(IsolationLevel.Serializable)
        
        InfraAdapter->>Database: BEGIN TRANSACTION
        
        InfraAdapter->>Database: Find available table<br/>SELECT TOP 1 * FROM Tables<br/>WITH (UPDLOCK, ROWLOCK)<br/>WHERE RestaurantId = @id<br/>AND Capacity >= @partySize<br/>AND NOT EXISTS (overlapping reservations)
        
        alt No table available
            Database-->>InfraAdapter: No results
            InfraAdapter->>Database: ROLLBACK
            InfraAdapter-->>Orchestrator: No availability
            Orchestrator-->>APIM: 409 Conflict<br/>"No tables available"
            APIM-->>Frontend: Error
            Frontend-->>User: "Slot no longer available"
        else Table found
            Database-->>InfraAdapter: Table record (LOCKED)
            
            BusinessAdapter->>BusinessAdapter: Generate confirmation number<br/>(8-char alphanumeric)
            
            InfraAdapter->>Database: INSERT INTO Reservations<br/>(UserId, RestaurantId, TableId,<br/>DateTime, PartySize, Status,<br/>ConfirmationNumber)
            
            Database-->>InfraAdapter: ReservationId
            
            InfraAdapter->>Database: COMMIT TRANSACTION
            Database-->>InfraAdapter: Success
            
            InfraAdapter-->>Orchestrator: Reservation created
            
            Orchestrator->>Cache: DEL availability:{restaurantId}:{date}
            Note over Cache: Invalidate availability cache
            
            Orchestrator->>ServiceBus: Publish ReservationCreatedEvent<br/>{reservationId, userId,<br/>restaurantId, dateTime}
            
            ServiceBus-->>Orchestrator: Queued
            
            Orchestrator->>Database: SELECT reservation<br/>JOIN user, restaurant, table
            Database-->>Orchestrator: Complete reservation data
            
            Orchestrator-->>APIM: 201 Created<br/>{reservationId, confirmationNumber,<br/>restaurant, dateTime, status}
            
            APIM-->>Frontend: Success
            Frontend->>Frontend: Store in local state
            Frontend-->>User: "Booking confirmed!<br/>Confirmation: ABC123XY"
            
            Note over ServiceBus: Async notification processing
            
            ServiceBus->>ServiceBus: Route to notifications-immediate queue
        end
    end
```

### Process Flow: Double-Booking Prevention (Detailed)

```mermaid
sequenceDiagram
    autonumber
    participant UserA as User A<br/>(Concurrent Request)
    participant UserB as User B<br/>(Concurrent Request)
    participant LoadBalancer
    participant ResServiceA as Reservation Service<br/>(Instance 1)
    participant ResServiceB as Reservation Service<br/>(Instance 2)
    participant Database as SQL Server
    participant LockManager as Lock Manager<br/>(SQL Server)
    
    Note over UserA,UserB: Both users request Table 5 at 6:00 PM simultaneously
    
    par Concurrent Requests
        UserA->>LoadBalancer: POST /api/reservations<br/>{table5, 6:00 PM}
        UserB->>LoadBalancer: POST /api/reservations<br/>{table5, 6:00 PM}
    end
    
    LoadBalancer->>ResServiceA: Route request A
    LoadBalancer->>ResServiceB: Route request B
    
    par Begin Transactions
        ResServiceA->>Database: BEGIN TRANSACTION<br/>(IsolationLevel.Serializable)
        ResServiceB->>Database: BEGIN TRANSACTION<br/>(IsolationLevel.Serializable)
    end
    
    ResServiceA->>Database: SELECT * FROM Tables<br/>WHERE TableId = 5<br/>WITH (UPDLOCK, ROWLOCK)
    
    Note over LockManager: Instance A acquires row lock first<br/>(based on transaction start time)
    
    LockManager->>LockManager: Grant lock to Transaction A
    Database-->>ResServiceA: Table 5 record (LOCKED)
    
    ResServiceB->>Database: SELECT * FROM Tables<br/>WHERE TableId = 5<br/>WITH (UPDLOCK, ROWLOCK)
    
    Note over LockManager: Instance B must wait for lock
    
    LockManager->>LockManager: Transaction B enters wait state<br/>(Lock timeout: 30 seconds)
    
    ResServiceA->>Database: Check for overlapping reservations<br/>SELECT COUNT(*) FROM Reservations<br/>WHERE TableId = 5<br/>AND DateTime overlaps 6:00 PM
    
    Database-->>ResServiceA: Count: 0 (no conflicts)
    
    ResServiceA->>Database: INSERT INTO Reservations<br/>{TableId: 5, DateTime: 6:00 PM,<br/>Status: Pending}
    
    Database-->>ResServiceA: Success (ReservationId: 1001)
    
    ResServiceA->>Database: COMMIT TRANSACTION
    
    Note over LockManager: Transaction A releases lock
    
    LockManager->>LockManager: Release lock on Table 5
    LockManager->>LockManager: Grant lock to Transaction B
    
    Database-->>ResServiceB: Table 5 record (NOW LOCKED)
    
    ResServiceB->>Database: Check for overlapping reservations<br/>SELECT COUNT(*) FROM Reservations<br/>WHERE TableId = 5<br/>AND DateTime overlaps 6:00 PM
    
    Database-->>ResServiceB: Count: 1 (conflict detected!)
    
    ResServiceB->>Database: ROLLBACK TRANSACTION
    
    LockManager->>LockManager: Release lock
    
    ResServiceA-->>UserA: 201 Created<br/>"Reservation confirmed"
    ResServiceB-->>UserB: 409 Conflict<br/>"Table no longer available"
    
    Note over UserA,UserB: Transaction A succeeds<br/>Transaction B fails (prevented double-booking)
```

### Process Flow: Reservation Modification

```mermaid
flowchart TD
    Start([User Requests Modification]) --> CheckPolicy{Check Policy<br/>RS-002}
    
    CheckPolicy -->|< 2 hours before| Deny1[Return Error:<br/>Cannot modify within 2 hours]
    CheckPolicy -->|>= 2 hours before| GetReservation[Load Existing Reservation]
    
    GetReservation --> CheckStatus{Check<br/>Status}
    
    CheckStatus -->|Cancelled or Completed| Deny2[Return Error:<br/>Cannot modify this reservation]
    CheckStatus -->|Pending or Confirmed| CheckChanges{What Changed?}
    
    CheckChanges -->|Date/Time Changed| NewAvailability[Check New Time Availability]
    CheckChanges -->|Party Size Changed| ValidateCapacity[Validate New Party Size]
    CheckChanges -->|Special Requests Only| UpdateMetadata[Update Metadata Only]
    
    NewAvailability --> StartTx[BEGIN TRANSACTION]
    ValidateCapacity --> StartTx
    
    StartTx --> FindTable[Find Available Table<br/>for New DateTime/Size]
    
    FindTable --> TableFound{Table<br/>Available?}
    
    TableFound -->|No| Rollback1[ROLLBACK TRANSACTION]
    Rollback1 --> Deny3[Return Error:<br/>No availability for new time]
    
    TableFound -->|Yes| ReleaseOld[Release Old Table<br/>UPDATE Reservations<br/>SET Status = Cancelled<br/>WHERE ReservationId = @old]
    
    ReleaseOld --> CreateNew[Create New Reservation<br/>INSERT INTO Reservations<br/>WITH new details]
    
    CreateNew --> LinkHistory[Link Modification History<br/>INSERT INTO ReservationHistory<br/>{oldId, newId, reason}]
    
    LinkHistory --> CommitTx[COMMIT TRANSACTION]
    
    UpdateMetadata --> SaveMetadata[UPDATE Reservations<br/>SET SpecialRequests = @new<br/>ModifiedAt = NOW()]
    
    CommitTx --> InvalidateCache[Invalidate Availability Cache<br/>DEL cache:availability:*]
    SaveMetadata --> InvalidateCache
    
    InvalidateCache --> QueueNotif[Queue Modification Notification<br/>ServiceBus.Publish(ModificationEvent)]
    
    QueueNotif --> Success[Return Success:<br/>Reservation Modified<br/>New Confirmation: XYZ789]
    
    Deny1 --> End([End])
    Deny2 --> End
    Deny3 --> End
    Success --> End
    
    style Start fill:#e3f2fd
    style CheckPolicy fill:#fff3e0
    style StartTx fill:#f3e5f5
    style CommitTx fill:#e8f5e9
    style Success fill:#c8e6c9
    style Deny1 fill:#ffcdd2
    style Deny2 fill:#ffcdd2
    style Deny3 fill:#ffcdd2
```

---

## Search & Discovery Flows

### Process Flow: Restaurant Search with Filters

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Frontend
    participant APIM as API Gateway
    participant SearchService as Search Service
    participant Cache as Redis
    participant Elasticsearch
    participant Database as Restaurant DB
    
    User->>Frontend: Enter search query<br/>"Italian restaurants near me"
    Frontend->>Frontend: Get user location<br/>(browser geolocation API)
    User->>Frontend: Apply filters<br/>Cuisine: Italian<br/>Price: $$<br/>Distance: 5 miles
    
    Frontend->>Frontend: Debounce search (300ms)
    Frontend->>Frontend: Build search request<br/>{query, lat, lon, filters, page}
    
    Frontend->>APIM: GET /api/search/restaurants<br/>?q=italian&lat=30.27&lon=-97.74<br/>&cuisine=italian&price=2&radius=5&page=1
    
    APIM->>APIM: Rate limit check<br/>(1000 searches per hour per user)
    APIM->>SearchService: Forward request
    
    SearchService->>SearchService: Generate cache key<br/>search:{hash(query+filters+location)}
    
    SearchService->>Cache: GET search:{cacheKey}
    
    alt Cache hit
        Cache-->>SearchService: Cached results
        SearchService-->>APIM: 200 OK + results
    else Cache miss
        Cache-->>SearchService: null
        
        SearchService->>SearchService: Build Elasticsearch query
        
        SearchService->>Elasticsearch: POST /restaurants/_search<br/>{<br/>  query: {<br/>    bool: {<br/>      must: [multi_match],<br/>      filter: [terms, geo_distance]<br/>    }<br/>  },<br/>  sort: [_score, _geo_distance]<br/>}
        
        alt Elasticsearch available
            Elasticsearch->>Elasticsearch: Execute query<br/>- Tokenize search terms<br/>- Apply synonyms<br/>- Calculate relevance<br/>- Apply filters<br/>- Sort by score + distance
            
            Elasticsearch-->>SearchService: {<br/>  hits: [restaurant1, restaurant2, ...],<br/>  total: 45,<br/>  took: 12ms<br/>}
            
            SearchService->>SearchService: Transform to DTOs<br/>Add computed fields<br/>(distance, availability preview)
            
            SearchService->>Cache: SETEX search:{cacheKey}<br/>Value: results<br/>TTL: 5 minutes
            
            SearchService->>Database: Log search query<br/>(for analytics)
            
            SearchService-->>APIM: 200 OK<br/>{results, total, page, took}
            
        else Elasticsearch unavailable
            Elasticsearch-->>SearchService: Connection timeout
            
            Note over SearchService,Database: Fallback to SQL Server
            
            SearchService->>Database: SELECT * FROM Restaurants<br/>WHERE CONTAINS(Name, @query)<br/>AND Location.STDistance(@userLocation) < @radius<br/>AND PriceRange = @price<br/>ORDER BY Relevance DESC, Distance
            
            Database-->>SearchService: Fallback results<br/>(slower but reliable)
            
            SearchService-->>APIM: 200 OK + results<br/>X-Fallback: SQL
        end
    end
    
    APIM-->>Frontend: Search results
    
    Frontend->>Frontend: Render results<br/>- Restaurant cards<br/>- Map markers<br/>- Distance indicators
    
    Frontend-->>User: Display 20 results<br/>"45 total restaurants found"
    
    User->>Frontend: Click restaurant
    Frontend->>APIM: GET /api/restaurants/{id}
    APIM->>SearchService: Get details
    SearchService->>Cache: GET restaurant:{id}
    
    alt Cache hit
        Cache-->>SearchService: Restaurant details
    else Cache miss
        SearchService->>Database: SELECT restaurant details
        Database-->>SearchService: Full restaurant data
        SearchService->>Cache: SETEX (TTL: 60 min)
    end
    
    SearchService-->>APIM: Restaurant details
    APIM-->>Frontend: Full profile
    Frontend-->>User: Show restaurant page
```

### Process Flow: Restaurant Indexing (Real-Time)

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Restaurant Admin
    participant RestService as Restaurant Service
    participant Database as Restaurant DB
    participant ServiceBus
    participant IndexWorker as Search Indexer Worker
    participant Elasticsearch
    participant Cache as Redis
    
    Admin->>RestService: Update restaurant<br/>PUT /api/restaurants/{id}<br/>{name, description, ...}
    
    RestService->>Database: BEGIN TRANSACTION
    RestService->>Database: UPDATE Restaurants<br/>SET Name = @name,<br/>Description = @description,<br/>ModifiedAt = NOW()<br/>WHERE RestaurantId = @id
    
    Database-->>RestService: Updated (1 row affected)
    
    RestService->>Database: INSERT INTO RestaurantHistory<br/>{restaurantId, changes, timestamp}
    
    RestService->>Database: COMMIT TRANSACTION
    
    RestService->>ServiceBus: Publish RestaurantUpdatedEvent<br/>{<br/>  restaurantId,<br/>  changes: [name, description],<br/>  timestamp<br/>}
    
    ServiceBus-->>RestService: Message queued
    
    RestService->>Cache: DEL restaurant:{id}
    RestService->>Cache: DEL search:*
    Note over Cache: Invalidate all search caches
    
    RestService-->>Admin: 200 OK<br/>"Restaurant updated"
    
    Note over ServiceBus,IndexWorker: Async indexing
    
    ServiceBus->>IndexWorker: Pull RestaurantUpdatedEvent
    
    IndexWorker->>IndexWorker: Deserialize event
    IndexWorker->>Database: SELECT * FROM Restaurants<br/>WHERE RestaurantId = @id<br/>INCLUDE Cuisines, Photos, Hours
    
    Database-->>IndexWorker: Complete restaurant data
    
    IndexWorker->>IndexWorker: Transform to Elasticsearch document<br/>{<br/>  restaurantId,<br/>  name,<br/>  description,<br/>  cuisineTypes: [...],<br/>  location: {lat, lon},<br/>  priceRange,<br/>  ...<br/>}
    
    IndexWorker->>Elasticsearch: POST /restaurants/_doc/{id}<br/>{document}
    
    alt Indexing success
        Elasticsearch-->>IndexWorker: {<br/>  result: updated,<br/>  _version: 2<br/>}
        
        IndexWorker->>Database: UPDATE SearchIndexLog<br/>SET Status = Success,<br/>LastIndexedAt = NOW()
        
        IndexWorker->>ServiceBus: Complete message
        
    else Indexing failed
        Elasticsearch-->>IndexWorker: 500 Server Error
        
        IndexWorker->>IndexWorker: Check retry count
        
        alt Retry < 3
            IndexWorker->>ServiceBus: Abandon message<br/>(will retry after delay)
        else Max retries exceeded
            IndexWorker->>ServiceBus: Dead letter message
            IndexWorker->>Database: Log indexing failure
            IndexWorker->>IndexWorker: Alert operations team
        end
    end
```

---

## Notification Flows

### Process Flow: Reservation Confirmation Notification

```mermaid
sequenceDiagram
    autonumber
    participant ResService as Reservation Service
    participant ServiceBus
    participant NotifWorker as Notification Worker
    participant Database as Notification DB
    participant UserDB as User DB
    participant RestDB as Restaurant DB
    participant SendGrid
    participant Twilio
    
    ResService->>ServiceBus: Publish ReservationCreatedEvent<br/>Queue: notifications-immediate<br/>{reservationId, userId, timestamp}
    
    ServiceBus-->>ResService: Queued
    
    Note over NotifWorker: Background worker polling
    
    ServiceBus->>NotifWorker: Pull message<br/>(max 10 concurrent)
    
    NotifWorker->>NotifWorker: Deserialize event
    NotifWorker->>UserDB: Get user preferences<br/>SELECT * FROM UserPreferences<br/>WHERE UserId = @userId
    
    UserDB-->>NotifWorker: {<br/>  emailEnabled: true,<br/>  smsEnabled: true,<br/>  email: user@example.com,<br/>  phone: +1-555-0123<br/>}
    
    NotifWorker->>Database: Get reservation details<br/>SELECT r.*, rest.Name, rest.Address<br/>FROM Reservations r<br/>JOIN Restaurants rest<br/>WHERE ReservationId = @id
    
    Database-->>NotifWorker: Complete reservation data
    
    par Send Email and SMS
        alt Email enabled
            NotifWorker->>NotifWorker: Build email from template<br/>Subject: "Reservation Confirmed"<br/>Body: HTML + Plain text<br/>Variables: {name, restaurant,<br/>dateTime, confirmationNumber}
            
            NotifWorker->>SendGrid: POST /v3/mail/send<br/>{<br/>  from: noreply@eaterybook.com,<br/>  to: user@example.com,<br/>  template_id: reservation-confirmation,<br/>  dynamic_template_data: {...}<br/>}
            
            alt Email sent
                SendGrid-->>NotifWorker: 202 Accepted<br/>{message_id}
                
                NotifWorker->>Database: INSERT INTO NotificationLog<br/>{type: Email,<br/>status: Sent,<br/>messageId,<br/>sentAt: NOW()}
            else Email failed
                SendGrid-->>NotifWorker: 400/500 Error
                
                NotifWorker->>NotifWorker: Check retry count
                
                alt Retry < 3
                    NotifWorker->>ServiceBus: Abandon message<br/>Delay: exponential backoff<br/>(1 min, 5 min, 15 min)
                else Max retries
                    NotifWorker->>Database: Log failure
                    NotifWorker->>ServiceBus: Dead letter
                end
            end
        end
        
        and
        
        alt SMS enabled
            NotifWorker->>NotifWorker: Build SMS message<br/>Max 160 chars<br/>"Your reservation at {restaurant}<br/>on {date} is confirmed.<br/>Code: {confirmation}"
            
            NotifWorker->>Twilio: POST /2010-04-01/Accounts/{sid}/Messages<br/>{<br/>  from: +1-555-EATERY,<br/>  to: +1-555-0123,<br/>  body: message<br/>}
            
            alt SMS sent
                Twilio-->>NotifWorker: 201 Created<br/>{sid, status: queued}
                
                NotifWorker->>Database: INSERT INTO NotificationLog<br/>{type: SMS,<br/>status: Sent,<br/>externalId: sid}
            else SMS failed
                Twilio-->>NotifWorker: 400 Error<br/>(invalid number)
                
                NotifWorker->>Database: Log SMS failure<br/>Reason: Invalid phone
                
                Note over NotifWorker: Don't retry if invalid number
            end
        end
    end
    
    NotifWorker->>ServiceBus: Complete message<br/>(remove from queue)
    
    Note over SendGrid,Twilio: Webhook callbacks (async)
    
    SendGrid->>NotifWorker: POST /webhooks/sendgrid<br/>{<br/>  event: delivered / opened / clicked,<br/>  message_id<br/>}
    
    NotifWorker->>Database: UPDATE NotificationLog<br/>SET DeliveryStatus = @event,<br/>DeliveredAt = NOW()
    
    Twilio->>NotifWorker: POST /webhooks/twilio<br/>{<br/>  MessageSid,<br/>  MessageStatus: delivered<br/>}
    
    NotifWorker->>Database: UPDATE NotificationLog<br/>SET DeliveryStatus = delivered
```

### Process Flow: Scheduled Reminder Notifications

```mermaid
flowchart TB
    Start([Scheduler Triggered<br/>Runs Every 15 Minutes]) --> Query[Query Upcoming Reservations<br/>SELECT * FROM Reservations<br/>WHERE ReservationDateTime BETWEEN<br/>NOW() + 23h45m AND NOW() + 24h15m<br/>OR BETWEEN NOW() + 1h45m AND NOW() + 2h15m<br/>AND Status IN Pending, Confirmed]
    
    Query --> HasResults{Found<br/>Reservations?}
    
    HasResults -->|No| Sleep[Sleep 15 Minutes]
    Sleep --> Start
    
    HasResults -->|Yes| Loop[For Each Reservation]
    
    Loop --> CheckSent{Already<br/>Sent Reminder?}
    
    CheckSent -->|Yes| Skip[Skip to Next]
    CheckSent -->|No| Determine{Determine<br/>Reminder Type}
    
    Determine -->|24h before| Create24h[Create 24-Hour Reminder Message<br/>{<br/>  reservationId,<br/>  type: reminder-24h,<br/>  scheduledFor: NOW<br/>}]
    
    Determine -->|2h before| Create2h[Create 2-Hour Reminder Message<br/>{<br/>  reservationId,<br/>  type: reminder-2h,<br/>  scheduledFor: NOW,<br/>  includeDirections: true<br/>}]
    
    Create24h --> Publish[Publish to ServiceBus<br/>Queue: notifications-scheduled]
    Create2h --> Publish
    
    Publish --> Mark[Mark as Sent<br/>INSERT INTO NotificationSchedule<br/>{reservationId, type, sentAt}]
    
    Mark --> HasMore{More<br/>Reservations?}
    
    HasMore -->|Yes| Loop
    HasMore -->|No| Complete[Complete Batch]
    
    Complete --> Sleep
    Skip --> HasMore
    
    style Start fill:#e3f2fd
    style Query fill:#fff3e0
    style Determine fill:#f3e5f5
    style Publish fill:#e8f5e9
    style Complete fill:#c8e6c9
```

---

## Background Job Flows

### Process Flow: Cache Warming (Startup)

```mermaid
sequenceDiagram
    autonumber
    participant Startup as Application Startup
    participant Worker as Cache Warming Worker
    participant Database as SQL Server
    participant Cache as Redis
    
    Startup->>Worker: Start background task<br/>IHostedService.StartAsync()
    
    Worker->>Worker: Wait for dependencies<br/>- Database connection<br/>- Redis connection
    
    Worker->>Database: SELECT TOP 100 *<br/>FROM Restaurants<br/>WHERE IsActive = 1<br/>ORDER BY PopularityScore DESC
    
    Database-->>Worker: Top 100 restaurants
    
    loop For each restaurant
        Worker->>Worker: Build cache entry<br/>{id, name, location, cuisines}
        
        Worker->>Cache: SETEX restaurant:{id}<br/>Value: JSON<br/>TTL: 60 minutes
        
        Cache-->>Worker: OK
    end
    
    Worker->>Database: SELECT DISTINCT CuisineType<br/>FROM RestaurantCuisines
    
    Database-->>Worker: Cuisine list
    
    Worker->>Cache: SETEX cuisines:all<br/>Value: [Italian, Mexican, ...]<br/>TTL: 24 hours
    
    Worker->>Database: SELECT DISTINCT City, State<br/>FROM Restaurants<br/>WHERE IsActive = 1
    
    Database-->>Worker: Location list
    
    Worker->>Cache: SETEX locations:all<br/>Value: [{city, state}, ...]<br/>TTL: 24 hours
    
    Worker->>Worker: Log cache warming complete<br/>Cached: 100 restaurants,<br/>45 cuisines, 78 cities
    
    Worker-->>Startup: Ready
    
    Note over Startup: Application ready to serve traffic
```

### Process Flow: Database Maintenance Job

```mermaid
flowchart TB
    Start([Scheduled Job Trigger<br/>Daily at 2:00 AM UTC]) --> CheckLock{Acquire<br/>Distributed Lock?}
    
    CheckLock -->|Lock Acquired| Proceed[Begin Maintenance]
    CheckLock -->|Lock Exists| Abort[Another Instance Running<br/>Exit Job]
    
    Proceed --> Task1[Task 1: Archive Old Data<br/>Move completed reservations > 90 days<br/>to ArchiveDB]
    
    Task1 --> Archive[BEGIN TRANSACTION<br/>INSERT INTO Archive.Reservations<br/>SELECT * FROM Reservations<br/>WHERE Status = Completed<br/>AND CompletedAt < DATEADD(day, -90, NOW)]
    
    Archive --> DeleteOld[DELETE FROM Reservations<br/>WHERE ReservationId IN<br/>archived_ids]
    
    DeleteOld --> Commit1[COMMIT TRANSACTION]
    
    Commit1 --> Task2[Task 2: Update Statistics<br/>Recalculate restaurant ratings]
    
    Task2 --> UpdateStats[UPDATE Restaurants<br/>SET AverageRating = <br/>  SELECT AVG(Rating)<br/>  FROM Reviews<br/>  WHERE RestaurantId = @id,<br/>PopularityScore = <br/>  calculated_value]
    
    UpdateStats --> Task3[Task 3: Cleanup Expired Tokens<br/>Remove old refresh tokens]
    
    Task3 --> CleanTokens[DELETE FROM RefreshTokens<br/>WHERE ExpiresAt < NOW]
    
    CleanTokens --> Task4[Task 4: Rebuild Search Index<br/>Full Elasticsearch reindex]
    
    Task4 --> Reindex[For each active restaurant:<br/>- Fetch from DB<br/>- Transform to document<br/>- POST to Elasticsearch]
    
    Reindex --> Task5[Task 5: Database Maintenance<br/>REBUILD indexes, UPDATE STATISTICS]
    
    Task5 --> RebuildIndexes[EXEC sp_MSforeachtable<br/>'ALTER INDEX ALL ON ? REBUILD'<br/>UPDATE STATISTICS]
    
    RebuildIndexes --> LogResults[Log Job Results<br/>- Duration<br/>- Records processed<br/>- Errors (if any)]
    
    LogResults --> ReleaseLock[Release Distributed Lock]
    
    ReleaseLock --> Success[Job Complete]
    
    Abort --> End([End])
    Success --> End
    
    style Start fill:#e3f2fd
    style Proceed fill:#fff3e0
    style Task1 fill:#f3e5f5
    style Task2 fill:#e8f5e9
    style Task3 fill:#fff9c4
    style Task4 fill:#e1f5fe
    style Task5 fill:#f3e5f5
    style Success fill:#c8e6c9
    style Abort fill:#ffcdd2
```

---

## Error Handling & Recovery Flows

### Process Flow: Global Exception Handling

```mermaid
flowchart TD
    Start([Exception Thrown<br/>in Application]) --> Catch[Exception Caught by<br/>Global Exception Handler]
    
    Catch --> Log[Log Exception<br/>- Correlation ID<br/>- Stack trace<br/>- Request details<br/>- User context]
    
    Log --> Categorize{Categorize<br/>Exception}
    
    Categorize -->|Validation| Handle400[ValidationException]
    Categorize -->|Not Found| Handle404[NotFoundException]
    Categorize -->|Conflict| Handle409[BusinessRuleException]
    Categorize -->|Unauthorized| Handle401[UnauthorizedException]
    Categorize -->|Database| HandleDB[DbException]
    Categorize -->|External API| HandleExt[ExternalServiceException]
    Categorize -->|Unknown| Handle500[UnhandledException]
    
    Handle400 --> Build400[Build Problem Details<br/>Status: 400<br/>Title: Validation Error<br/>Errors: field errors]
    
    Handle404 --> Build404[Build Problem Details<br/>Status: 404<br/>Title: Not Found<br/>Detail: Resource not found]
    
    Handle409 --> Build409[Build Problem Details<br/>Status: 409<br/>Title: Conflict<br/>Detail: Business rule violation]
    
    Handle401 --> Build401[Build Problem Details<br/>Status: 401<br/>Title: Unauthorized<br/>Detail: Invalid credentials]
    
    HandleDB --> CheckDbType{Database<br/>Error Type?}
    
    CheckDbType -->|Deadlock| Retry[Retry Operation<br/>Max 3 attempts<br/>Exponential backoff]
    CheckDbType -->|Constraint| Build409
    CheckDbType -->|Connection| BuildDB[Build Problem Details<br/>Status: 503<br/>Title: Service Unavailable]
    CheckDbType -->|Other| Build500
    
    Retry --> RetrySuccess{Retry<br/>Successful?}
    RetrySuccess -->|Yes| Return200[Return 200 OK<br/>Operation succeeded]
    RetrySuccess -->|No| BuildDB
    
    HandleExt --> CheckCircuit{Circuit<br/>Breaker Open?}
    
    CheckCircuit -->|Open| BuildExt[Build Problem Details<br/>Status: 503<br/>Title: External Service Unavailable<br/>Retry-After: 60 seconds]
    CheckCircuit -->|Closed| RetryExt[Retry with Fallback<br/>- Try alternate endpoint<br/>- Use cached data<br/>- Degrade gracefully]
    
    RetryExt --> ExtSuccess{Success?}
    ExtSuccess -->|Yes| Return200
    ExtSuccess -->|No| BuildExt
    
    Handle500 --> Alert[Alert Operations Team<br/>PagerDuty notification<br/>Severity: High]
    
    Alert --> Build500[Build Problem Details<br/>Status: 500<br/>Title: Internal Server Error<br/>Detail: Unexpected error<br/>TraceId: {correlationId}]
    
    Build400 --> AddHeaders[Add Response Headers<br/>X-Correlation-ID<br/>X-RateLimit-Remaining]
    Build404 --> AddHeaders
    Build409 --> AddHeaders
    Build401 --> AddHeaders
    BuildDB --> AddHeaders
    BuildExt --> AddHeaders
    Build500 --> AddHeaders
    
    AddHeaders --> SerializeJSON[Serialize to JSON<br/>application/problem+json]
    
    SerializeJSON --> Return[Return HTTP Response<br/>to Client]
    Return200 --> Return
    
    Return --> End([End])
    
    style Start fill:#e3f2fd
    style Categorize fill:#fff3e0
    style Handle400 fill:#fff9c4
    style Handle404 fill:#fff9c4
    style Handle409 fill:#fff9c4
    style Handle401 fill:#fff9c4
    style HandleDB fill:#ffebee
    style HandleExt fill:#ffebee
    style Handle500 fill:#ffcdd2
    style Alert fill:#ff5252
    style Return200 fill:#c8e6c9
```

### Process Flow: Circuit Breaker Pattern

```mermaid
stateDiagram-v2
    [*] --> Closed: Initial State
    
    Closed --> Open: Failure threshold exceeded<br/>(5 failures in 60 seconds)
    Open --> HalfOpen: Timeout elapsed<br/>(60 seconds)
    HalfOpen --> Closed: Test request succeeds
    HalfOpen --> Open: Test request fails
    
    note right of Closed
        Normal operation
        Requests pass through
        Track failure rate
    end note
    
    note right of Open
        Fail fast mode
        Reject all requests immediately
        Return 503 Service Unavailable
        Start timeout timer
    end note
    
    note right of HalfOpen
        Test mode
        Allow 1 request through
        If success: circuit closes
        If failure: circuit re-opens
    end note
```

---

## Cache Management Flows

### Process Flow: Cache-Aside Pattern

```mermaid
sequenceDiagram
    autonumber
    participant App as Application
    participant Cache as Redis Cache
    participant DB as Database
    
    App->>App: Generate cache key<br/>restaurant:{id}
    
    App->>Cache: GET restaurant:{id}
    
    alt Cache hit
        Cache-->>App: Cached data
        App->>App: Deserialize JSON
        App->>App: Return data
    else Cache miss
        Cache-->>App: null
        
        App->>DB: SELECT * FROM Restaurants<br/>WHERE RestaurantId = @id
        DB-->>App: Restaurant data
        
        App->>App: Serialize to JSON
        App->>Cache: SETEX restaurant:{id}<br/>Value: JSON<br/>TTL: 60 minutes
        
        Cache-->>App: OK
        App->>App: Return data
    end
    
    Note over App,Cache: Write-through on update
    
    App->>DB: UPDATE Restaurants<br/>SET Name = @newName
    DB-->>App: Updated
    
    App->>Cache: DEL restaurant:{id}
    Note over Cache: Invalidate cache
    
    App->>App: Next read will cache miss<br/>and reload from DB
```

### Process Flow: Cache Invalidation Strategy

```mermaid
flowchart TB
    Start([Data Update Event]) --> CheckType{Update<br/>Type?}
    
    CheckType -->|Single Entity| InvalidateSingle[Invalidate Single Key<br/>DEL entity:{id}]
    
    CheckType -->|Related Data| InvalidatePattern[Invalidate Pattern<br/>DEL SCAN pattern:*]
    
    CheckType -->|Full Cache Clear| InvalidateAll[Invalidate All<br/>FLUSHDB selective DB]
    
    InvalidateSingle --> LogInvalidation[Log Cache Invalidation<br/>- Key<br/>- Reason<br/>- Timestamp]
    
    InvalidatePattern --> Scan[SCAN cursor<br/>MATCH pattern<br/>COUNT 100]
    
    Scan --> DeleteBatch[Delete in batches<br/>DEL key1 key2 ... key100]
    
    DeleteBatch --> MoreKeys{More<br/>Keys?}
    
    MoreKeys -->|Yes| Scan
    MoreKeys -->|No| LogInvalidation
    
    InvalidateAll --> CheckEnvironment{Environment?}
    
    CheckEnvironment -->|Production| Selective[Selective flush<br/>Only flush specific patterns<br/>Preserve critical caches]
    
    CheckEnvironment -->|Dev/Test| FlushAll[FLUSHDB<br/>Clear entire cache]
    
    Selective --> LogInvalidation
    FlushAll --> LogInvalidation
    
    LogInvalidation --> Notify[Notify Application<br/>Cache cleared]
    
    Notify --> WarmCache{Warm<br/>Cache?}
    
    WarmCache -->|Critical Data| PreLoad[Pre-load frequently<br/>accessed data]
    
    WarmCache -->|No| End([End])
    
    PreLoad --> End
    
    style Start fill:#e3f2fd
    style CheckType fill:#fff3e0
    style InvalidateSingle fill:#e8f5e9
    style InvalidatePattern fill:#fff9c4
    style InvalidateAll fill:#ffebee
    style End fill:#c8e6c9
```

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-08 | CTO + Engineering Leads | Initial process flow documentation |

**Review Schedule:** Quarterly process review  
**Approval:** CTO + Lead Architect sign-off required  
**Distribution:** Engineering team, DevOps, QA

---

**End of Technical Process Flows Document**
