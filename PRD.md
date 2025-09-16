# Product Requirements Document - RollCall

## Executive Summary
RollCall is a multi-tenant attendance tracking system designed for high school clubs and organizations. It provides a simple, QR-code-based check-in system that allows club organizers to track member attendance effortlessly while engaging students through gamification features.

## Problem Statement
High school clubs lack a standardized way to track attendance. Current methods are often paper-based, unreliable, and don't provide insights into member engagement patterns. This makes it difficult to:
- Track consistent attendance
- Identify engaged members
- Generate reports for administration
- Reward regular participation

## Solution Overview
RollCall provides a digital attendance system with:
- QR code-based check-in for quick, contactless attendance
- Multi-tenant architecture supporting multiple schools/organizations
- Role-based access control
- Gamification to encourage participation
- Comprehensive reporting capabilities

## User Personas

### 1. Super Administrator
- **Role**: System administrator managing multiple schools/organizations
- **Needs**: Manage tenants, configure domains, monitor system usage, approve organization requests
- **Access**: Full system access across all tenants
- **Key Responsibilities**:
  - Review and approve organization setup requests
  - Configure approved email domains per organization
  - Monitor multi-tenant system health

### 2. Club Organizer
- **Role**: Club leader/teacher managing a specific club
- **Needs**: Create club, generate check-in codes, view reports, manage assistants
- **Access**: Full access to their club(s)

### 3. Assistant
- **Role**: Helper supporting club organizer
- **Needs**: Generate check-in codes, help with attendance, edit missed check-ins
- **Access**: Check-in management and limited editing

### 4. Viewer
- **Role**: Administrator or parent wanting to view reports
- **Needs**: View attendance reports and statistics
- **Access**: Read-only access to reports

### 5. Member
- **Role**: Student attending club meetings
- **Needs**: Quick check-in, view badges/achievements, track attendance
- **Access**: Personal attendance history and achievements

## Core Features

### Phase 1: MVP

#### Authentication & Authorization
- Managed authentication via Clerk
- Domain-based auto-approval:
  - Users with organization's approved domains join automatically
  - External email addresses require manual approval
  - Reduces onboarding friction and administration overhead
- Multiple login options:
  - Email/Password
  - Google OAuth (for Google Workspace schools)
  - Microsoft OAuth (for Office 365 schools)
  - Magic links (passwordless)
- Secure session management (handled by Clerk)
- Role-based permissions (Super Admin, Organizer, Assistant, Viewer, Member)

#### Organization Management
- Multi-tenant architecture
- Organization creation (Super Admin only)
- Organization request feature for self-service setup
- Domain-based auto-approval system:
  - Organizations provide list of approved email domains
  - Users with approved domains auto-join upon registration
  - Manual approval for users with external domains
  - Similar to Slack/enterprise workspace model
- Organization profile (name, logo, approved domains)
- Custom URL slugs for organizations
- Club creation and management
- Club profiles (name, description, logo)
- Custom URL slugs for clubs

#### Attendance System
- QR code generation with smart expiration:
  - 2-minute total validity window
  - Auto-refresh every minute with 1-minute overlap
  - Prevents failed scans during transition
  - In-person only (prevents remote check-ins)
- Mobile-friendly check-in interface
- Manual check-in override for forgotten scans
- Attendance history tracking

#### Meeting Schedule Management
- **For Organizers/Assistants**:
  - Create meeting schedule in advance
  - Set meeting dates (required field)
  - Mark meetings as required/optional:
    - Required meetings (default) - count toward perfect attendance
    - Optional meetings - bonus sessions, don't affect attendance badges
  - Add optional meeting descriptions/topics
  - Bulk schedule creation (e.g., every Tuesday for the semester)
  - Edit/cancel scheduled meetings
  - Mark meetings as completed when check-in opens
- **For Members**:
  - View upcoming scheduled meetings
  - See meeting type (required/optional) clearly indicated
  - See meeting topics/descriptions when provided
  - No remote check-in capability (must scan QR in person)
- **Schedule Integration**:
  - Basic scheduling only (not a full calendar system)
  - Designed to complement existing school communication tools
  - Used for attendance tracking and badge calculations
  - Only required meetings count for "Perfect Attendance" badges
  - Tracks planned vs actual meetings for metrics

#### User Management
- Role assignment within clubs
- Member enrollment
- Profile management

#### User Profiles
- All users (not just members) can create and edit profiles
- **Core Profile Fields**:
  - Student ID (optional, school-specific identifier)
  - Display Name (overrides OAuth name for display purposes)
  - Avatar selection (from pre-approved set or generated initials)
  - Grade level (9-12, optional)
  - Bio/Description (limited to 200 characters, monitored for inappropriate content)
  - Pronouns (optional)
- **Privacy-First Design**:
  - OAuth data stored separately from display data
  - No fields for sensitive personal information (address, phone, social media)
  - No free-form contact information fields
  - Profile visibility settings (public to club, private)
- **Avatar Options**:
  - Generated from initials
  - Selection from curated icon library
  - No custom image uploads (privacy/moderation concerns)

#### Onboarding & Registration Flow
- **Organization Setup**:
  - Organizations request setup through public form
  - Provide organization name, admin contact, and approved email domains
  - Super Admin reviews and approves request
  - Organization admin receives setup link
- **User Registration**:
  - Users sign up with email address
  - System checks email domain against organization's approved list
  - Approved domains: Automatic access to organization
  - External domains: Placed in approval queue for organization admin
  - First user with approved domain can become club organizer
- **Benefits**:
  - Zero-friction onboarding for approved domains
  - Similar to Slack, Microsoft Teams, Google Workspace model
  - Reduces administrative burden
  - Maintains security through domain control

#### URL Management & Navigation
- **Friendly URLs with Slugs**:
  - Organizations: `rollcall.app/org/lincoln-high`
  - Clubs: `rollcall.app/org/lincoln-high/club/robotics`
  - Check-in: `rollcall.app/org/lincoln-high/club/robotics/checkin`
- **Slug Creation Process**:
  - Auto-suggestion based on name
  - Real-time availability checking
  - User customization allowed
  - Validation rules (lowercase, alphanumeric, hyphens)
  - One-time claim (changes require approval)
- **Benefits**:
  - Easy to share and remember
  - Professional appearance
  - SEO-friendly
  - Simplified QR code URLs

### Phase 2: Enhanced Features

#### Reporting & Analytics
- Attendance reports (daily, weekly, monthly)
- Member engagement metrics
- Export capabilities (CSV, PDF)
- Dashboard visualizations

#### Gamification System
- Achievement badges:
  - "Perfect Attendance" - No missed required meetings in a month
  - "Early Bird" - Consistently checks in within first 5 minutes
  - "Club Regular" - Attends 90% of required meetings
  - "Streak Master" - Consecutive attendance streaks (required meetings)
  - "Semester Star" - Perfect semester attendance (all required meetings)
  - "Year Champion" - Outstanding yearly participation
  - "Bonus Enthusiast" - Attends optional meetings regularly
- Leaderboards (opt-in)
- Points system (bonus points for optional meetings)
- Custom badges per club

#### Communication Features
- Announcement system
- Meeting reminders
- Badge notifications

### Phase 3: Advanced Features

#### Advanced Analytics
- Predictive attendance modeling
- Engagement trend analysis
- Retention insights

#### Integration Capabilities
- School information systems
- Calendar integrations
- Parent notification systems

#### Enhanced Gamification
- Club-vs-club competitions
- Seasonal challenges
- Reward redemption system

## Technical Requirements

### Performance
- QR code generation < 100ms
- Check-in confirmation < 500ms
- Support 1000+ concurrent users per school
- 99.9% uptime during school hours

### Security
- HTTPS only
- Encrypted sensitive data
- GDPR/FERPA compliance
- Rate limiting on API endpoints
- Secure QR code generation (signed tokens)

### Data Protection & Student Privacy
- **FERPA Compliance**:
  - Educational records protection
  - Parent access rights for students under 18
  - Opt-out options for directory information
  - Audit trails for data access
- **Data Minimization**:
  - Collect only necessary information
  - No social security numbers or unnecessary identifiers
  - Student ID is optional and school-controlled
  - No location tracking beyond check-in events
- **Content Moderation**:
  - Automated filtering for inappropriate content in profiles
  - Flag system for concerning content
  - Admin review queue for flagged items
- **Data Segregation**:
  - Authentication data separate from profile data
  - OAuth tokens encrypted at rest
  - Profile changes logged for audit purposes

### Scalability
- Horizontal scaling capability
- Database sharding by tenant
- CDN for static assets
- Efficient caching strategy

### Accessibility
- WCAG 2.1 AA compliance
- Mobile-first responsive design
- Offline capability for check-in queue
- Multiple language support (future)

## Data Model Overview

### Core Entities
- **Organizations**: Top-level tenants (schools) with unique slugs
- **Clubs**: Groups within organizations with org-scoped slugs
- **Users**: All system users with authentication data (managed by Clerk)
- **UserProfiles**: User-editable profile information (separate from auth data)
- **Memberships**: User-club relationships with roles
- **Schedules**: Planned meeting dates with required/optional flag and descriptions
- **Sessions**: Active check-in sessions with QR codes (linked to schedules)
- **Attendances**: Individual check-in records
- **Badges**: Achievement definitions
- **UserBadges**: Earned badges per user

## Success Metrics

### Primary KPIs
- Daily active clubs
- Check-in success rate
- Average check-in time
- Member retention rate

### Secondary KPIs
- Badge engagement rate
- Report generation frequency
- System uptime
- User satisfaction scores

## Constraints & Assumptions

### Constraints
- Must work on school networks (often restricted)
- Cannot store certain student data (FERPA compliance)
- Must support older mobile devices
- Limited budget for initial deployment
- **Privacy & Legal Compliance**:
  - FERPA compliance for educational records
  - Minimal data collection principle
  - Age-appropriate features (high school students 14-18)
  - No collection of unnecessary personal information
  - Parental consent may be required for students under 18 (school policy dependent)
  - Data retention policies aligned with school requirements

### Assumptions
- Schools have WiFi available in meeting spaces
- Students have access to smartphones or tablets
- Clubs meet regularly (at least weekly)
- School administration supports digital attendance

## MVP Scope

### In Scope
- Multi-tenant setup with domain validation
- Organization request and approval workflow
- Domain-based auto-approval for registration
- Clerk authentication integration
- Custom URL slugs for organizations and clubs
- Basic club management
- QR-based check-in system (in-person only)
- Meeting schedule management
- Role management (Organizer, Assistant, Viewer, Member)
- User profiles with privacy-safe fields
- Simple attendance reports
- Basic badge system (3-5 badges)
- Student ID field (optional)
- Content moderation for profile text

### Out of Scope (for MVP)
- Advanced analytics
- Third-party integrations
- Offline mode
- Multiple language support
- Payment processing
- Complex gamification features

## Timeline

### Month 1: Foundation
- Database schema and migrations
- Authentication system
- Multi-tenant architecture
- Basic UI framework

### Month 2: Core Features
- Club management
- QR code generation and check-in
- Role management
- Member enrollment

### Month 3: Polish & Launch
- Reporting system
- Basic gamification
- Testing and bug fixes
- Documentation
- Pilot deployment

## Risk Analysis

### Technical Risks
- **QR code reliability**: Mitigate with manual override option
- **Scale limitations**: Design for horizontal scaling from start
- **Network dependencies**: Implement retry logic and offline queue

### Business Risks
- **Adoption resistance**: Provide training and highlight benefits
- **Privacy concerns**: Clear data policies and minimal data collection
- **Competition**: Focus on simplicity and school-specific features

## Future Considerations
- API for third-party integrations
- White-label options
- Advanced analytics dashboard
- Parent portal
- Automated compliance reporting
- Mobile native apps
