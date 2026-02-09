# Notifications Domain
## Features & User Stories

**Domain:** Notifications  
**Epic Prefix:** NOTIF  
**Owner:** Backend Engineer + Frontend Engineer  
**Version:** 1.0  
**Date:** February 8, 2026

---

## Table of Contents

1. [Domain Overview](#domain-overview)
2. [Epic: NOTIF-001 - Email Notification System](#epic-notif-001-email-notification-system)
3. [Epic: NOTIF-002 - SMS Notification System](#epic-notif-002-sms-notification-system)
4. [Epic: NOTIF-003 - Notification Scheduling & Queue](#epic-notif-003-notification-scheduling--queue)
5. [Epic: NOTIF-004 - Notification Preferences Management](#epic-notif-004-notification-preferences-management)
6. [Phase Summary](#phase-summary)
7. [Testing Requirements](#testing-requirements)

---

## Domain Overview

### Purpose
The Notifications domain handles all communication with users through email and SMS channels, including transactional messages, reminders, and marketing communications.

### Key Stakeholders
- **Primary Users:** Diners (receiving notifications)
- **Secondary Users:** Restaurant admins (receiving notifications)
- **Platform:** Operations team (monitoring delivery)

### Business Value
- Reduce no-shows by 30% through reminders
- Improve user engagement with timely updates
- Build trust through reliable confirmations
- Comply with communication regulations (CAN-SPAM, TCPA)
- Enable future marketing campaigns

### Business Rules Referenced
- **NR-001:** Reservation confirmation notifications
- **NR-002:** Cancellation notifications

### Technical Components
- SendGrid (email delivery)
- Twilio (SMS delivery)
- Azure Service Bus (message queue)
- SQL Server (notification tracking)
- .NET 10 backend (notification service)

---

## Epic: NOTIF-001 - Email Notification System

**Epic ID:** NOTIF-001  
**Epic Name:** Email Notification System  
**Owner:** Backend Engineer  
**Duration:** 3 weeks  
**Story Points:** 34  
**Priority:** P0 (Critical)

### Epic Description
Build a reliable email notification system that sends transactional emails for reservation confirmations, reminders, modifications, and cancellations.

### Business Goals
- Email delivery rate > 98%
- Open rate > 40% for transactional emails
- Send within 30 seconds of trigger event
- Maintain sender reputation (bounce rate < 2%)

---

### Feature: NOTIF-001-F01 - SendGrid Integration

**Feature Description:** Integrate SendGrid for email delivery with templates and tracking.

**Acceptance Criteria:**
- SendGrid account configured
- Domain verified (SPF, DKIM, DMARC)
- API key stored securely (Azure Key Vault)
- Rate limiting handled

#### User Stories

**Story NOTIF-001-F01-S01:** SendGrid Account Setup
```
As a DevOps engineer
I want to set up SendGrid for email delivery
So that we can send notifications

Acceptance Criteria:
- Create SendGrid account (paid tier)
- Verify sender domain: eaterybook.com
- Configure DNS records (SPF, DKIM, DMARC)
- Verify domain ownership
- Store API key in Azure Key Vault
- Test email delivery

Story Points: 5
Priority: P0
```

**Story NOTIF-001-F01-S02:** Email Service Wrapper
```
As the backend system
I want an email service wrapper
So that sending emails is consistent

Acceptance Criteria:
- Service class: EmailService
- Method: SendEmailAsync(to, subject, htmlContent, textContent)
- Handles SendGrid API calls
- Retry logic (3 attempts with exponential backoff)
- Error logging to Azure Application Insights
- Returns delivery status (success/failure)

Story Points: 5
Priority: P0
```

---

### Feature: NOTIF-001-F02 - Email Templates

**Feature Description:** Create responsive HTML email templates for all notification types.

**Acceptance Criteria:**
- Professional, mobile-responsive designs
- Consistent branding
- Dynamic content (personalization)
- Plain text alternatives

#### User Stories

**Story NOTIF-001-F02-S01:** Email Template Framework
```
As the notification system
I want reusable email templates
So that emails look professional and consistent

Acceptance Criteria:
- Base template with header, body, footer
- EateryBook logo and branding
- Responsive design (mobile-friendly)
- Dynamic variables: {{userName}}, {{restaurantName}}, etc.
- Plain text alternative for each template
- Unsubscribe link in footer

Story Points: 8
Priority: P0
```

**Story NOTIF-001-F02-S02:** NR-001 - Reservation Confirmation Email
```
As a diner
I want to receive a confirmation email after booking
So that I have proof of my reservation

Acceptance Criteria:
- Subject: "Reservation Confirmed at [Restaurant Name]"
- Contains: confirmation number, restaurant details, 
  date/time, party size, special requests
- "Add to Calendar" button (ICS file attachment)
- "Get Directions" link (Google Maps)
- "View/Modify Reservation" link
- Sent immediately after booking (< 30 seconds)

Story Points: 5
Priority: P0
```

**Story NOTIF-001-F02-S03:** NR-001 - Reservation Reminder Email (24 Hours)
```
As a diner
I want to receive a reminder 24 hours before my reservation
So that I don't forget

Acceptance Criteria:
- Subject: "Reminder: Your reservation tomorrow at [Restaurant Name]"
- Contains: same details as confirmation
- "Modify Reservation" and "Cancel" buttons
- Friendly tone: "Looking forward to seeing you!"
- Sent exactly 24 hours before reservation

Story Points: 3
Priority: P0
```

**Story NOTIF-001-F02-S04:** NR-001 - Reservation Reminder Email (2 Hours)
```
As a diner
I want to receive a reminder 2 hours before my reservation
So that I leave on time

Acceptance Criteria:
- Subject: "Reminder: Your reservation today at [Restaurant Name]"
- Contains: time, address, parking info
- "Running late? Call restaurant" (phone number)
- "Get Directions" link
- Sent exactly 2 hours before reservation

Story Points: 3
Priority: P0
```

**Story NOTIF-001-F02-S05:** Reservation Modification Email
```
As a diner
I want to receive confirmation when I modify my reservation
So that I know the change was successful

Acceptance Criteria:
- Subject: "Reservation Updated at [Restaurant Name]"
- Highlights what changed (date, time, party size)
- Shows old and new details
- New confirmation number if applicable
- Sent immediately after modification

Story Points: 3
Priority: P0
```

**Story NOTIF-001-F02-S06:** NR-002 - Reservation Cancellation Email
```
As a diner
I want to receive confirmation when I cancel
So that I know the cancellation was processed

Acceptance Criteria:
- Subject: "Reservation Cancelled at [Restaurant Name]"
- Contains: original reservation details
- Cancellation timestamp
- "We're sorry to see you go" message
- "Book again" link to restaurant page
- Sent immediately after cancellation

Story Points: 3
Priority: P0
```

---

### Feature: NOTIF-001-F03 - Email Delivery Tracking

**Feature Description:** Track email delivery status, opens, and clicks.

**Acceptance Criteria:**
- Store delivery status in database
- Track opens and clicks via SendGrid webhooks
- Monitor bounce and spam complaints

#### User Stories

**Story NOTIF-001-F03-S01:** Email Tracking Database
```
As the system
I want to track email delivery status
So that we can monitor success rates

Acceptance Criteria:
- EmailNotifications table
- Columns: id, userId, type, recipientEmail, subject, 
  sendGridMessageId, status, sentAt, deliveredAt, openedAt
- Status values: Queued, Sent, Delivered, Opened, Bounced, Failed
- Index on userId and sentAt

Story Points: 5
Priority: P1
```

**Story NOTIF-001-F03-S02:** SendGrid Webhook Handler
```
As the system
I want to receive delivery events from SendGrid
So that we can track email status

Acceptance Criteria:
- POST /api/webhooks/sendgrid endpoint
- Handles events: delivered, opened, clicked, bounced, spam_report
- Updates EmailNotifications table
- Logs errors and retries
- Validates webhook signature

Story Points: 5
Priority: P1
```

---

## Epic: NOTIF-002 - SMS Notification System

**Epic ID:** NOTIF-002  
**Epic Name:** SMS Notification System  
**Owner:** Backend Engineer  
**Duration:** 2 weeks  
**Story Points:** 21  
**Priority:** P0 (Critical)

### Epic Description
Build an SMS notification system for time-sensitive alerts and reminders using Twilio.

### Business Goals
- SMS delivery rate > 95%
- Send within 10 seconds of trigger event
- Comply with TCPA regulations
- Keep message costs under control

---

### Feature: NOTIF-002-F01 - Twilio Integration

**Feature Description:** Integrate Twilio for SMS delivery.

**Acceptance Criteria:**
- Twilio account configured
- Phone number purchased
- API credentials secured
- Message templates created

#### User Stories

**Story NOTIF-002-F01-S01:** Twilio Account Setup
```
As a DevOps engineer
I want to set up Twilio for SMS delivery
So that we can send text notifications

Acceptance Criteria:
- Create Twilio account (paid tier)
- Purchase phone number (US, SMS-enabled)
- Store Account SID and Auth Token in Azure Key Vault
- Configure messaging service
- Test SMS delivery

Story Points: 5
Priority: P0
```

**Story NOTIF-002-F01-S02:** SMS Service Wrapper
```
As the backend system
I want an SMS service wrapper
So that sending texts is consistent

Acceptance Criteria:
- Service class: SmsService
- Method: SendSmsAsync(toPhoneNumber, message)
- Handles Twilio API calls
- Validates phone number format (E.164)
- Retry logic (2 attempts)
- Error logging
- Returns delivery status

Story Points: 5
Priority: P0
```

---

### Feature: NOTIF-002-F02 - SMS Templates

**Feature Description:** Create concise SMS templates (< 160 chars) for notifications.

**Acceptance Criteria:**
- All messages under 160 characters
- Clear, actionable content
- Include confirmation number
- Link to app/website

#### User Stories

**Story NOTIF-002-F02-S01:** Reservation Confirmation SMS
```
As a diner with SMS enabled
I want to receive a text confirmation
So that I have immediate proof on my phone

Acceptance Criteria:
- Message: "EateryBook: Reservation confirmed at [Restaurant] 
  on [Date] at [Time] for [Party Size]. Confirmation: [Code]. 
  View: [ShortLink]"
- Length: < 160 characters
- Sent immediately after booking

Story Points: 3
Priority: P0
```

**Story NOTIF-002-F02-S02:** Reservation Reminder SMS (24 Hours)
```
As a diner
I want an SMS reminder 24 hours before
So that I don't forget

Acceptance Criteria:
- Message: "Reminder: Reservation tomorrow at [Restaurant] 
  at [Time]. Confirmation: [Code]. Modify: [ShortLink]"
- Sent exactly 24 hours before

Story Points: 3
Priority: P0
```

**Story NOTIF-002-F02-S03:** Reservation Reminder SMS (2 Hours)
```
As a diner
I want an SMS reminder 2 hours before
So that I leave on time

Acceptance Criteria:
- Message: "Reminder: Reservation today at [Restaurant] 
  at [Time]. Address: [Short Address]. Directions: [ShortLink]"
- Sent exactly 2 hours before

Story Points: 3
Priority: P0
```

**Story NOTIF-002-F02-S04:** Cancellation Confirmation SMS
```
As a diner
I want an SMS confirmation after cancelling
So that I know it was successful

Acceptance Criteria:
- Message: "EateryBook: Reservation at [Restaurant] on [Date] 
  cancelled. Confirmation: [Code]."
- Sent immediately after cancellation

Story Points: 2
Priority: P0
```

---

## Epic: NOTIF-003 - Notification Scheduling & Queue

**Epic ID:** NOTIF-003  
**Epic Name:** Notification Scheduling & Queue  
**Owner:** Backend Engineer  
**Duration:** 2 weeks  
**Story Points:** 21  
**Priority:** P0 (Critical)

### Epic Description
Build a notification scheduling system that queues notifications for future delivery (reminders) and handles failed deliveries with retries.

### Business Goals
- 100% delivery of scheduled notifications (on time)
- Automatic retry for failed notifications
- Scalable to 100,000+ notifications per day

---

### Feature: NOTIF-003-F01 - Notification Queue

**Feature Description:** Use Azure Service Bus for queueing notifications.

**Acceptance Criteria:**
- Queue for immediate notifications
- Queue for scheduled notifications
- Dead letter queue for failures
- Worker service processes queue

#### User Stories

**Story NOTIF-003-F01-S01:** Azure Service Bus Setup
```
As a DevOps engineer
I want to set up message queues
So that notifications can be processed asynchronously

Acceptance Criteria:
- Create Service Bus namespace
- Create queues: notifications-immediate, notifications-scheduled
- Configure dead letter queue (max delivery count: 3)
- Set up connection string in Azure Key Vault
- Monitor queue metrics (Azure Monitor)

Story Points: 5
Priority: P0
```

**Story NOTIF-003-F01-S02:** Notification Queue Producer
```
As the reservation system
I want to queue notifications for delivery
So that they're processed reliably

Acceptance Criteria:
- When reservation created: publish to notifications-immediate queue
- Message contains: notificationType, userId, reservationId, metadata
- When reservation needs reminder: publish to notifications-scheduled queue
- Set message scheduled time (24 hours or 2 hours before)
- Confirm message queued successfully

Story Points: 5
Priority: P0
```

**Story NOTIF-003-F01-S03:** Notification Worker Service
```
As the notification system
I want a worker service to process the queue
So that notifications are sent

Acceptance Criteria:
- Background service listens to both queues
- Processes messages from notifications-immediate immediately
- Processes messages from notifications-scheduled at scheduled time
- Determines notification channel (email and/or SMS)
- Calls EmailService or SmsService to send
- Marks message complete after successful delivery
- Moves to dead letter queue after 3 failures

Story Points: 8
Priority: P0
```

---

### Feature: NOTIF-003-F02 - Scheduled Reminders

**Feature Description:** Automatically schedule reminder notifications when reservations are created.

**Acceptance Criteria:**
- Schedule 24-hour reminder
- Schedule 2-hour reminder
- Cancel reminders if reservation cancelled/modified
- Handle timezone conversions

#### User Stories

**Story NOTIF-003-F02-S01:** Schedule Reminders on Booking
```
As the reservation system
I want to automatically schedule reminders
So that diners don't forget their reservations

Acceptance Criteria:
- When reservation created:
  * Schedule 24-hour reminder (reservationDateTime - 24 hours)
  * Schedule 2-hour reminder (reservationDateTime - 2 hours)
- Both messages queued to notifications-scheduled
- Store scheduled message IDs with reservation
- Handle timezone (use restaurant's timezone)

Story Points: 8
Priority: P0
```

**Story NOTIF-003-F02-S02:** Cancel Scheduled Reminders
```
As the system
I want to cancel reminders if reservation changes
So that users don't receive outdated notifications

Acceptance Criteria:
- When reservation cancelled: delete both scheduled messages
- When reservation modified: cancel old messages, schedule new ones
- Use Service Bus message ID to cancel
- Log cancellation for audit

Story Points: 5
Priority: P0
```

---

### Feature: NOTIF-003-F03 - Retry Logic & Error Handling

**Feature Description:** Automatic retry for failed notifications with exponential backoff.

**Acceptance Criteria:**
- Retry up to 3 times
- Exponential backoff (1 min, 5 min, 15 min)
- Move to dead letter queue after max retries
- Alert on high failure rate

#### User Stories

**Story NOTIF-003-F03-S01:** Notification Retry Logic
```
As the notification system
I want to retry failed notifications
So that delivery is reliable

Acceptance Criteria:
- If email/SMS send fails: don't mark message complete
- Service Bus redelivers message after delay
- Attempt 1: immediate, Attempt 2: +1 min, Attempt 3: +5 min
- After 3 failures: move to dead letter queue
- Log all retry attempts

Story Points: 5
Priority: P0
```

**Story NOTIF-003-F03-S02:** Dead Letter Queue Monitoring
```
As the operations team
I want to be alerted of dead letter messages
So that we can investigate failures

Acceptance Criteria:
- Daily report: messages in dead letter queue
- Alert if dead letter count > 10
- Dashboard showing failure reasons
- Manual retry capability for dead letters

Story Points: 3
Priority: P1
```

---

## Epic: NOTIF-004 - Notification Preferences Management

**Epic ID:** NOTIF-004  
**Epic Name:** Notification Preferences Management  
**Owner:** Backend Engineer + Frontend Engineer  
**Duration:** 1 week  
**Story Points:** 13  
**Priority:** P1 (High)

### Epic Description
Allow users to control which notifications they receive and through which channels (email, SMS, or both).

### Business Goals
- Comply with communication regulations (CAN-SPAM, TCPA)
- Reduce unsubscribes by giving users control
- Respect user preferences for all notifications

---

### Feature: NOTIF-004-F01 - Notification Preferences CRUD

**Feature Description:** Backend API and database for managing notification preferences.

**Acceptance Criteria:**
- Store preferences per user
- Default: all notifications enabled
- Cannot disable critical notifications (reservation confirmations)

#### User Stories

**Story NOTIF-004-F01-S01:** Notification Preferences Schema
```
As the system
I want to store user notification preferences
So that we respect their choices

Acceptance Criteria:
- NotificationPreferences table
- Columns: userId, emailEnabled, smsEnabled, 
  reminderEmailEnabled, reminderSmsEnabled, marketingEmailEnabled
- Defaults: all enabled except marketing
- Constraint: emailEnabled OR smsEnabled must be true (can't disable both)

Story Points: 3
Priority: P1
```

**Story NOTIF-004-F01-S02:** Get/Update Preferences API
```
As a user
I want to manage my notification preferences
So that I control what I receive

Acceptance Criteria:
- GET /api/users/me/notification-preferences
- PUT /api/users/me/notification-preferences
- Update preferences: { emailEnabled, smsEnabled, etc. }
- Validate: confirmations always enabled
- Return updated preferences

Story Points: 5
Priority: P1
```

---

### Feature: NOTIF-004-F02 - Preferences UI

**Feature Description:** User interface for managing notification settings.

**Acceptance Criteria:**
- Settings page with toggle switches
- Clear descriptions for each preference
- Save changes immediately
- Visual confirmation of saved preferences

#### User Stories

**Story NOTIF-004-F02-S01:** Notification Settings Page
```
As a user
I want to see my notification settings
So that I can control what I receive

Acceptance Criteria:
- Page in account settings: "Notifications"
- Sections: Email Notifications, SMS Notifications
- Toggle switches for:
  * Reservation confirmations (disabled/always on)
  * Reservation reminders
  * Marketing emails (Phase 2)
- "Save Changes" button
- Success message on save

Story Points: 5
Priority: P1
```

---

### Feature: NOTIF-004-F03 - Unsubscribe Handling

**Feature Description:** One-click unsubscribe links in emails.

**Acceptance Criteria:**
- Unsubscribe link in every marketing email
- One-click unsubscribe (no login required)
- Confirmation page
- Re-subscribe option

#### User Stories

**Story NOTIF-004-F03-S01:** Email Unsubscribe Link
```
As a user
I want to unsubscribe from emails easily
So that I stop receiving unwanted messages

Acceptance Criteria:
- Unsubscribe link in email footer
- Link format: /unsubscribe?token=[encryptedUserId]
- Clicking link opens unsubscribe page
- One-click "Unsubscribe" button
- Sets emailEnabled = false for marketing
- Confirmation: "You've been unsubscribed"
- Link to re-subscribe

Story Points: 5
Priority: P2
```

---

## Phase Summary

### Notifications Domain Totals

| Epic | Features | Stories | Story Points | Duration |
|------|----------|---------|--------------|----------|
| NOTIF-001: Email Notification System | 6 | 13 | 34 | 3 weeks |
| NOTIF-002: SMS Notification System | 4 | 8 | 21 | 2 weeks |
| NOTIF-003: Notification Scheduling & Queue | 4 | 7 | 21 | 2 weeks |
| NOTIF-004: Notification Preferences Management | 4 | 4 | 13 | 1 week |
| **TOTAL** | **18** | **32** | **89** | **8 weeks** |

### Feature Summary

| Feature ID | Feature Name | Stories | Points | Priority |
|------------|--------------|---------|--------|----------|
| NOTIF-001-F01 | SendGrid Integration | 2 | 10 | P0 |
| NOTIF-001-F02 | Email Templates | 6 | 22 | P0 |
| NOTIF-001-F03 | Email Delivery Tracking | 2 | 10 | P1 |
| NOTIF-002-F01 | Twilio Integration | 2 | 10 | P0 |
| NOTIF-002-F02 | SMS Templates | 4 | 11 | P0 |
| NOTIF-003-F01 | Notification Queue | 3 | 18 | P0 |
| NOTIF-003-F02 | Scheduled Reminders | 2 | 13 | P0 |
| NOTIF-003-F03 | Retry Logic & Error Handling | 2 | 8 | P0 |
| NOTIF-004-F01 | Notification Preferences CRUD | 2 | 8 | P1 |
| NOTIF-004-F02 | Preferences UI | 1 | 5 | P1 |
| NOTIF-004-F03 | Unsubscribe Handling | 1 | 5 | P2 |

### Priority Breakdown

| Priority | Story Count | Story Points |
|----------|-------------|--------------|
| P0 (Critical) | 25 | 73 |
| P1 (High) | 6 | 13 |
| P2 (Medium) | 1 | 5 |
| **TOTAL** | **32** | **89** |

---

## Testing Requirements

### Unit Testing
- Email template rendering
- SMS message formatting
- Queue message serialization
- Retry logic
- Target: 85%+ code coverage

### Integration Testing
- End-to-end email delivery
- End-to-end SMS delivery
- Queue processing
- Scheduled message delivery
- Webhook handling

### Deliverability Testing
- Email spam score checking
- Inbox placement testing
- SMS delivery confirmation
- Unsubscribe link functionality

### Performance Testing
- Queue throughput (1000 messages/minute)
- Email sending: < 30 seconds per message
- SMS sending: < 10 seconds per message
- Scheduled message accuracy (± 1 minute)

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-08 | Product Team | Initial notifications breakdown |

**Review Schedule:** Sprint planning (every 2 weeks)  
**Approval Required:** Product Owner, Compliance Team

---

**End of Notifications Domain Document**
