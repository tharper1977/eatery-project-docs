# Admin Portal Domain
## Features & User Stories

**Domain:** Admin Portal  
**Epic Prefix:** ADMIN  
**Owner:** Frontend Engineer + Data Engineer  
**Version:** 1.0  
**Date:** February 8, 2026

---

## Table of Contents

1. [Domain Overview](#domain-overview)
2. [Epic: ADMIN-001 - Analytics Dashboard](#epic-admin-001-analytics-dashboard)
3. [Epic: ADMIN-002 - Restaurant Management Portal](#epic-admin-002-restaurant-management-portal)
4. [Epic: ADMIN-003 - User Management Interface](#epic-admin-003-user-management-interface)
5. [Epic: ADMIN-004 - Reporting & Data Export](#epic-admin-004-reporting--data-export)
6. [Phase Summary](#phase-summary)
7. [Testing Requirements](#testing-requirements)

---

## Domain Overview

### Purpose
The Admin Portal provides restaurant administrators and platform operators with tools to manage restaurants, monitor reservations, analyze performance, and generate reports.

### Key Stakeholders
- **Primary Users:** Restaurant admins (owners, managers)
- **Secondary Users:** Platform admins (EateryBook operations team)

### Business Value
- Enable data-driven restaurant decisions
- Reduce manual operations time by 60%
- Provide visibility into performance metrics
- Support restaurant retention and success
- Generate actionable insights

### Technical Components
- React + TypeScript (admin portal frontend)
- Chart.js / Recharts (data visualization)
- .NET 10 backend (analytics API)
- SQL Server (OLAP queries, columnstore indexes)
- Power BI (embedded reports - Phase 2)

---

## Epic: ADMIN-001 - Analytics Dashboard

**Epic ID:** ADMIN-001  
**Epic Name:** Analytics Dashboard  
**Owner:** Frontend Engineer + Data Engineer  
**Duration:** 6 weeks  
**Story Points:** 89  
**Priority:** P0 (Critical)

### Epic Description
Build comprehensive analytics dashboards that provide restaurants and platform administrators with real-time and historical performance metrics through visualizations and key performance indicators.

### Business Goals
- Help restaurants optimize operations and increase revenue
- Identify underperforming restaurants for targeted support
- Provide data for commission pricing decisions
- Enable restaurants to see ROI of EateryBook platform

---

### Feature: ADMIN-001-F01 - Dashboard Homepage (Restaurant Admin)

**Feature Description:** Restaurant-specific dashboard showing key metrics and recent activity.

**Acceptance Criteria:**
- KPI cards (today, this week, this month)
- Trend charts (reservations over time)
- Quick action buttons
- Recent reservations list

#### User Stories

**Story ADMIN-001-F01-S01:** Dashboard Overview Cards
```
As a restaurant admin
I want to see key metrics at a glance
So that I know how my business is performing

Acceptance Criteria:
- 4 KPI cards:
  * Reservations Today (with % change vs. yesterday)
  * Reservations This Week (with % change vs. last week)
  * Reservations This Month (with % change vs. last month)
  * Total Covers (lifetime)
- Each card shows number, percentage change, and trend icon
- Color coding: green (up), red (down), gray (neutral)
- Click card to see detailed breakdown

Story Points: 8
Priority: P0
```

**Story ADMIN-001-F01-S02:** Reservations Trend Chart
```
As a restaurant admin
I want to see reservation trends over time
So that I can identify patterns

Acceptance Criteria:
- Line chart showing reservations per day (last 30 days)
- Hover shows exact count for each day
- Toggle views: 7 days, 30 days, 90 days, 12 months
- Compare to previous period (dashed line)
- Export chart as image

Story Points: 8
Priority: P0
```

**Story ADMIN-001-F01-S03:** Quick Actions Panel
```
As a restaurant admin
I want quick access to common tasks
So that I can work efficiently

Acceptance Criteria:
- Quick action buttons:
  * Add Table
  * Update Operating Hours
  * View Today's Reservations
  * Edit Restaurant Profile
  * Download Reports
- Buttons navigate to relevant pages
- Badge showing pending items (e.g., "3 pending confirmations")

Story Points: 5
Priority: P0
```

**Story ADMIN-001-F01-S04:** Upcoming Reservations Widget
```
As a restaurant admin
I want to see upcoming reservations
So that I can prepare for guests

Acceptance Criteria:
- List of next 10 reservations (chronological)
- Each shows: time, party size, diner name, table number
- Status badge (Confirmed, Pending, Seated)
- Click to view full reservation details
- "View All Reservations" link
- Auto-refresh every 30 seconds

Story Points: 5
Priority: P0
```

---

### Feature: ADMIN-001-F02 - Restaurant Performance Metrics

**Feature Description:** Detailed analytics on restaurant performance including covers, revenue, cancellations, and no-shows.

**Acceptance Criteria:**
- Metrics displayed in charts and tables
- Date range filtering
- Comparison to previous periods
- Export to CSV

#### User Stories

**Story ADMIN-001-F02-S01:** Covers & Revenue Analytics
```
As a restaurant admin
I want to see covers and revenue data
So that I can track business performance

Acceptance Criteria:
- Bar chart: covers per day (last 30 days)
- Total covers and revenue for selected period
- Average party size
- Revenue breakdown by day/week/month
- Filter by date range
- Commission amount (if applicable)

Story Points: 13
Priority: P0
```

**Story ADMIN-001-F02-S02:** Peak Time Analysis
```
As a restaurant admin
I want to identify peak booking times
So that I can optimize staffing

Acceptance Criteria:
- Heat map: reservations by day of week and hour
- Identifies busiest days (e.g., "Friday and Saturday")
- Identifies busiest times (e.g., "6-8 PM")
- Table showing covers by time slot
- Comparison to restaurant capacity (utilization %)

Story Points: 13
Priority: P0
```

**Story ADMIN-001-F02-S03:** Cancellation & No-Show Tracking
```
As a restaurant admin
I want to track cancellations and no-shows
So that I can minimize revenue loss

Acceptance Criteria:
- Cancellation rate (% of total reservations)
- No-show rate (% of confirmed reservations)
- Trend over time (line chart)
- List of repeat no-show diners
- Late cancellation tracking (< 24 hours)
- Estimated revenue loss from no-shows

Story Points: 8
Priority: P1
```

---

### Feature: ADMIN-001-F03 - Booking Source Analytics

**Feature Description:** Track where reservations are coming from (direct, search, recommendations).

**Acceptance Criteria:**
- Breakdown by source
- Conversion funnel
- Channel performance

#### User Stories

**Story ADMIN-001-F03-S01:** Reservation Source Breakdown
```
As a restaurant admin
I want to know where my reservations come from
So that I can understand my customer acquisition

Acceptance Criteria:
- Pie chart: reservation sources
  * Direct (restaurant profile)
  * Search results
  * Recommendations
  * Email/SMS link
  * Repeat booking
- Percentage and count for each source
- Trend over time (stacked area chart)

Story Points: 8
Priority: P1
```

---

### Feature: ADMIN-001-F04 - Customer Analytics

**Feature Description:** Insights into diner behavior including repeat customers, party sizes, and preferences.

**Acceptance Criteria:**
- Repeat customer rate
- Average party size
- Popular booking times
- Diner demographics (aggregate)

#### User Stories

**Story ADMIN-001-F04-S01:** Repeat Customer Analysis
```
As a restaurant admin
I want to know my repeat customer rate
So that I can measure loyalty

Acceptance Criteria:
- Repeat customer rate (% of diners with 2+ reservations)
- Top 10 repeat customers (name, reservation count)
- Average days between visits
- Lifetime value per customer (avg check × visits)
- Trend: new vs. returning customers (stacked bar chart)

Story Points: 13
Priority: P1
```

**Story ADMIN-001-F04-S02:** Party Size Distribution
```
As a restaurant admin
I want to see party size distribution
So that I can optimize table configuration

Acceptance Criteria:
- Bar chart: reservations by party size (1-20)
- Average party size
- Most common party sizes highlighted
- Recommendation: "Consider adding more 2-person tables"

Story Points: 5
Priority: P2
```

---

### Feature: ADMIN-001-F05 - Platform Admin Dashboard

**Feature Description:** Platform-level dashboard for EateryBook operations team.

**Acceptance Criteria:**
- Aggregate metrics across all restaurants
- Restaurant health indicators
- Growth metrics
- System performance

#### User Stories

**Story ADMIN-001-F05-S01:** Platform-Wide Metrics
```
As a platform admin
I want to see aggregate metrics
So that I can monitor business health

Acceptance Criteria:
- Total restaurants, active restaurants
- Total reservations (today, this week, this month)
- Total revenue (commissions)
- Growth rates (MoM, YoY)
- Top performing restaurants (by revenue)
- Underperforming restaurants (low bookings)

Story Points: 13
Priority: P1
```

---

### Feature: ADMIN-001-F06 - Data Visualization Library

**Feature Description:** Reusable chart components for consistent visualizations.

**Acceptance Criteria:**
- Chart library (Chart.js or Recharts)
- Consistent styling and colors
- Responsive design
- Accessibility (ARIA labels)

#### User Stories

**Story ADMIN-001-F06-S01:** Chart Component Library
```
As the frontend team
I want reusable chart components
So that visualizations are consistent

Acceptance Criteria:
- Components: LineChart, BarChart, PieChart, HeatMap
- Props: data, title, labels, colors, responsive
- Consistent color palette (EateryBook brand colors)
- Hover tooltips with data values
- Responsive (mobile-friendly)
- Accessibility: ARIA labels, keyboard navigation

Story Points: 8
Priority: P0
```

---

## Epic: ADMIN-002 - Restaurant Management Portal

**Epic ID:** ADMIN-002  
**Epic Name:** Restaurant Management Portal  
**Owner:** Frontend Engineer  
**Duration:** 4 weeks  
**Story Points:** 55  
**Priority:** P0 (Critical)

### Epic Description
Build management interfaces for restaurant admins to view and update their restaurant settings, tables, hours, and profile information.

### Business Goals
- Enable self-service restaurant management
- Reduce support tickets by 70%
- Improve data accuracy through direct updates
- Empower restaurant admins

---

### Feature: ADMIN-002-F01 - Restaurant Settings Page

**Feature Description:** Centralized page for editing restaurant details.

**Acceptance Criteria:**
- Edit basic information (name, description, etc.)
- Update contact information
- Manage operating hours
- Configure reservation settings

#### User Stories

**Story ADMIN-002-F01-S01:** Edit Restaurant Profile
```
As a restaurant admin
I want to edit my restaurant's profile
So that information stays current

Acceptance Criteria:
- Form with all editable fields:
  * Restaurant name, description
  * Phone number, email, website
  * Address (with geocoding validation)
  * Cuisine types (multi-select)
  * Price range
  * Capacity
- Real-time validation
- "Save Changes" button
- Success notification

Story Points: 8
Priority: P0
```

**Story ADMIN-002-F01-S02:** Manage Operating Hours
```
As a restaurant admin
I want to update my operating hours
So that reservations reflect accurate availability

Acceptance Criteria:
- Weekly schedule editor (same as onboarding)
- Each day: open time, close time, or "Closed"
- Split shifts supported
- "Copy to all days" feature
- Save and validate hours
- Shows impact: "Reservations outside these hours will be cancelled"

Story Points: 8
Priority: P0
```

**Story ADMIN-002-F01-S03:** Reservation Settings
```
As a restaurant admin
I want to configure reservation settings
So that the system matches my policies

Acceptance Criteria:
- Settings:
  * Default reservation duration (default 2 hours)
  * Buffer time between reservations (default 30 min)
  * Max party size (default 20)
  * Require reservation confirmation (yes/no)
  * Accept same-day reservations (yes/no)
- Save settings
- Tooltips explaining each setting

Story Points: 5
Priority: P1
```

---

### Feature: ADMIN-002-F02 - Table Management Interface

**Feature Description:** Interface for adding, editing, and removing tables.

**Acceptance Criteria:**
- Table list with CRUD operations
- Bulk actions
- Validation against reservations

#### User Stories

**Story ADMIN-002-F02-S01:** Table Management Grid
```
As a restaurant admin
I want to manage my tables
So that capacity is accurate

Acceptance Criteria:
- Data table showing all tables
- Columns: Table Number, Capacity, Type, Status
- Sortable and filterable
- Actions: Edit, Delete
- "Add Table" button
- Total capacity shown at top

Story Points: 8
Priority: P0
```

**Story ADMIN-002-F02-S02:** Add/Edit Table Modal
```
As a restaurant admin
I want to add or edit tables
So that I can adjust capacity

Acceptance Criteria:
- Modal with form:
  * Table number (required, unique)
  * Capacity (1-20)
  * Type dropdown (Standard, Bar, Patio, etc.)
  * Attributes: Outdoor, Window, Accessible
- Validation: table number must be unique
- Save updates table list

Story Points: 5
Priority: P0
```

**Story ADMIN-002-F02-S03:** Delete Table Validation
```
As the system
I want to prevent deleting tables with future reservations
So that bookings aren't affected

Acceptance Criteria:
- Check for future reservations before deletion
- If reservations exist: warning modal
- Options: "Cancel delete" or "Delete and cancel reservations"
- If no reservations: confirm deletion
- Update total capacity after deletion

Story Points: 5
Priority: P0
```

---

### Feature: ADMIN-002-F03 - Image Gallery Management

**Feature Description:** Manage restaurant photos (covered in REST-004, reference here).

**Acceptance Criteria:**
- Upload, reorder, delete images
- Set cover photo
- Image optimization

#### User Stories

**Story ADMIN-002-F03-S01:** Image Gallery Page
```
As a restaurant admin
I want to manage my restaurant's photos
So that my profile looks appealing

Acceptance Criteria:
- See REST-004-F02 for detailed requirements
- Link from restaurant settings: "Manage Photos"
- Grid view of all images
- Upload, reorder, set cover, delete

Story Points: (See REST-004-F02)
Priority: P0
```

---

### Feature: ADMIN-002-F04 - Admin User Management

**Feature Description:** Manage multiple admin users for a restaurant (owners, managers, staff).

**Acceptance Criteria:**
- Invite additional admins
- Assign roles and permissions
- Revoke access

#### User Stories

**Story ADMIN-002-F04-S01:** Manage Admin Users
```
As a restaurant owner
I want to add other staff as admins
So that they can help manage reservations

Acceptance Criteria:
- List of current admins (name, email, role)
- "Invite Admin" button
- Invite form: email, role (Owner, Manager, Staff)
- Email invitation sent with signup link
- Revoke access button (confirm before removing)
- Owner cannot revoke themselves

Story Points: 13
Priority: P1
```

---

### Feature: ADMIN-002-F05 - Notification Settings (Restaurant)

**Feature Description:** Configure which notifications the restaurant receives.

**Acceptance Criteria:**
- Email and SMS settings
- Notification types
- Multiple contacts

#### User Stories

**Story ADMIN-002-F05-S01:** Restaurant Notification Settings
```
As a restaurant admin
I want to control restaurant notifications
So that the right people are informed

Acceptance Criteria:
- Email for new reservations (on/off)
- Email for cancellations (on/off)
- SMS for urgent issues (on/off)
- Multiple recipients (add email addresses)
- Save settings

Story Points: 5
Priority: P2
```

---

## Epic: ADMIN-003 - User Management Interface

**Epic ID:** ADMIN-003  
**Epic Name:** User Management Interface  
**Owner:** Frontend Engineer  
**Duration:** 3 weeks  
**Story Points:** 34  
**Priority:** P1 (High)

### Epic Description
Platform admin interface for searching, viewing, and managing user accounts (diners and restaurant admins).

### Business Goals
- Support customer service operations
- Enable account troubleshooting
- Manage user access and restrictions
- Monitor user activity for fraud detection

---

### Feature: ADMIN-003-F01 - User Search & List

**Feature Description:** Search and list all users (diners and restaurant admins).

**Acceptance Criteria:**
- Search by email, name, phone
- Filter by user type, status
- Paginated results

#### User Stories

**Story ADMIN-003-F01-S01:** User Search Interface
```
As a platform admin
I want to search for users
So that I can find specific accounts

Acceptance Criteria:
- Search bar: search by email, name, or phone
- Filters: user type (Diner, Restaurant Admin), status (Active, Suspended)
- Results table: name, email, user type, joined date, last login
- Click row to view user details
- Pagination (50 per page)

Story Points: 8
Priority: P1
```

---

### Feature: ADMIN-003-F02 - User Detail View

**Feature Description:** Detailed view of a single user account.

**Acceptance Criteria:**
- User profile information
- Account activity (reservations, logins)
- Admin actions (suspend, delete)

#### User Stories

**Story ADMIN-003-F02-S01:** View User Profile
```
As a platform admin
I want to view user details
So that I can troubleshoot issues

Acceptance Criteria:
- User info: name, email, phone, joined date, last login
- Account status badge (Active, Suspended, Deleted)
- Reservation history (last 20)
- Login history (last 10)
- Notes field (admin notes, not visible to user)
- Action buttons: Suspend Account, Delete Account

Story Points: 8
Priority: P1
```

**Story ADMIN-003-F02-S02:** Suspend User Account
```
As a platform admin
I want to suspend problematic users
So that they can't make reservations

Acceptance Criteria:
- "Suspend Account" button
- Confirmation modal: "Reason for suspension?"
- Reason dropdown: Policy Violation, No-Shows, Fraud, Other
- Notes field for details
- Suspend account: user cannot log in or book
- Send email notification to user
- Can unsuspend later

Story Points: 8
Priority: P1
```

---

### Feature: ADMIN-003-F03 - Restaurant Account Management

**Feature Description:** Manage restaurant accounts and subscriptions.

**Acceptance Criteria:**
- View restaurant details
- Change subscription tier
- View payment history

#### User Stories

**Story ADMIN-003-F03-S01:** Restaurant Account Details
```
As a platform admin
I want to view restaurant account details
So that I can manage partnerships

Acceptance Criteria:
- Restaurant profile
- Subscription tier and pricing
- Total reservations and revenue
- Payment history
- Account status (Active, Trial, Suspended)
- Action buttons: Change Tier, Suspend Account

Story Points: 8
Priority: P1
```

---

## Epic: ADMIN-004 - Reporting & Data Export

**Epic ID:** ADMIN-004  
**Epic Name:** Reporting & Data Export  
**Owner:** Data Engineer  
**Duration:** 2 weeks  
**Story Points:** 21  
**Priority:** P1 (High)

### Epic Description
Enable restaurants and platform admins to generate custom reports and export data for external analysis.

### Business Goals
- Provide data for accounting and tax purposes
- Enable external BI tool integration
- Support regulatory compliance (data requests)
- Empower data-driven decision making

---

### Feature: ADMIN-004-F01 - Report Generation

**Feature Description:** Generate pre-defined reports (reservations, revenue, customers).

**Acceptance Criteria:**
- Report templates
- Date range selection
- Export to CSV/PDF

#### User Stories

**Story ADMIN-004-F01-S01:** Reservations Report
```
As a restaurant admin
I want to export a reservations report
So that I can analyze bookings externally

Acceptance Criteria:
- Report: "Reservations Report"
- Filters: date range, status
- Columns: Reservation Date, Time, Party Size, Diner Name, 
  Email, Phone, Status, Special Requests, Confirmation Number
- Export formats: CSV, Excel
- Download button

Story Points: 5
Priority: P1
```

**Story ADMIN-004-F01-S02:** Revenue Report
```
As a restaurant admin
I want to export a revenue report
So that I can track commissions

Acceptance Criteria:
- Report: "Revenue & Commissions Report"
- Filters: date range
- Columns: Date, Reservations, Covers, Estimated Revenue, 
  Commission Amount, Commission Rate
- Totals row at bottom
- Export formats: CSV, Excel, PDF

Story Points: 5
Priority: P1
```

---

### Feature: ADMIN-004-F02 - Data Export API

**Feature Description:** API endpoints for exporting data programmatically.

**Acceptance Criteria:**
- REST API for data export
- Authentication required
- Rate limiting
- Supports large datasets

#### User Stories

**Story ADMIN-004-F02-S01:** Export Data API
```
As a restaurant with external BI tools
I want to export data via API
So that I can integrate with my systems

Acceptance Criteria:
- GET /api/admin/restaurants/:id/export?type=reservations&from=2026-01-01&to=2026-01-31
- Returns CSV or JSON
- Authentication: Bearer token (API key)
- Rate limit: 100 requests per hour
- Paginated for large datasets

Story Points: 8
Priority: P2
```

---

### Feature: ADMIN-004-F03 - Scheduled Reports

**Feature Description:** Schedule recurring reports to be emailed automatically.

**Acceptance Criteria:**
- Configure report schedule
- Email reports on schedule
- Manage scheduled reports

#### User Stories

**Story ADMIN-004-F03-S01:** Schedule Recurring Reports
```
As a restaurant admin
I want to receive weekly reports automatically
So that I stay informed without manual effort

Acceptance Criteria:
- "Schedule Report" button on report page
- Configure: report type, frequency (daily, weekly, monthly), 
  recipients (email addresses)
- Reports generated and emailed on schedule
- Manage scheduled reports: edit, pause, delete

Story Points: 13
Priority: P2
```

---

## Phase Summary

### Admin Portal Domain Totals

| Epic | Features | Stories | Story Points | Duration |
|------|----------|---------|--------------|----------|
| ADMIN-001: Analytics Dashboard | 8 | 14 | 89 | 6 weeks |
| ADMIN-002: Restaurant Management Portal | 6 | 11 | 55 | 4 weeks |
| ADMIN-003: User Management Interface | 5 | 5 | 34 | 3 weeks |
| ADMIN-004: Reporting & Data Export | 4 | 5 | 21 | 2 weeks |
| **TOTAL** | **23** | **35** | **199** | **15 weeks** |

### Feature Summary

| Feature ID | Feature Name | Stories | Points | Priority |
|------------|--------------|---------|--------|----------|
| ADMIN-001-F01 | Dashboard Homepage (Restaurant Admin) | 4 | 26 | P0 |
| ADMIN-001-F02 | Restaurant Performance Metrics | 3 | 34 | P0 |
| ADMIN-001-F03 | Booking Source Analytics | 1 | 8 | P1 |
| ADMIN-001-F04 | Customer Analytics | 2 | 18 | P1 |
| ADMIN-001-F05 | Platform Admin Dashboard | 1 | 13 | P1 |
| ADMIN-001-F06 | Data Visualization Library | 1 | 8 | P0 |
| ADMIN-002-F01 | Restaurant Settings Page | 3 | 21 | P0 |
| ADMIN-002-F02 | Table Management Interface | 3 | 18 | P0 |
| ADMIN-002-F03 | Image Gallery Management | (See REST-004) | - | P0 |
| ADMIN-002-F04 | Admin User Management | 1 | 13 | P1 |
| ADMIN-002-F05 | Notification Settings (Restaurant) | 1 | 5 | P2 |
| ADMIN-003-F01 | User Search & List | 1 | 8 | P1 |
| ADMIN-003-F02 | User Detail View | 2 | 16 | P1 |
| ADMIN-003-F03 | Restaurant Account Management | 1 | 8 | P1 |
| ADMIN-004-F01 | Report Generation | 2 | 10 | P1 |
| ADMIN-004-F02 | Data Export API | 1 | 8 | P2 |
| ADMIN-004-F03 | Scheduled Reports | 1 | 13 | P2 |

### Priority Breakdown

| Priority | Story Count | Story Points |
|----------|-------------|--------------|
| P0 (Critical) | 16 | 107 |
| P1 (High) | 15 | 79 |
| P2 (Medium) | 4 | 13 |
| **TOTAL** | **35** | **199** |

---

## Testing Requirements

### Unit Testing
- Chart data transformation logic
- Report generation functions
- Data aggregation calculations
- Target: 80%+ code coverage

### Integration Testing
- Dashboard data loading
- Report export workflows
- User management operations
- Data visualization rendering

### Performance Testing
- Dashboard load time: < 2 seconds
- Report generation: < 5 seconds for 10,000 rows
- Large dataset exports: streaming for 100,000+ rows
- Chart rendering: < 500ms

### User Acceptance Testing
- Restaurant admins can navigate dashboard easily
- Reports contain accurate data
- Charts are readable and informative
- Mobile responsiveness for dashboard

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-08 | Product Team | Initial admin portal breakdown |

**Review Schedule:** Sprint planning (every 2 weeks)  
**Approval Required:** Product Owner, CTO

---

**End of Admin Portal Domain Document**
