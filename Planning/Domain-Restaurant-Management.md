# Restaurant Management Domain
## Features & User Stories

**Domain:** Restaurant Management  
**Epic Prefix:** REST  
**Owner:** Backend Team + Frontend Team (Admin Portal)  
**Version:** 1.0  
**Date:** February 8, 2026

---

## Table of Contents

1. [Domain Overview](#domain-overview)
2. [Epic: REST-001 - Restaurant Onboarding & Profiles](#epic-rest-001-restaurant-onboarding--profiles)
3. [Epic: REST-002 - Operating Hours Management](#epic-rest-002-operating-hours-management)
4. [Epic: REST-003 - Table & Capacity Management](#epic-rest-003-table--capacity-management)
5. [Epic: REST-004 - Restaurant Media & Image Management](#epic-rest-004-restaurant-media--image-management)
6. [Phase Summary](#phase-summary)
7. [Testing Requirements](#testing-requirements)

---

## Domain Overview

### Purpose
The Restaurant Management domain handles all aspects of restaurant profiles, onboarding, configuration, and operational setup for restaurant partners using the EateryBook platform.

### Key Stakeholders
- **Primary Users:** Restaurant owners, managers, and staff
- **Secondary Users:** Admin users (support, operations)
- **Platform:** EateryBook operations team

### Business Value
- Enable restaurants to self-serve onboarding and configuration
- Capture complete restaurant data for search and discovery
- Reduce manual setup time from days to hours
- Build foundation for reservation availability calculations
- Support multi-location restaurant groups (Phase 2)

### Technical Components
- Restaurant service API (.NET 10)
- Admin portal (React + TypeScript)
- Azure SQL Server (restaurant data)
- Azure Blob Storage (restaurant images)
- Google Maps API (geocoding, address validation)
- Azure Search (restaurant indexing for search)

---

## Epic: REST-001 - Restaurant Onboarding & Profiles

**Epic ID:** REST-001  
**Epic Name:** Restaurant Onboarding & Profiles  
**Owner:** Backend Team + Frontend Team  
**Duration:** 8 weeks  
**Story Points:** 89  
**Priority:** P0 (Critical)

### Epic Description
Build a comprehensive restaurant onboarding system that allows restaurant owners to create profiles, set up their venue details, and prepare for accepting reservations through an intuitive multi-step wizard.

### Business Goals
- Onboard restaurants in < 30 minutes (wizard completion)
- Achieve 90% completion rate for onboarding wizard
- Reduce support tickets for onboarding issues by 80%
- Enable self-service restaurant registration

### Restaurant Onboarding Architecture

```mermaid
flowchart TB
    subgraph Registration["Registration Phase"]
        SignUp[Restaurant Owner<br/>Sign Up]
        CreateAccount[Create Admin Account]
        EmailVerif[Email Verification]
    end
    
    subgraph Wizard["Onboarding Wizard"]
        Step1[Step 1: Basic Info<br/>Name, Cuisine, Description]
        Step2[Step 2: Location<br/>Address, Geocoding]
        Step3[Step 3: Operating Hours<br/>Weekly Schedule]
        Step4[Step 4: Tables<br/>Capacity Management]
        Step5[Step 5: Photos<br/>Image Upload]
        Step6[Step 6: Review & Publish]
    end
    
    subgraph Services["Backend Services"]
        RestaurantAPI[Restaurant API]
        Geocoding[Google Maps<br/>Geocoding API]
        BlobStorage[Azure Blob Storage<br/>Image Storage]
        SearchIndex[Elasticsearch<br/>Restaurant Index]
    end
    
    subgraph Output["Output"]
        LiveProfile[Live Restaurant Profile]
        PublicPage[Public Restaurant Page]
    end
    
    SignUp --> CreateAccount
    CreateAccount --> EmailVerif
    EmailVerif --> Step1
    
    Step1 --> Step2
    Step2 --> Geocoding
    Geocoding --> Step3
    Step3 --> Step4
    Step4 --> Step5
    Step5 --> BlobStorage
    BlobStorage --> Step6
    Step6 --> RestaurantAPI
    
    RestaurantAPI --> SearchIndex
    RestaurantAPI --> LiveProfile
    LiveProfile --> PublicPage
    
    style Registration fill:#e3f2fd
    style Wizard fill:#f3e5f5
    style Services fill:#fff3e0
    style Output fill:#e8f5e9
```

### Onboarding Wizard Flow

```mermaid
stateDiagram-v2
    [*] --> Step1_BasicInfo
    
    Step1_BasicInfo --> Step2_Location: Next
    Step1_BasicInfo --> [*]: Exit (Save Draft)
    
    Step2_Location --> Step3_Hours: Next
    Step2_Location --> Step1_BasicInfo: Back
    Step2_Location --> [*]: Exit (Save Draft)
    
    note right of Step2_Location
        Geocoding happens here
        Validates address
    end note
    
    Step3_Hours --> Step4_Tables: Next
    Step3_Hours --> Step2_Location: Back
    Step3_Hours --> [*]: Exit (Save Draft)
    
    Step4_Tables --> Step5_Photos: Next
    Step4_Tables --> Step3_Hours: Back
    Step4_Tables --> [*]: Exit (Save Draft)
    
    Step5_Photos --> Step6_Review: Next
    Step5_Photos --> Step4_Tables: Back
    Step5_Photos --> [*]: Exit (Save Draft)
    
    Step6_Review --> Published: Publish Restaurant
    Step6_Review --> Step5_Photos: Back
    Step6_Review --> Step1_BasicInfo: Edit Section
    Step6_Review --> [*]: Exit (Save Draft)
    
    Published --> [*]
    
    note right of Published
        Restaurant goes live
        Indexed in search
        Public page available
    end note
```

### Geocoding Integration Flow

```mermaid
sequenceDiagram
    participant Admin as Restaurant Admin
    participant Form as Onboarding Form
    participant API as Restaurant API
    participant Maps as Google Maps API
    participant DB as Database
    
    Admin->>Form: Enter address
    Form->>Form: Client-side validation
    Form->>API: POST /api/restaurants/validate-address
    
    API->>Maps: Geocode address
    
    alt Address Found
        Maps-->>API: Geocoded data (lat/lon, components)
        API->>API: Extract city, state, zip
        API->>API: Format address
        API-->>Form: Valid address + suggestions
        Form-->>Admin: Show formatted address<br/>with map preview
        Admin->>Form: Confirm address
        Form->>API: Save address
        API->>DB: Store with geography point
    else Address Not Found
        Maps-->>API: Address not found
        API-->>Form: 404 Not Found
        Form-->>Admin: "Address not recognized"<br/>Suggestions shown
        Admin->>Form: Correct address
    else API Error
        Maps-->>API: Error response
        API-->>Form: 500 Server Error
        Form-->>Admin: "Try again later"
    end
```

### Acceptance Criteria
- [ ] Restaurants can register and create accounts
- [ ] Multi-step onboarding wizard guides setup process
- [ ] Restaurant profiles include all required information
- [ ] Geocoding automatically validates and enhances addresses
- [ ] Restaurant data indexed for search immediately
- [ ] Restaurants can preview their public profile before publishing
- [ ] Admin approval workflow for new restaurants (optional)

---

### Feature: REST-001-F01 - Restaurant Registration & Admin Auth

**Feature Description:** Allow restaurant owners to create admin accounts and register their restaurants.

**Acceptance Criteria:**
- Restaurant owners can create admin accounts (separate from diner accounts)
- Admin authentication uses same JWT system as diner auth
- Restaurants linked to owner admin account
- Support for multiple admins per restaurant

#### User Stories

**Story REST-001-F01-S01:** Restaurant Owner Registration
```
As a restaurant owner
I want to create an admin account
So that I can manage my restaurant on EateryBook

Acceptance Criteria:
- Given I am on the restaurant signup page
- When I enter business email, restaurant name, and password
- Then my admin account is created
- And I can access the restaurant admin portal
- And I receive a welcome email with next steps

Story Points: 5
Priority: P0
```

**Story REST-001-F01-S02:** Restaurant Admin Authentication
```
As a restaurant admin
I want to log into the admin portal securely
So that I can manage my restaurant settings

Acceptance Criteria:
- Admin login separate from diner login
- Uses JWT tokens like diner auth
- Role-based access (Owner, Manager, Staff)
- "Admin" badge shown in UI
- Redirect to admin dashboard after login

Story Points: 5
Priority: P0
```

**Story REST-001-F01-S03:** Multi-Admin Support
```
As a restaurant owner
I want to add other staff members as admins
So that multiple people can manage reservations

Acceptance Criteria:
- Owner can invite additional admins via email
- Invited admins create accounts via invitation link
- Permissions: Owner (full access), Manager (most access), Staff (view only)
- Owner can revoke admin access at any time

Story Points: 8
Priority: P1
```

---

### Feature: REST-001-F02 - Onboarding Wizard (Multi-Step)

**Feature Description:** Guided multi-step wizard to collect restaurant information during initial setup.

**Acceptance Criteria:**
- 6-step wizard: Basic Info ? Location ? Hours ? Tables ? Photos ? Review
- Progress indicator shows current step
- Can save and resume later
- Validation at each step before proceeding
- Final review before publishing

#### User Stories

**Story REST-001-F02-S01:** Step 1 - Basic Restaurant Information
```
As a restaurant owner
I want to enter basic information about my restaurant
So that diners can find and identify my venue

Acceptance Criteria:
- Fields: Restaurant name (required), description (500 chars), phone, email
- Cuisine type selection (multi-select: Italian, Chinese, Mexican, etc.)
- Price range ($, $$, $$$, $$$$)
- Capacity (number of seats)
- Real-time character counter for description
- "Save & Continue" button enabled only when required fields valid

Story Points: 5
Priority: P0
```

**Story REST-001-F02-S02:** Step 2 - Location & Address
```
As a restaurant owner
I want to set my restaurant's location
So that diners can find directions and check proximity

Acceptance Criteria:
- Address input with Google Places autocomplete
- Geocoding validates and fills city, state, zip, coordinates
- Map preview shows restaurant pin
- Neighborhood/district field (optional)
- Parking availability checkbox
- Accessibility features checkboxes

Story Points: 8
Priority: P0
```

**Story REST-001-F02-S03:** Step 3 - Operating Hours
```
As a restaurant owner
I want to set my operating hours
So that reservations are only available when we're open

Acceptance Criteria:
- Weekly schedule grid (Mon-Sun)
- Each day: open time, close time, or "Closed"
- "Copy to all days" quick action
- Different hours for lunch/dinner (split shifts)
- Holiday hours override (future feature noted)

Story Points: 5
Priority: P0
```

**Story REST-001-F02-S04:** Step 4 - Table Configuration
```
As a restaurant owner
I want to set up my tables
So that the system knows my capacity

Acceptance Criteria:
- Add tables manually (table number, capacity, type)
- Table types: Standard, Bar, Patio, Private Room
- Bulk CSV upload option
- Total capacity auto-calculated from tables
- Warning if total capacity doesn't match sum of tables

Story Points: 8
Priority: P0
```

**Story REST-001-F02-S05:** Step 5 - Photos & Media
```
As a restaurant owner
I want to upload photos of my restaurant
So that diners can see my ambiance and food

Acceptance Criteria:
- Upload multiple images (min 1, max 20)
- Drag-and-drop or file selector
- Image preview grid with reordering
- Set "cover photo" (main image)
- Max 5MB per image
- Auto-resize and optimize images

Story Points: 8
Priority: P1
```

**Story REST-001-F02-S06:** Step 6 - Review & Publish
```
As a restaurant owner
I want to review all my information before going live
So that I can ensure accuracy

Acceptance Criteria:
- Summary page showing all entered data
- "Edit" buttons for each section
- "Preview Public Profile" button
- Terms of Service acceptance checkbox
- "Publish Restaurant" button
- Confirmation screen with next steps

Story Points: 5
Priority: P0
```

---

### Feature: REST-001-F03 - Restaurant Profile CRUD (API)

**Feature Description:** Backend API endpoints for creating, reading, updating, and deleting restaurant profiles.

**Acceptance Criteria:**
- RESTful API endpoints for restaurant management
- SQL Server storage with proper indexes
- Business rules validation (capacity, hours, etc.)
- Geocoding integration for address validation

#### User Stories

**Story REST-001-F03-S01:** Create Restaurant API
```
As the backend system
I want to persist restaurant data to the database
So that it can be retrieved for reservations and search

Acceptance Criteria:
- POST /api/admin/restaurants endpoint
- Validates all required fields
- Geocodes address and stores lat/lon
- Creates restaurant record in SQL Server
- Returns restaurant ID and success message
- Publishes event to message queue for indexing

Story Points: 8
Priority: P0
```

**Story REST-001-F03-S02:** Get Restaurant Details API
```
As the admin portal
I want to retrieve restaurant details
So that admins can view and edit their information

Acceptance Criteria:
- GET /api/admin/restaurants/:id endpoint
- Returns complete restaurant object
- Includes related data (hours, tables, images)
- Only accessible by restaurant admins or platform admins
- Response time < 200ms

Story Points: 5
Priority: P0
```

**Story REST-001-F03-S03:** Update Restaurant API
```
As the admin portal
I want to update restaurant information
So that changes are persisted

Acceptance Criteria:
- PUT /api/admin/restaurants/:id endpoint
- Partial updates supported (only changed fields)
- Re-geocodes address if changed
- Updates search index automatically
- Audit trail logged in temporal table

Story Points: 5
Priority: P0
```

**Story REST-001-F03-S04:** Deactivate Restaurant API
```
As the system
I want to soft-delete restaurants
So that historical data is preserved

Acceptance Criteria:
- DELETE /api/admin/restaurants/:id endpoint
- Soft delete (sets IsActive = false)
- Cancels all future reservations
- Removes from search index
- Owner can request reactivation via support

Story Points: 5
Priority: P1
```

---

### Feature: REST-001-F04 - Restaurant Dashboard (Admin Portal)

**Feature Description:** Dashboard homepage for restaurant admins to view metrics and manage their venue.

**Acceptance Criteria:**
- Dashboard shows key metrics (today, this week, this month)
- Quick actions for common tasks
- Upcoming reservations list
- Performance indicators

#### User Stories

**Story REST-001-F04-S01:** Dashboard Overview
```
As a restaurant admin
I want to see my dashboard when I log in
So that I have a quick overview of my business

Acceptance Criteria:
- Metrics cards: reservations today, this week, this month
- Total covers served (all time)
- Current month revenue (if enabled)
- Cancellation rate percentage
- Quick actions: Add table, Update hours, View reservations

Story Points: 8
Priority: P0
```

**Story REST-001-F04-S02:** Upcoming Reservations Widget
```
As a restaurant admin
I want to see upcoming reservations on my dashboard
So that I know what to prepare for

Acceptance Criteria:
- List of next 10 reservations (chronological)
- Each shows: time, party size, diner name, special requests
- "View All" link to reservations page
- Real-time updates (polling every 30 seconds)

Story Points: 5
Priority: P0
```

---

### Feature: REST-001-F05 - Restaurant Public Profile

**Feature Description:** Public-facing restaurant profile page for diners to view details and make reservations.

**Acceptance Criteria:**
- Public URL: /restaurants/:slug (SEO-friendly)
- Shows all restaurant information
- "Make Reservation" call-to-action
- Mobile-responsive design
- Preview mode for unpublished restaurants

#### User Stories

**Story REST-001-F05-S01:** Public Profile Page
```
As a diner
I want to view a restaurant's profile
So that I can learn about it and decide to book

Acceptance Criteria:
- Hero section with cover photo and name
- Description, cuisine type, price range
- Address with map
- Operating hours display
- Photo gallery (carousel or grid)
- "Make Reservation" button (prominent)
- Social share buttons

Story Points: 8
Priority: P0
```

**Story REST-001-F05-S02:** SEO-Friendly URLs
```
As the platform
I want restaurant URLs to be SEO-friendly
So that restaurants rank well in search engines

Acceptance Criteria:
- URL format: /restaurants/[restaurant-name-city]
- Slug auto-generated from restaurant name + city
- Slug uniqueness enforced
- Redirects from old slugs if name changes
- Meta tags for social sharing (Open Graph)

Story Points: 5
Priority: P1
```

---

## Epic: REST-002 - Operating Hours Management

**Epic ID:** REST-002  
**Epic Name:** Operating Hours Management  
**Owner:** Backend Engineer + Frontend Engineer  
**Duration:** 3 weeks  
**Story Points:** 34  
**Priority:** P0 (Critical)

### Epic Description
Enable restaurants to define, update, and manage their operating hours including regular weekly schedules, special hours, and holiday closures.

### Business Goals
- Prevent reservations outside operating hours (100% accuracy)
- Support complex schedules (split shifts, seasonal hours)
- Enable holiday/special event hours overrides
- Reduce manual reservation conflicts

### Operating Hours Architecture

```mermaid
flowchart LR
    subgraph Admin["Admin Interface"]
        WeeklyGrid[Weekly Schedule Grid<br/>Mon-Sun]
        SplitShift[Split Shift Manager<br/>Lunch & Dinner]
        SpecialHours[Special Hours<br/>Holidays/Events]
    end
    
    subgraph Storage["Data Storage"]
        RegularHours[(Regular Hours<br/>DayOfWeek + Times)]
        SpecialDates[(Special Hours<br/>Date-specific)]
        HolidayTemplates[(Holiday Templates<br/>Pre-configured)]
    end
    
    subgraph Validation["Validation Engine"]
        Check[Check if Restaurant Open]
        Override[Apply Special Hours<br/>Override]
        Calculate[Calculate Time Slots]
    end
    
    subgraph Usage["Reservation System"]
        AvailabilityCheck[Availability Check]
        BookingValidator[Booking Validator]
    end
    
    WeeklyGrid --> RegularHours
    SplitShift --> RegularHours
    SpecialHours --> SpecialDates
    HolidayTemplates --> SpecialDates
    
    AvailabilityCheck --> Check
    BookingValidator --> Check
    
    Check --> RegularHours
    Check --> SpecialDates
    SpecialDates -->|If exists| Override
    RegularHours -->|Default| Calculate
    Override --> Calculate
    
    style Admin fill:#e3f2fd
    style Storage fill:#f3e5f5
    style Validation fill:#fff3e0
    style Usage fill:#e8f5e9
```

### Operating Hours Check Logic

```mermaid
flowchart TD
    Start([Check if Open<br/>at DateTime]) --> HasSpecial{Special Hours<br/>for Date?}
    
    HasSpecial -->|Yes| SpecialClosed{Marked<br/>Closed?}
    HasSpecial -->|No| GetRegular[Get Regular Hours<br/>for Day of Week]
    
    SpecialClosed -->|Yes| ReturnClosed[Return: CLOSED]
    SpecialClosed -->|No| GetSpecialHours[Get Special Hours]
    
    GetSpecialHours --> CheckSpecialTime{Time within<br/>Special Hours?}
    CheckSpecialTime -->|Yes| ReturnOpen[Return: OPEN]
    CheckSpecialTime -->|No| ReturnClosed
    
    GetRegular --> RegularClosed{Day marked<br/>Closed?}
    RegularClosed -->|Yes| ReturnClosed
    RegularClosed -->|No| CheckShifts[Check All Shifts<br/>for Day]
    
    CheckShifts --> CheckTime{Time within<br/>any Shift?}
    CheckTime -->|Yes| ReturnOpen
    CheckTime -->|No| ReturnClosed
    
    ReturnOpen --> End([End])
    ReturnClosed --> End
    
    style Start fill:#e3f2fd
    style HasSpecial fill:#fff3e0
    style GetRegular fill:#f3e5f5
    style ReturnOpen fill:#c8e6c9
    style ReturnClosed fill:#ffcdd2
```

### Split Shift Example

```mermaid
gantt
    title Restaurant Operating Hours (Tuesday Example)
    dateFormat HH:mm
    axisFormat %H:%M
    
    section Closed Periods
    Morning Closed     :crit, c1, 00:00, 11h
    Afternoon Break    :crit, c2, 14:00, 3h
    Evening Closed     :crit, c3, 22:00, 2h
    
    section Open Hours
    Lunch Service      :active, l1, 11:00, 3h
    Dinner Service     :active, d1, 17:00, 5h
```

**Split Shift Representation:**
- **Shift 1 (Lunch):** 11:00 AM - 2:00 PM
- **Closed:** 2:00 PM - 5:00 PM  
- **Shift 2 (Dinner):** 5:00 PM - 10:00 PM

---

### Feature: REST-002-F01 - Regular Operating Hours CRUD

**Feature Description:** Define standard weekly operating hours for restaurants.

**Acceptance Criteria:**
- Hours set per day of week (Monday-Sunday)
- Support for closed days
- Support for split shifts (lunch & dinner)
- Validation: close time must be after open time

#### User Stories

**Story REST-002-F01-S01:** Set Weekly Operating Hours
```
As a restaurant admin
I want to set my operating hours for each day
So that reservations are only available during open hours

Acceptance Criteria:
- Weekly grid with 7 days
- Each day has: open time, close time, or "Closed" toggle
- Time pickers (15-min intervals)
- "Copy to all days" quick action
- Visual preview of weekly schedule
- Save button persists changes

Story Points: 8
Priority: P0
```

**Story REST-002-F01-S02:** Split Shift Support
```
As a restaurant admin
I want to set different hours for lunch and dinner
So that I can close between meal periods

Acceptance Criteria:
- "Add shift" button for additional time blocks per day
- Example: Monday 11am-2pm, 5pm-10pm
- Each shift has separate open/close times
- Remove shift button
- Max 3 shifts per day

Story Points: 8
Priority: P1
```

**Story REST-002-F01-S03:** Operating Hours API
```
As the reservation system
I want to query operating hours for availability checks
So that reservations respect open hours

Acceptance Criteria:
- GET /api/restaurants/:id/hours endpoint
- POST /api/admin/restaurants/:id/hours (create/update)
- Stores hours in SQL Server (RestaurantOperatingHours table)
- Efficient query for "is restaurant open at [datetime]?"

Story Points: 5
Priority: P0
```

---

### Feature: REST-002-F02 - Special Hours & Holiday Closures

**Feature Description:** Override regular hours for holidays, special events, or temporary closures.

**Acceptance Criteria:**
- Date-specific hour overrides
- Holiday templates (Thanksgiving, Christmas, etc.)
- "Closed for private event" option
- Future-dated changes

#### User Stories

**Story REST-002-F02-S01:** Add Special Hours
```
As a restaurant admin
I want to set special hours for holidays
So that reservations reflect our actual schedule

Acceptance Criteria:
- "Add Special Hours" button on hours page
- Select date (calendar picker)
- Set hours or mark as "Closed"
- Reason field (optional): "Holiday", "Private Event", "Renovation"
- Override regular hours for that date
- List of upcoming special hours

Story Points: 8
Priority: P1
```

**Story REST-002-F02-S02:** Holiday Templates
```
As a restaurant admin
I want to use holiday templates
So that I don't have to set hours for common holidays each year

Acceptance Criteria:
- Common holidays pre-defined: Thanksgiving, Christmas, New Year's
- One-click apply template
- Suggests dates for current/next year
- Can customize hours after applying template

Story Points: 5
Priority: P2
```

---

## Epic: REST-003 - Table & Capacity Management

**Epic ID:** REST-003  
**Epic Name:** Table & Capacity Management  
**Owner:** Backend Engineer + Frontend Engineer  
**Duration:** 4 weeks  
**Story Points:** 55  
**Priority:** P0 (Critical)

### Epic Description
Enable restaurants to define, manage, and optimize their table inventory including table configurations, capacities, and types for accurate reservation availability.

### Business Goals
- Accurate table capacity for availability calculations
- Support for different table types and configurations
- Enable table-specific reservations (future: preferred seating)
- Optimize table assignments for party sizes

---

### Feature: REST-003-F01 - Table CRUD Operations

**Feature Description:** Create, read, update, and delete restaurant tables.

**Acceptance Criteria:**
- Define tables with number, capacity, and type
- Total restaurant capacity calculated from tables
- Validation: capacity matches sum of tables
- Support for combinable tables (Phase 2)

#### User Stories

**Story REST-003-F01-S01:** Add Tables Manually
```
As a restaurant admin
I want to add tables to my restaurant
So that the system knows my seating capacity

Acceptance Criteria:
- "Add Table" button on tables page
- Form fields: table number, capacity (1-20), type
- Table types: Standard, Bar, Patio, Private Room, High-Top
- Duplicate table number validation
- Table added to list immediately
- Total capacity updates automatically

Story Points: 5
Priority: P0
```

**Story REST-003-F01-S02:** Edit & Delete Tables
```
As a restaurant admin
I want to edit or remove tables
So that I can keep my setup current

Acceptance Criteria:
- Each table has "Edit" and "Delete" buttons
- Edit opens inline form or modal
- Delete requires confirmation
- Cannot delete tables with future reservations (warning shown)
- Changes reflected in capacity calculations

Story Points: 5
Priority: P0
```

**Story REST-003-F01-S03:** Bulk Table Import
```
As a restaurant admin with many tables
I want to upload tables via CSV
So that I can set up quickly

Acceptance Criteria:
- "Import Tables" button
- CSV template download link
- Format: table_number, capacity, type
- File upload with validation
- Preview imported tables before saving
- Error report for invalid rows

Story Points: 8
Priority: P1
```

---

### Feature: REST-003-F02 - Table Types & Configuration

**Feature Description:** Support for different table types and seating configurations.

**Acceptance Criteria:**
- Table types: Standard, Bar, Patio, Private Room, High-Top
- Tables can have attributes (indoor/outdoor, window, wheelchair accessible)
- Future: Combinable tables for large parties

#### User Stories

**Story REST-003-F02-S01:** Define Table Types
```
As a restaurant admin
I want to categorize my tables by type
So that diners can request specific seating

Acceptance Criteria:
- Table type dropdown when adding table
- Types: Standard, Bar, Patio, Private Room, High-Top
- Filter reservations by table type (admin view)
- Diners can see table type in reservation confirmation

Story Points: 5
Priority: P1
```

**Story REST-003-F02-S02:** Table Attributes
```
As a restaurant admin
I want to tag tables with attributes
So that I can match diner preferences

Acceptance Criteria:
- Checkboxes for attributes: Outdoor, Window, Wheelchair Accessible, Quiet
- Multiple attributes per table
- Attributes shown in admin table list
- Phase 2: Diners can filter by attributes

Story Points: 5
Priority: P2
```

---

### Feature: REST-003-F03 - Capacity Validation

**Feature Description:** Validate that restaurant capacity matches table configurations.

**Acceptance Criteria:**
- Total capacity auto-calculated from tables
- Warning if capacity mismatches
- Block publishing restaurant if capacity = 0

#### User Stories

**Story REST-003-F03-S01:** Auto-Calculate Total Capacity
```
As the system
I want to calculate total capacity from tables
So that availability checks are accurate

Acceptance Criteria:
- Total capacity = sum of all table capacities
- Displayed on restaurant settings page
- Updates automatically when tables added/removed/edited
- Business rule: total capacity must be > 0 to publish

Story Points: 3
Priority: P0
```

**Story REST-003-F03-S02:** Capacity Mismatch Warning
```
As the system
I want to warn admins if capacity doesn't match tables
So that they fix configuration errors

Acceptance Criteria:
- Compare entered restaurant capacity to table sum
- Show warning banner if mismatch > 10%
- Suggest updating restaurant capacity or tables
- Allow override (some tables may not be for reservations)

Story Points: 5
Priority: P1
```

---

## Epic: REST-004 - Restaurant Media & Image Management

**Epic ID:** REST-004  
**Epic Name:** Restaurant Media & Image Management  
**Owner:** Backend Engineer + Frontend Engineer  
**Duration:** 3 weeks  
**Story Points:** 34  
**Priority:** P1 (High)

### Epic Description
Enable restaurants to upload, manage, and display photos and media that showcase their venue, ambiance, and cuisine to attract diners.

### Business Goals
- Increase conversion rates with quality photos (target: 30% lift)
- Reduce time-to-upload from 5 minutes to < 1 minute
- Support high-quality images with automatic optimization
- Enable restaurants to tell their story visually

---

### Feature: REST-004-F01 - Image Upload & Storage

**Feature Description:** Allow restaurants to upload photos with automatic processing and CDN delivery.

**Acceptance Criteria:**
- Upload multiple images (max 20 per restaurant)
- Max 5MB per image
- Supported formats: JPG, PNG, WEBP
- Automatic resizing (thumbnail, preview, full)
- Stored in Azure Blob Storage with CDN

#### User Stories

**Story REST-004-F01-S01:** Multi-Image Upload
```
As a restaurant admin
I want to upload multiple photos at once
So that I can showcase my venue quickly

Acceptance Criteria:
- Drag-and-drop upload area
- Or click to browse and select files
- Multi-select support (Shift+Click)
- Upload progress bar for each image
- Success/error notification per image
- Max 20 images total

Story Points: 8
Priority: P1
```

**Story REST-004-F01-S02:** Image Processing & Storage
```
As the backend system
I want to optimize uploaded images
So that pages load quickly

Acceptance Criteria:
- Original image saved to Azure Blob Storage
- Generate 3 sizes: thumbnail (200x200), preview (800x600), full (1920x1080)
- Convert to WEBP for web delivery
- Store in folder structure: /restaurants/{id}/images/
- CDN URL returned to frontend
- Old images deleted when replaced

Story Points: 8
Priority: P1
```

---

### Feature: REST-004-F02 - Image Gallery Management

**Feature Description:** UI for managing uploaded images including reordering, setting cover photo, and deleting.

**Acceptance Criteria:**
- Grid view of all images
- Drag-and-drop reordering
- Set one image as "cover photo" (main)
- Delete images with confirmation

#### User Stories

**Story REST-004-F02-S01:** Image Gallery View
```
As a restaurant admin
I want to see all my uploaded photos
So that I can manage my image library

Acceptance Criteria:
- Grid layout (4 images per row)
- Thumbnail view with hover preview
- "Cover Photo" badge on main image
- Image count: "5 / 20 images"
- "Upload More" button

Story Points: 5
Priority: P1
```

**Story REST-004-F02-S02:** Reorder Images
```
As a restaurant admin
I want to reorder my photos
So that the best images show first

Acceptance Criteria:
- Drag-and-drop to reorder
- Visual indicator while dragging
- New order saved immediately
- Order reflects on public profile
- First image is default cover photo

Story Points: 5
Priority: P1
```

**Story REST-004-F02-S03:** Set Cover Photo
```
As a restaurant admin
I want to choose my main photo
So that it represents my restaurant well

Acceptance Criteria:
- "Set as Cover" button on each image
- Only one cover photo at a time
- Cover photo shown prominently on profile
- Cover photo used in search results
- Fallback to first image if no cover set

Story Points: 3
Priority: P1
```

**Story REST-004-F02-S04:** Delete Images
```
As a restaurant admin
I want to delete photos I don't want
So that my gallery stays curated

Acceptance Criteria:
- Delete button (trash icon) on each image
- Confirmation modal: "Delete this photo?"
- Image removed from gallery immediately
- Blob storage cleanup (background job)
- If cover photo deleted, next image becomes cover

Story Points: 5
Priority: P1
```

---

## Phase Summary

### Restaurant Management Domain Totals

| Epic | Features | Stories | Story Points | Duration |
|------|----------|---------|--------------|----------|
| REST-001: Restaurant Onboarding & Profiles | 10 | 22 | 89 | 8 weeks |
| REST-002: Operating Hours Management | 5 | 7 | 34 | 3 weeks |
| REST-003: Table & Capacity Management | 6 | 9 | 55 | 4 weeks |
| REST-004: Restaurant Media & Image Management | 5 | 8 | 34 | 3 weeks |
| **TOTAL** | **26** | **46** | **212** | **18 weeks** |

### Feature Summary

| Feature ID | Feature Name | Stories | Points | Priority |
|------------|--------------|---------|--------|----------|
| REST-001-F01 | Restaurant Registration & Admin Auth | 3 | 18 | P0 |
| REST-001-F02 | Onboarding Wizard (Multi-Step) | 6 | 39 | P0 |
| REST-001-F03 | Restaurant Profile CRUD (API) | 4 | 23 | P0 |
| REST-001-F04 | Restaurant Dashboard | 2 | 13 | P0 |
| REST-001-F05 | Restaurant Public Profile | 2 | 13 | P0 |
| REST-002-F01 | Regular Operating Hours CRUD | 3 | 21 | P0 |
| REST-002-F02 | Special Hours & Holiday Closures | 2 | 13 | P1 |
| REST-003-F01 | Table CRUD Operations | 3 | 18 | P0 |
| REST-003-F02 | Table Types & Configuration | 2 | 10 | P1 |
| REST-003-F03 | Capacity Validation | 2 | 8 | P0 |
| REST-004-F01 | Image Upload & Storage | 2 | 16 | P1 |
| REST-004-F02 | Image Gallery Management | 4 | 18 | P1 |

### Priority Breakdown

| Priority | Story Count | Story Points |
|----------|-------------|--------------|
| P0 (Critical) | 30 | 145 |
| P1 (High) | 14 | 62 |
| P2 (Medium) | 2 | 5 |
| **TOTAL** | **46** | **212** |

---

## Testing Requirements

### Unit Testing
- Restaurant CRUD operations
- Operating hours validation logic
- Capacity calculation algorithms
- Geocoding integration
- Image processing pipeline
- Target: 85%+ code coverage

### Integration Testing
- End-to-end onboarding wizard flow
- Restaurant profile API endpoints
- Image upload to Azure Blob Storage
- Operating hours availability checks
- Table management operations

### Performance Testing
- Image upload: < 2 seconds per 5MB image
- Restaurant creation: < 1 second
- Get restaurant details: < 150ms
- Image processing: < 5 seconds per image
- Load test: 100 concurrent restaurant profile loads

### User Acceptance Testing
- Restaurant owner completes onboarding in < 30 minutes
- All required fields validated properly
- Images display correctly on public profile
- Operating hours reflect correctly in availability
- Table capacity calculations accurate

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-08 | Product Team | Initial restaurant management breakdown |

**Review Schedule:** Sprint planning (every 2 weeks)  
**Approval Required:** Product Owner, Restaurant Success Team

---

**End of Restaurant Management Domain Document**
