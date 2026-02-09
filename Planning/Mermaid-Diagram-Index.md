# EateryBook Project - Mermaid Diagram Index
## Visual Documentation Reference

**Purpose:** Quick reference to all Mermaid diagrams across planning documents  
**Last Updated:** February 8, 2026

---

## Phase 0: Foundation & Setup

### Phase-0-Technical-Work.md
No diagrams currently (infrastructure setup - could add Azure architecture)

---

## Phase 1: MVP Development

### Phase-1-Technical-Work.md ? COMPLETE

#### System Architecture
1. **Multi-Layer System Architecture** - Flowchart showing Frontend ? API Gateway ? Microservices ? Shared Services
2. **Clean Architecture (Onion)** - Layered dependency graph
3. **Authentication Flow** - Sequence diagram for login/register
4. **Reservation Creation Flow** - Flowchart with business rule validation
5. **Double-Booking Prevention** - Graph showing row-level locking
6. **Availability Calculation Architecture** - Flowchart with caching
7. **Time Slot Generation** - Gantt chart showing table availability
8. **Search Architecture** - Elasticsearch integration flowchart
9. **Geolocation Search** - Geo-distance filtering flow
10. **Notification System Architecture** - Event-driven architecture
11. **Notification Lifecycle** - State diagram with retry logic
12. **Reminder Scheduling Timeline** - Timeline visualization

---

## Domain Documents

### Domain-User-Management.md ? COMPLETE

1. **Authentication Architecture Overview** - Multi-provider auth system
2. **Registration Flow** - Sequence diagram with validation
3. **Login Flow with JWT** - Token generation and validation
4. **OAuth Social Login Flow** - Google/Facebook/Apple integration

**Diagrams Added:**
- System architecture for authentication
- End-to-end registration sequence
- JWT token lifecycle
- OAuth 2.0 flow with external providers

---

### Domain-Restaurant-Management.md ? COMPLETE

1. **Restaurant Onboarding Architecture** - Multi-step wizard flow
2. **Onboarding Wizard State Machine** - Step-by-step progression
3. **Geocoding Integration Flow** - Google Maps API sequence
4. **Operating Hours Architecture** - Regular + special hours
5. **Operating Hours Check Logic** - Validation flowchart
6. **Split Shift Example** - Gantt chart visualization

**Diagrams Added:**
- Complete onboarding flow
- Wizard state transitions
- Address validation with Google Maps
- Operating hours management system

---

### Domain-Reservation-Management.md
**Status:** ? TO BE ADDED

**Recommended Diagrams:**
1. Reservation state machine (Pending ? Confirmed ? Seated ? Completed)
2. Modification/cancellation policy flowchart
3. Business rule enforcement (RS-001 through RS-005)
4. Table assignment algorithm
5. Concurrent booking conflict resolution

---

### Domain-Search-Discovery.md
**Status:** ? TO BE ADDED

**Recommended Diagrams:**
1. Search request flow (user query ? results)
2. Elasticsearch indexing pipeline
3. Recommendation engine architecture
4. Filter application logic

---

### Domain-Notifications.md ? COMPLETE (via Phase-1-Technical)

**Diagrams Available in Phase-1-Technical-Work.md:**
1. Notification System Architecture
2. Notification Lifecycle State Diagram
3. Reminder Scheduling Timeline

---

### Domain-Admin-Portal.md
**Status:** ? TO BE ADDED

**Recommended Diagrams:**
1. Dashboard data flow
2. Analytics aggregation pipeline
3. Report generation process
4. User management hierarchy

---

## Summary of Completed Diagrams

| Document | Diagrams Added | Status |
|----------|----------------|--------|
| Phase-1-Technical-Work.md | 12 | ? Complete |
| Domain-User-Management.md | 4 | ? Complete |
| Domain-Restaurant-Management.md | 6 | ? Complete |
| Domain-Reservation-Management.md | 0 | ? Pending |
| Domain-Search-Discovery.md | 0 | ? Pending |
| Domain-Notifications.md | 3 (in Phase-1) | ? Complete |
| Domain-Admin-Portal.md | 0 | ? Pending |
| **TOTAL** | **25** | **68% Complete** |

---

## Diagram Types Used

### Flowcharts (graph TB/LR)
- System architectures
- Process flows
- Decision trees

### Sequence Diagrams
- Authentication flows
- API interactions
- Multi-system communications

### State Diagrams
- Workflow states
- Lifecycle management
- Retry logic

### Gantt Charts
- Time-based operations
- Table availability
- Shift schedules

### Timelines
- Event sequences
- Notification scheduling

---

## Benefits of Mermaid Diagrams

? **Version Control Friendly** - Text-based, easy to diff and merge  
? **GitHub Compatible** - Renders automatically in markdown  
? **Maintainable** - Edit code, not images  
? **Consistent Style** - Color-coded by architectural layer  
? **Interactive** - Can be zoomed and navigated in supporting tools  
? **Professional** - Clean, consistent visualizations  

---

## Color Scheme Standards

| Layer/Type | Color | Usage |
|------------|-------|-------|
| Frontend | `#e3f2fd` (light blue) | UI, client applications |
| API/Gateway | `#fff3e0` (light orange) | API layer, gateways |
| Services | `#f3e5f5` (light purple) | Business logic, microservices |
| Storage | `#e8f5e9` (light green) | Databases, caches |
| External | `#fff3e0` (light orange) | Third-party services |
| Success | `#c8e6c9` (green) | Successful paths, completion |
| Error | `#ffcdd2` (red) | Error paths, failures |
| Critical | `#ffebee` (light red) | Important operations, locks |

---

## How to View Diagrams

### In GitHub/GitLab
- Diagrams render automatically in markdown preview
- Click to zoom/interact

### In VS Code
- Install "Markdown Preview Mermaid Support" extension
- Preview markdown file (Ctrl+Shift+V)

### In Other Editors
- Most modern markdown editors support Mermaid
- Fallback: Copy code to https://mermaid.live

---

## Next Steps

### Remaining Domain Documents (Priority Order)

1. **Domain-Reservation-Management.md** (HIGH)
   - Core business logic diagrams
   - State machine for reservations
   - Business rule enforcement flows

2. **Domain-Search-Discovery.md** (MEDIUM)
   - Search flow visualization
   - Recommendation algorithm

3. **Domain-Admin-Portal.md** (MEDIUM)
   - Dashboard architecture
   - Analytics pipeline

4. **Phase-0-Technical-Work.md** (LOW)
   - Azure infrastructure diagram
   - CI/CD pipeline visualization

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-08 | Documentation Team | Initial diagram index |

**Maintenance:** Update this index when adding new diagrams  
**Review:** Monthly check for consistency

---

**End of Mermaid Diagram Index**
