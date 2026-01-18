# Product Requirements Document (PRD) - Foxite

## 1. Product Overview

### 1.1 Product Name and Version
Foxite MVP (Minimum Viable Product)

### 1.2 Document Information
- Last Updated: January 2026
- Status: Planning Complete
- Version: 1.0

### 1.3 Product Description
Foxite is a web application designed for ASG (Airsoft) players to manage their replica arsenal, track modifications, and monitor spending on upgrades. The application provides a centralized platform for organizing equipment information that players currently scatter across spreadsheets, phone notes, and photo galleries.

### 1.4 Target Users
- Primary validation group: The developer (active ASG shooter) and their team of several ASG players
- Purpose: Validate if the tool provides real value
- Geographic focus: Poland (with English language support for international expansion potential)

### 1.5 Technology Stack
- Frontend: Astro
- Backend and Database: Supabase
- Storage: Supabase Storage
- Languages: Polish and English (i18n from day 1)

---

## 2. User Problem

### 2.1 Problem Statement
ASG players in Poland lack a dedicated tool for managing their replica arsenal and tracking modifications. Currently, players juggle between multiple disconnected solutions:
- Excel spreadsheets for tracking equipment
- Phone notes for quick reminders
- Photo galleries for visual documentation
- Memory for modification history and compatibility information

This fragmented approach creates several pain points:
- Time wasted searching for information across multiple sources
- Difficulty tracking total investment in replicas and modifications
- No centralized record of modification history
- Inability to quickly assess which parts have been installed
- Loss of purchase information (receipts, dates, costs)
- No way to track replica usage and wear (rounds fired)

### 2.2 Proposed Solution
Foxite provides a single, unified platform where ASG players can:
- Catalog their entire replica arsenal with photos and specifications
- Log all modifications with costs and installation dates
- Track rounds fired to monitor replica usage
- View total investment breakdown (replica cost versus modification costs)
- Mark replicas as available or unavailable with reasons
- Access their arsenal data from any device through a web browser

### 2.3 Key Value Propositions
1. Centralized arsenal management eliminates data fragmentation
2. Cost tracking provides clear visibility into total investment
3. Round counter helps monitor replica usage and maintenance needs
4. Modification history creates a complete record of upgrades
5. Availability status tracking helps organize equipment for game days
6. Complete change history provides full audit trail of replica evolution

---

## 3. Functional Requirements

### 3.1 Authentication and Profile

#### 3.1.1 User Registration
- Email and password-based registration

#### 3.1.2 User Login
- Email and password authentication

#### 3.1.3 User Profile
- Nickname (display name)
- City (free text field)
- Preferred language selection (Polish or English)
- All profiles are private only (no public sharing in MVP)

### 3.2 Replica Management

#### 3.2.1 Replica Data Fields
| Field | Required | Type | Description |
|-------|----------|------|-------------|
| Name/Model | No | Free text with auto-suggest | Replica name or model designation |
| Producer | No | Free text with auto-suggest | Manufacturer name |
| Purchase price | No | Decimal (PLN) | Original purchase cost |
| Purchase date | No | Date | Date of acquisition |
| Photos | No | Image files | Up to 5 photos per replica |
| Status | No | Enum | Available or Unavailable |
| Unavailability reason | No | Free text | Reason when status is Unavailable |
| Round counter | No | Integer | Total rounds fired (default 0) |
| Rate of Fire (ROF) | No | Integer | RPS - Rounds per second |
| Energy (Joules) | No | Decimal | Muzzle energy measurement |
| BBs weights (g) | No | decimal | Weight of the used BBs

#### 3.2.2 Replica Operations
- Create new replica with any combination of fields
- Read/view replica details including modification history
- Update any replica field without restrictions
- Soft-delete replica (sets deleted_on and deleted_by flags)
- List all user replicas (without soft-deleted)
- View cost summary (purchase price and total modifications cost separately)

#### 3.2.3 Image Handling
- Maximum 3 photos per replica
- Maximum file size: 10MB per image
- Client-side compression before upload required

### 3.3 Modification Management

#### 3.3.1 Modification Data Fields
| Field | Required | Type | Description |
|-------|----------|------|-------------|
| Part name | Yes | Free text | Name of the modification/part |
| Category | Yes | Dropdown | Selection from predefined list |
| Cost | No | Decimal (PLN) | Price of the modification |
| Installation date | No | Date | Date when installed |
| Note | No | Textarea | Additional notes or comments |

#### 3.3.2 Predefined Categories
Approximately 10-15 categories to be defined at implementation, expected to include:
- Hopup
- Inner Barrel
- Motor
- MOSFET
- Spring
- Gearbox components
- Stock
- Grips
- Optics
- Flashlight/laser
- Suppressor
- Magazine
- External accessories
- HP Engine
- Sights
- Other

#### 3.3.3 Modification Operations
- Create modification (always linked to a specific replica)
- Read modification details
- Update modification fields
- Soft-delete modification
- List modifications for a replica (sorted by date, newest first)
- Every action on replica modifications should create replica history record

### 3.4 Round Counter

#### 3.4.1 Counter Functionality
- Numeric field per replica tracking total rounds fired
- Manual input available for direct value entry
- Quick-add buttons for common increments: +10, +100, +1000, +2000

#### 3.4.2 Display Requirements
- Prominently displayed on replica detail view
- Quick-add buttons easily accessible
- Current count clearly visible

### 3.5 Cost Tracking

#### 3.5.1 Cost Display
On replica detail view, show separately:
- Replica purchase price: X PLN
- Total modifications cost: Y PLN (sum of all modification costs)

#### 3.5.2 Cost Calculation
- Total modifications cost = Sum of all non-deleted modification costs for that replica
- No combined total displayed (separate values only)

### 3.6 Internationalization (i18n)

#### 3.6.1 Supported Languages
- Polish (primary)
- English (secondary)
  - currency sign changes to $ instead of PLN

#### 3.6.2 Language Features
- User can switch between languages
- All UI text, labels, error messages, and notifications translated
- Language preference stored in user profile
- Language switching UX - header toggle 
- Default language detection (browser-based)

### 3.7 Data Security

#### 3.7.1 Row Level Security (RLS)
- Mandatory implementation from day 1
- Users can only access their own data
- No cross-user data visibility

#### 3.7.2 Soft Delete Pattern
- All entities use soft-delete mechanism
- deleted_on: timestamp when deleted
- deleted_by: user ID who performed deletion
- Soft-deleted records excluded from normal queries

### 3.8 Deletion Confirmation
- Confirmation modal required for ALL deletion operations
- Clear indication of what will be deleted
- Cancel and Confirm actions available

### 3.9 Power Conversion Calculator

#### 3.9.1 Purpose
ASG players measure replica power in different units depending on context. Polish regulations and many players use Joules, while manufacturers and chronographs often display FPS. The calculator allows quick conversion between these units using the standard 0.2g BB as reference.

#### 3.9.2 Conversion Formula
The conversion is based on the kinetic energy formula: E = ½mv²

To convert from Joules (measured with any BB weight) to equivalent FPS (standardized to 0.2g BB):
- FPS = √(2 × Joules / 0.0002) × 3.28084

Example: A replica shooting 1.9J with 0.36g BBs equals 453 FPS (0.2g equivalent), because 0.2g BB at 453 FPS produces 1.9J of energy.

#### 3.9.3 Functionality
- Button/toggle on replica detail view to switch power display between Joules and FPS
- When replica has Energy (Joules) value entered, user can click to see equivalent FPS (0.2g)
- Conversion is calculated on-the-fly, not stored separately
- Display clearly indicates that FPS value is "0.2g equivalent"
- Works regardless of what BB weight was used for the original measurement

#### 3.9.4 Display Requirements
- Power conversion button/toggle is visible near the Energy (Joules) field
- Clear labeling: "X J" or "X FPS (0.2g eq.)"
- If Energy field is empty, conversion is not available

### 3.10 History Tracking

#### 3.10.1 Purpose
Track complete audit trail of all changes made to replicas and their modifications throughout their lifetime. This enables users to see how their replica evolved over time and provides accountability for all edits.

#### 3.10.2 Tracked Events
History records are created for:
- Replica creation
- Replica field updates (any field change)
- Replica soft-deletion
- Modification creation
- Modification field updates
- Modification soft-deletion
- Round counter updates

#### 3.10.3 History Record Data
Each history record stores:
| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Unique identifier for history record |
| replica_id | UUID | Reference to the replica |
| modification_id | UUID, nullable | Reference to modification (if modification-related event) |
| event_type | Enum | Type of event (create, update, delete) |
| entity_type | Enum | Type of entity (replica, modification) |
| snapshot | JSON | Complete snapshot of entity state at time of change |
| changed_fields | JSON, nullable | List of fields that changed (for updates) |
| previous_values | JSON, nullable | Previous values of changed fields (for updates) |
| created_at | Timestamp | When the change occurred |
| created_by | UUID | User who made the change |

#### 3.10.4 Snapshot Content
- For replicas: All replica fields at the moment of change
- For modifications: All modification fields at the moment of change
- Snapshots are immutable once created

#### 3.10.5 History Display
- History timeline accessible from replica detail view
- Chronological list of all events (newest first)
- Each entry shows: date/time, event type, summary of changes
- Expandable entries to see full snapshot details
- Filter options: All events, Replica only, Modifications only

#### 3.10.6 Data Retention
- History records are never deleted (even when replica is soft-deleted)
- History provides full audit trail for the entire lifetime of the replica

---

## 4. Product Boundaries

### 4.1 In Scope for MVP

#### 4.1.1 Core Features
- User registration and authentication (email/password)
- Email verification
- Basic user profile (nickname, city, language preference)
- Replica CRUD operations with all specified fields
- Modification CRUD operations with predefined categories
- Round counter with quick-add buttons
- Cost tracking (replica price and modification costs separately)
- Image upload with client-side compression
- Soft-delete pattern across all entities
- Row Level Security
- Polish and English language support
- Power conversion calculator (Joules to FPS 0.2g equivalent)
- Complete history tracking for replicas and modifications

#### 4.1.2 Technical Requirements
- Web application (desktop and mobile browsers)
- Supabase backend with PostgreSQL
- Supabase Storage for images
- Astro frontend framework

### 4.2 Out of Scope for MVP

#### 4.2.1 AI Features
- OCR receipt scanning
- AI auto-categorization of parts
- Replica recognition from photos
- Chatbot assistance
- Personalized recommendations

#### 4.2.2 Mobile and PWA
- Native mobile applications (Android/iOS)
- Progressive Web App features
- Push notifications
- Native camera API integration

#### 4.2.3 Social Features
- Public profiles and profile sharing
- User discovery and browsing
- Comments and ratings
- Chat and messaging
- Follow/follower system
- Gamification (achievements, rankings, levels)
- Setup comparisons between users

#### 4.2.4 Team Features
- Team/squad management
- Game organization
- Team chat
- Role management

#### 4.2.5 Events and Locations
- Field maps
- Event calendar
- Event registration
- Field reviews and ratings

#### 4.2.6 Commerce Features
- Marketplace/sales listings
- Service provider catalog
- Shop catalog
- Reservation systems
- Payment processing
- Private messaging for transactions

#### 4.2.7 Advanced Arsenal Features
- Parts catalog with manufacturer APIs
- Technical specifications database
- Parts compatibility information
- Automatic upgrade suggestions

#### 4.2.8 Advanced Tracking Features
- Automatic parts EOL calculation based on usage
- Maintenance prediction
- Round counter history and charts
- Chronograph Bluetooth integration
- GPS game session logging

#### 4.2.9 Additional Technical Features
- Google OAuth login
- Data export (PDF/Excel)
- External shop integrations
- Social media sharing
- Advanced search and filters
- Spending charts and statistics
- Custom tags and categories
- Thumbnail generation
- Lazy loading for images
- SEO optimization

### 4.3 Unresolved Issues for Implementation

| Issue | Status |
|-------|--------|
| Predefined category list for modifications | TBD at implementation |
| Error handling and validation messages | Unresolved |
| Onboarding flow for first-time users | Unresolved |
| Session management (duration, remember me, logout) | Unresolved |
| Language switching UX location | Unresolved |
| Default language detection method | Unresolved |
| ROF and Joules units/format display | Unresolved |
| Photo ordering mechanism | Unresolved |
| Auto-suggest behavior parameters | Unresolved |
| Form validation rules (max lengths, min/max values) | Unresolved |

---

## 5. User Stories

### 5.1 Authentication and Profile Management

#### US-001: User Registration
Title: New User Registration
Description: As a new user, I want to register an account with my email and password so that I can start using Foxite to manage my ASG arsenal.

Acceptance Criteria:
1. Registration form displays fields for email and password
2. Email field validates proper email format
3. Password field has defined minimum requirements (length, complexity - TBD)
4. System prevents registration with already registered email address
5. Upon successful submission, user receives verification email
6. User sees confirmation message indicating verification email was sent
7. Registration data is stored securely in the database

#### US-003: User Login
Title: User Login with Email and Password
Description: As a registered user, I want to log in with my email and password so that I can access my replica arsenal and modifications.

Acceptance Criteria:
1. Login form displays email and password fields
2. Valid credentials grant access to the application
3. Invalid credentials display appropriate error message without revealing which field is incorrect
4. Failed login attempts are handled securely (rate limiting - TBD)
5. Successful login redirects user to main dashboard/replica list
6. Unverified users see message to verify email before full access

#### US-004: User Logout
Title: User Logout
Description: As a logged-in user, I want to log out of the application so that I can secure my account when using shared devices.

Acceptance Criteria:
1. Logout option is accessible from the application interface
2. Clicking logout terminates the current session
3. User is redirected to login page after logout
4. Protected pages are no longer accessible without logging in again
5. Session data is properly cleared

#### US-005: View and Edit Profile
Title: View and Edit User Profile
Description: As a logged-in user, I want to view and edit my profile information so that I can keep my nickname and city up to date.

Acceptance Criteria:
1. Profile page displays current nickname, city, and preferred language
2. Edit mode allows changing nickname field
3. Edit mode allows changing city field (free text)
4. Edit mode allows changing preferred language (Polish/English)
5. Save action persists changes to database
6. Cancel action discards unsaved changes
7. Validation errors display appropriate messages
8. Success message confirms profile update

#### US-006: Change Language Preference
Title: Switch Application Language
Description: As a user, I want to switch the application language between Polish and English so that I can use the app in my preferred language.

Acceptance Criteria:
1. Language selection is accessible (location TBD - settings or header)
2. Available options are Polish and English
3. Selecting a language immediately updates all UI text
4. Language preference is saved to user profile
5. Language preference persists across sessions
6. All labels, buttons, messages, and notifications display in selected language

#### US-007: Password Reset Request
Title: Request Password Reset
Description: As a user who forgot my password, I want to request a password reset email so that I can regain access to my account.

Acceptance Criteria:
1. "Forgot password" link is accessible from login page
2. Password reset form accepts email address
3. Valid email addresses receive password reset link
4. Invalid/unregistered emails do not reveal whether account exists (security)
5. User sees confirmation message regardless of email existence
6. Reset link is time-limited for security

#### US-008: Password Reset Completion
Title: Complete Password Reset
Description: As a user with a password reset link, I want to set a new password so that I can access my account again.

Acceptance Criteria:
1. Reset link opens password reset form
2. Form requires new password and confirmation
3. Password requirements are clearly displayed
4. Matching passwords that meet requirements allow reset
5. Mismatched passwords display error message
6. Expired links display appropriate error with option to request new link
7. Successful reset redirects to login with success message
8. Old password no longer works after reset

### 5.2 Replica Management

#### US-009: View Replica List
Title: View All Replicas
Description: As a logged-in user, I want to see a list of all my replicas so that I can browse my arsenal and select one to view or edit.

Acceptance Criteria:
1. Replica list page displays all user's non-deleted replicas
2. Each replica shows key information (name/model, producer, status)
3. Replicas with photos display a thumbnail or indicator
4. Status (Available/Unavailable) is visually distinguishable
5. List is accessible from main navigation
6. Empty state displays message encouraging user to add first replica
7. Clicking a replica navigates to detail view

#### US-010: Add New Replica - Minimal Entry
Title: Add Replica with Minimal Information
Description: As a user, I want to add a new replica with just a name so that I can quickly catalog my arsenal without friction.

Acceptance Criteria:
1. "Add replica" action is accessible from replica list
2. Only name/model field is sufficient to create replica (all other fields optional)
3. Form submits successfully with just name entered
4. New replica appears in replica list after creation
5. Success message confirms replica creation
6. User is redirected to replica detail view or list (TBD)

#### US-011: Add New Replica - Full Entry
Title: Add Replica with Complete Information
Description: As a user, I want to add a replica with all details (producer, price, date, specs, photos) so that I have comprehensive documentation.

Acceptance Criteria:
1. Add replica form includes all defined fields (name, producer, price, date, status, reason, ROF, Joules)
2. Producer field shows auto-suggestions from user's previous entries
3. Name/Model field shows auto-suggestions from user's previous entries
4. Purchase price accepts decimal values in PLN
5. Purchase date accepts date input
6. Status defaults to "Available"
7. Unavailability reason field appears/is relevant only when status is "Unavailable"
8. ROF field accepts numeric input
9. Energy (Joules) field accepts decimal input
10. Photo upload section allows adding up to 5 images
11. All entered data persists correctly upon save

#### US-012: Upload Replica Photos
Title: Upload Photos to Replica
Description: As a user, I want to upload photos of my replica so that I have visual documentation of my equipment.

Acceptance Criteria:
1. Photo upload is available in replica add/edit forms
2. User can select multiple photos (up to 5 total per replica)
3. Files exceeding 2MB are rejected with error message
4. Images are compressed client-side before upload
5. Images exceeding 1920px dimension are resized before upload
6. Upload progress indicator shows status
7. Successfully uploaded photos display as thumbnails
8. User can remove individual photos before or after saving
9. Photos are stored in Supabase Storage
10. Photos persist and display when viewing replica

#### US-013: View Replica Details
Title: View Single Replica Details
Description: As a user, I want to view all details of a specific replica including its modification history and cost summary so that I have complete information in one place.

Acceptance Criteria:
1. Detail view shows all replica fields with their values
2. Photos are displayed (if any)
3. Status and unavailability reason are clearly shown
4. Round counter displays current value with quick-add buttons
5. Cost summary shows replica purchase price
6. Cost summary shows total modifications cost (separate from purchase price)
7. Modification history section lists all modifications (newest first)
8. Edit button is accessible
9. Delete button is accessible
10. Navigation back to replica list is available

#### US-014: Edit Replica Information
Title: Edit Existing Replica
Description: As a user, I want to edit any information about my replica so that I can keep my records accurate and up to date.

Acceptance Criteria:
1. Edit mode is accessible from replica detail view
2. All fields are editable without restrictions
3. Producer and Name fields maintain auto-suggest functionality
4. Photos can be added or removed (within 5 photo limit)
5. Status can be changed freely between Available and Unavailable
6. Save action persists all changes
7. Cancel action discards unsaved changes
8. Success message confirms update
9. Validation errors display appropriately

#### US-015: Delete Replica
Title: Delete Replica from Arsenal
Description: As a user, I want to delete a replica so that I can remove equipment I no longer own or want to track.

Acceptance Criteria:
1. Delete action is accessible from replica detail or list view
2. Clicking delete triggers confirmation modal
3. Confirmation modal clearly states what will be deleted
4. Confirmation modal warns that associated modifications will also be deleted
5. Cancel button dismisses modal without action
6. Confirm button performs soft delete (sets deleted_on and deleted_by)
7. Replica no longer appears in replica list after deletion
8. Success message confirms deletion
9. Associated modifications are also soft-deleted

#### US-016: Change Replica Status
Title: Change Replica Availability Status
Description: As a user, I want to mark a replica as unavailable with a reason so that I can track which replicas need repairs or are otherwise out of service.

Acceptance Criteria:
1. Status field offers "Available" and "Unavailable" options
2. Changing status to "Unavailable" shows/enables reason field
3. Reason field accepts free text
4. Changing status back to "Available" is allowed without restrictions
5. Status change persists on save
6. Status is visually indicated in replica list and detail views

#### US-017: Update Round Counter - Quick Add
Title: Update Round Counter Using Quick-Add Buttons
Description: As a user, I want to quickly add rounds fired using preset buttons so that I can easily log after each game session.

Acceptance Criteria:
1. Round counter section displays current count prominently
2. Quick-add buttons are visible: +10, +100, +1000, +2000
3. Clicking a button immediately adds that value to the counter
4. Counter updates in real-time without page reload
5. Updated value persists to database
6. No confirmation required for quick-add actions
7. Counter cannot go below zero (if applicable)

#### US-018: Update Round Counter - Manual Entry
Title: Update Round Counter Using Manual Input
Description: As a user, I want to manually enter or adjust the round count so that I can correct values or enter specific numbers.

Acceptance Criteria:
1. Manual input field is available for round counter
2. Field accepts numeric values only
3. User can type a new total value
4. Save action persists the new value
5. Invalid input (negative, non-numeric) shows error message
6. Value updates in the display after save

### 5.3 Modification Management

#### US-021: View Modification History
Title: View All Modifications for a Replica
Description: As a user, I want to see the complete modification history for a replica so that I can track what upgrades have been made over time.

Acceptance Criteria:
1. Modification list is displayed on replica detail page
2. Modifications are sorted by installation date (newest first)
3. Each modification shows name, category, cost, and date
4. Empty state indicates no modifications have been added
5. Total modifications cost is calculated and displayed
6. Each modification is clickable to view full details

#### US-022: Add Modification to Replica
Title: Add New Modification
Description: As a user, I want to add a modification to a replica so that I can track parts I've installed and their costs.

Acceptance Criteria:
1. "Add modification" action is accessible from replica detail view
2. Form requires part name (mandatory field)
3. Form requires category selection from dropdown (mandatory field)
4. Category dropdown shows predefined list of options
5. Cost field is optional and accepts decimal values
6. Installation date field is optional
7. Note field is optional and accepts free text
8. Modification is linked to the current replica
9. Successful save adds modification to history list
10. Success message confirms creation
11. Total modifications cost updates to include new modification

#### US-023: View Modification Details
Title: View Single Modification Details
Description: As a user, I want to view all details of a specific modification so that I can see the complete information including notes.

Acceptance Criteria:
1. Clicking a modification in history opens detail view
2. All fields are displayed: name, category, cost, date, note
3. Edit action is available
4. Delete action is available
5. Navigation back to replica detail is available

#### US-024: Edit Modification
Title: Edit Existing Modification
Description: As a user, I want to edit a modification so that I can correct information or add notes I forgot.

Acceptance Criteria:
1. Edit mode is accessible from modification detail view
2. All fields are editable
3. Part name remains mandatory
4. Category selection remains mandatory
5. Save action persists changes
6. Cancel action discards changes
7. Success message confirms update
8. Total modifications cost recalculates if cost changed

#### US-025: Delete Modification
Title: Delete Modification from Replica
Description: As a user, I want to delete a modification so that I can remove incorrect entries or parts that were removed.

Acceptance Criteria:
1. Delete action is accessible from modification detail or list
2. Clicking delete triggers confirmation modal
3. Confirmation clearly states which modification will be deleted
4. Cancel dismisses modal without action
5. Confirm performs soft delete (sets deleted_on and deleted_by)
6. Modification no longer appears in history after deletion
7. Success message confirms deletion
8. Total modifications cost recalculates to exclude deleted item

#### US-026: Select Modification Category
Title: Select Category from Predefined List
Description: As a user, I want to select a modification category from a predefined list so that my modifications are consistently categorized.

Acceptance Criteria:
1. Category field is a dropdown/select component
2. All predefined categories are listed
3. User must select one category (required field)
4. Selected category is saved with modification
5. Category displays correctly in modification list and details
6. Categories are displayed in user's selected language

### 5.4 Cost Tracking

#### US-027: View Cost Summary
Title: View Replica Cost Summary
Description: As a user, I want to see the total cost of a replica including all modifications so that I understand my total investment.

Acceptance Criteria:
1. Cost summary is displayed on replica detail view
2. Replica purchase price shows as separate line item
3. Total modifications cost shows as separate line item
4. Modifications cost equals sum of all non-deleted modification costs
5. Missing values (null costs) are handled appropriately (treated as 0 or excluded)
6. Currency displays in PLN
7. Cost updates immediately when modifications are added/removed

### 5.5 Data Management

#### US-028: Confirmation Before Deletion
Title: Require Confirmation for All Deletions
Description: As a user, I want to be asked for confirmation before deleting anything so that I don't accidentally lose important data.

Acceptance Criteria:
1. All delete actions trigger a confirmation modal
2. Modal clearly identifies what will be deleted
3. Modal includes Cancel and Confirm buttons
4. Cancel dismisses modal and takes no action
5. Confirm proceeds with deletion
6. Modal cannot be bypassed
7. Keyboard shortcuts (Escape for cancel, Enter for confirm) work appropriately

#### US-029: View Own Data Only
Title: Data Privacy - Own Data Access Only
Description: As a user, I want to see only my own replicas and modifications so that my data remains private and I don't see others' data.

Acceptance Criteria:
1. Replica list shows only user's own replicas
2. Modification history shows only modifications for user's replicas
3. Direct URL access to other users' data returns error or empty result
4. API endpoints enforce user ownership checks
5. Row Level Security prevents cross-user data access at database level

### 5.6 User Interface and Experience

#### US-030: Navigate Between Main Sections
Title: Application Navigation
Description: As a user, I want to navigate easily between main sections of the app so that I can access different features efficiently.

Acceptance Criteria:
1. Navigation menu/header is visible on all authenticated pages
2. Link to replica list is always accessible
3. Link to profile/settings is accessible
4. Logout option is accessible
5. Current section is visually indicated
6. Navigation is responsive on mobile browsers

#### US-031: Empty State - No Replicas
Title: Empty State for New Users
Description: As a new user with no replicas, I want to see a helpful empty state so that I understand how to start using the app.

Acceptance Criteria:
1. Empty replica list shows friendly message
2. Message encourages user to add their first replica
3. Clear call-to-action button to add replica is displayed
4. Empty state is visually appealing, not an error state

#### US-032: Empty State - No Modifications
Title: Empty State for Replica Without Modifications
Description: As a user viewing a replica with no modifications, I want to see a helpful message so that I know how to add modifications.

Acceptance Criteria:
1. Empty modification section shows friendly message
2. Message explains what modifications are for
3. Clear call-to-action to add first modification is displayed
4. Cost summary handles zero modifications gracefully

#### US-033: Form Validation Feedback
Title: Display Validation Errors on Forms
Description: As a user filling out forms, I want to see clear validation error messages so that I can correct my input.

Acceptance Criteria:
1. Required fields are visually marked as required
2. Validation runs on form submission
3. Invalid fields are highlighted
4. Error messages appear near the relevant field
5. Error messages are specific and actionable
6. Error messages display in user's selected language
7. Form does not submit until all validations pass

#### US-034: Success Feedback
Title: Display Success Messages
Description: As a user performing actions, I want to see success confirmation so that I know my action completed successfully.

Acceptance Criteria:
1. Success messages appear after successful operations
2. Messages are visible but not intrusive
3. Messages auto-dismiss after reasonable time or can be dismissed
4. Messages display in user's selected language

#### US-035: Loading States
Title: Display Loading Indicators
Description: As a user waiting for operations to complete, I want to see loading indicators so that I know the app is processing my request.

Acceptance Criteria:
1. Loading indicator appears during data fetching
2. Loading indicator appears during form submissions
3. Loading indicator appears during image uploads
4. Interface prevents duplicate submissions during loading
5. Loading states are visually consistent throughout app

#### US-036: Responsive Design
Title: Use Application on Mobile Browser
Description: As a user, I want to use the application on my mobile phone browser so that I can manage my arsenal on the go.

Acceptance Criteria:
1. Application is usable on mobile screen sizes
2. Navigation is accessible on mobile
3. Forms are usable on mobile (proper input types)
4. Images display appropriately on mobile
5. Touch targets are appropriately sized
6. No horizontal scrolling required on standard mobile widths

### 5.7 Error Handling

#### US-037: Handle Network Errors
Title: Display Network Error Messages
Description: As a user, I want to see helpful messages when network errors occur so that I understand what happened and can retry.

Acceptance Criteria:
1. Network errors display user-friendly message
2. Message suggests possible actions (retry, check connection)
3. Error does not crash the application
4. User can retry the failed operation
5. Error messages display in user's selected language

#### US-038: Handle Server Errors
Title: Handle Server-Side Errors Gracefully
Description: As a user, I want the application to handle server errors gracefully so that I don't lose data or get stuck.

Acceptance Criteria:
1. Server errors (500, etc.) display user-friendly message
2. Sensitive error details are not exposed to user
3. User can navigate away from error state
4. Application does not crash
5. User's unsaved data is preserved where possible

#### US-039: Handle Invalid URLs
Title: Handle Non-Existent Pages
Description: As a user who navigates to an invalid URL, I want to see a 404 page so that I know the page doesn't exist and can navigate elsewhere.

Acceptance Criteria:
1. Invalid URLs show 404 error page
2. 404 page explains the page was not found
3. 404 page provides navigation options (home, back)
4. 404 page displays in user's selected language

### 5.8 Session Management

#### US-040: Session Persistence
Title: Stay Logged In Across Sessions
Description: As a user, I want to remain logged in when I return to the app so that I don't have to log in every time.

Acceptance Criteria:
1. Session persists across browser closures (duration TBD)
2. Returning user is automatically authenticated
3. Session expires after defined period of inactivity (TBD)
4. Expired session redirects to login with appropriate message

#### US-041: Session Security
Title: Secure Session Handling
Description: As a user, I want my session to be secure so that my account cannot be accessed by unauthorized parties.

Acceptance Criteria:
1. Session tokens are stored securely
2. Session tokens are transmitted securely (HTTPS)
3. Logging out invalidates the session
4. Suspicious activity triggers security measures (TBD)

### 5.9 Edge Cases and Alternative Flows

#### US-042: Handle Maximum Photos Reached
Title: Prevent Exceeding Photo Limit
Description: As a user trying to add more than 5 photos, I want to see a clear message so that I understand the limit and can manage my photos.

Acceptance Criteria:
1. After 5 photos, upload option is disabled or hidden
2. Attempting to exceed limit shows clear error message
3. Message explains the 5 photo limit
4. User can remove existing photos to add new ones

#### US-043: Handle Large File Upload
Title: Reject Oversized Image Files
Description: As a user trying to upload a file larger than 2MB, I want to see a clear error so that I know why the upload failed.

Acceptance Criteria:
1. Files over 2MB are rejected before upload
2. Error message states the file size limit
3. File that failed is identified
4. User can select a different file
5. Other valid files in batch (if applicable) are not affected

#### US-044: Handle Unsupported File Type
Title: Reject Non-Image Files
Description: As a user trying to upload a non-image file, I want to see a clear error so that I know only images are accepted.

Acceptance Criteria:
1. Non-image files are rejected
2. Error message states accepted file types
3. User can select a valid image file

#### US-045: Cancel In-Progress Form
Title: Cancel Adding or Editing Without Saving
Description: As a user who started adding or editing but changed my mind, I want to cancel and discard changes so that I can exit without saving incomplete data.

Acceptance Criteria:
1. Cancel option is available on all add/edit forms
2. Cancel discards all unsaved changes
3. If significant changes exist, confirmation may be requested
4. User returns to previous view after cancel
5. No data is saved when cancelled

#### US-046: Handle Concurrent Editing
Title: Handle Data Conflicts
Description: As a user editing data that was modified elsewhere, I want appropriate handling so that I don't lose changes or corrupt data.

Acceptance Criteria:
1. System detects if data was modified since load
2. User is notified of conflict if applicable
3. User can choose to reload or overwrite (TBD)
4. Data integrity is maintained

#### US-047: Handle Special Characters
Title: Support Special Characters in Text Fields
Description: As a user entering text with special characters (Polish characters, symbols), I want these to be saved and displayed correctly.

Acceptance Criteria:
1. Polish characters (ą, ć, ę, ł, ń, ó, ś, ź, ż) are supported
2. Special characters are saved correctly to database
3. Special characters display correctly in UI
4. Special characters work in all text fields

#### US-048: Recover from Accidental Navigation
Title: Warn Before Leaving Unsaved Changes
Description: As a user who accidentally navigates away from a form with unsaved changes, I want to be warned so that I don't lose my work.

Acceptance Criteria:
1. Browser navigation away from unsaved form triggers warning
2. Warning allows user to stay or leave
3. Staying keeps user on form with data intact
4. Leaving discards unsaved changes

### 5.10 Power Conversion Calculator

#### US-049: Convert Replica Power Between Joules and FPS
Title: View Replica Power in Joules or FPS
Description: As a user, I want to easily convert my replica's power reading between Joules and FPS (0.2g equivalent) so that I can understand my replica's performance in either unit without manual calculations.

Acceptance Criteria:
1. Power conversion button/toggle is visible on replica detail view near the Energy field
2. When Energy (Joules) is filled, clicking the button shows equivalent FPS value
3. FPS value is calculated as equivalent for 0.2g BB weight
4. Display clearly indicates "FPS (0.2g eq.)" to show it's the standardized equivalent
5. User can toggle back to view original Joules value
6. Conversion uses formula: FPS = √(2 × Joules / 0.0002) × 3.28084
7. If Energy field is empty, conversion button is disabled or hidden
8. Conversion is calculated on-the-fly (not stored in database)
9. Example: 1.9J displays as "453 FPS (0.2g eq.)"

#### US-050: Understand Power Conversion Context
Title: View Explanation of Power Conversion
Description: As a user unfamiliar with the conversion, I want to understand what "0.2g equivalent FPS" means so that I can correctly interpret the displayed value.

Acceptance Criteria:
1. Info icon or tooltip is available near the converted FPS value
2. Tooltip/help text explains that FPS is standardized to 0.2g BB weight
3. Explanation clarifies this allows comparison regardless of actual BB weight used
4. Help text is available in both Polish and English

### 5.11 History Tracking

#### US-051: View Replica Change History
Title: View Complete History of Replica Changes
Description: As a user, I want to see the complete history of all changes made to my replica so that I can track how it evolved over time.

Acceptance Criteria:
1. History section/tab is accessible from replica detail view
2. History displays chronologically (newest first)
3. Each entry shows: date/time, event type (created, updated, deleted)
4. Each entry shows summary of what changed
5. History includes both replica changes and modification changes
6. Entries are expandable to see full details/snapshot
7. Empty history state shows appropriate message for newly created replicas

#### US-052: View Detailed Change Snapshot
Title: View Full Snapshot of Historical Change
Description: As a user, I want to expand a history entry to see the complete state of the replica or modification at that point in time.

Acceptance Criteria:
1. Clicking/expanding a history entry reveals full snapshot
2. Snapshot shows all field values at the time of change
3. For update events, changed fields are highlighted or indicated
4. For update events, previous values are shown alongside new values
5. Snapshot data is read-only (cannot be edited)
6. User can collapse the expanded view

#### US-053: Filter History by Event Type
Title: Filter Replica History
Description: As a user, I want to filter the history to show only certain types of events so that I can focus on specific changes.

Acceptance Criteria:
1. Filter options are available on history view
2. Filter options include: All events, Replica changes only, Modification changes only
3. Selecting a filter updates the displayed history immediately
4. Current filter selection is visually indicated
5. Filter resets to "All" when navigating away and returning

#### US-054: Automatic History Record Creation
Title: System Creates History Records Automatically
Description: As a user, I want the system to automatically create history records when I make changes so that I don't have to manually log my modifications.

Acceptance Criteria:
1. Creating a replica creates a history record with "create" event
2. Updating any replica field creates a history record with "update" event
3. Soft-deleting a replica creates a history record with "delete" event
4. Creating a modification creates a history record linked to the replica
5. Updating a modification creates a history record
6. Soft-deleting a modification creates a history record
7. Updating round counter creates a history record
8. History records are created automatically without user action
9. History records cannot be edited or deleted by users

#### US-055: View History After Replica Deletion
Title: History Preserved After Soft Delete
Description: As a user who soft-deleted a replica, I want the history to be preserved so that I could potentially restore or review it in the future.

Acceptance Criteria:
1. Soft-deleting a replica does not delete its history records
2. History records remain in the database for audit purposes
3. Final history entry shows the deletion event with full snapshot

---

## 6. Success Metrics

### 6.1 Qualitative Success Criteria

Given the small validation group (developer and their ASG team), success is measured qualitatively:

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Personal utility | Developer uses the app regularly for 2+ weeks | Self-assessment and usage logs |
| Team adoption | 3+ team members add their replicas and return to the app | User count and activity monitoring |
| Feature demand | Spontaneous requests for new features from team members | Feedback collection |
| Completion rate | Users who start add at least 1 replica with 1 modification | Database queries |

---

## Appendix A: Data Model Reference

```
User
├── id (UUID, primary key)
├── email (string, unique)
├── nickname (string)
├── city (string, nullable)
├── preferred_language (enum: pl/en)
├── created_at (timestamp)
├── deleted_on (timestamp, nullable)
└── deleted_by (UUID, nullable)

Replica
├── id (UUID, primary key)
├── user_id (UUID, foreign key to User)
├── name_model (string, nullable)
├── producer (string, nullable)
├── purchase_price (decimal, nullable)
├── purchase_date (date, nullable)
├── status (enum: available/unavailable)
├── unavailability_reason (string, nullable)
├── round_count (integer, default 0)
├── rate_of_fire (integer, nullable)
├── energy_joules (decimal, nullable)
├── bb_weight (decimal, nullable)
├── created_at (timestamp)
├── deleted_on (timestamp, nullable)
└── deleted_by (UUID, nullable)

ReplicaPhoto
├── id (UUID, primary key)
├── replica_id (UUID, foreign key to Replica)
├── storage_url (string)
├── display_order (integer)
├── created_at (timestamp)
├── deleted_on (timestamp, nullable)
└── deleted_by (UUID, nullable)

Modification
├── id (UUID, primary key)
├── replica_id (UUID, foreign key to Replica)
├── name (string, required)
├── category (enum, required)
├── cost (decimal, nullable)
├── installation_date (date, nullable)
├── note (text, nullable)
├── created_at (timestamp)
├── deleted_on (timestamp, nullable)
└── deleted_by (UUID, nullable)

ReplicaHistory
├── id (UUID, primary key)
├── replica_id (UUID, foreign key to Replica)
├── modification_id (UUID, foreign key to Modification, nullable)
├── event_type (enum: create/update/delete)
├── entity_type (enum: replica/modification)
├── snapshot (JSONB, complete entity state)
├── changed_fields (JSONB, nullable, list of changed field names)
├── previous_values (JSONB, nullable, previous values of changed fields)
├── created_at (timestamp)
└── created_by (UUID, foreign key to User)
```

---

## Appendix B: User Story Traceability Matrix

| Requirement Area | User Story IDs |
|-----------------|----------------|
| Authentication | US-001, US-003, US-004, US-007, US-008 |
| Profile Management | US-005, US-006 |
| Replica CRUD | US-009, US-010, US-011, US-013, US-014, US-015 |
| Replica Photos | US-012, US-042, US-043, US-044 |
| Replica Status | US-016 |
| Round Counter | US-017, US-018 |
| Modification CRUD | US-021, US-022, US-023, US-024, US-025, US-026 |
| Cost Tracking | US-027 |
| Data Privacy/Security | US-028, US-029, US-040, US-041 |
| Navigation/UX | US-030, US-031, US-032, US-033, US-034, US-035, US-036 |
| Error Handling | US-037, US-038, US-039 |
| Edge Cases | US-045, US-046, US-047, US-048 |
| Power Conversion | US-049, US-050 |
| History Tracking | US-051, US-052, US-053, US-054, US-055 |

---

## Appendix C: Modification Category List (Draft)

The following categories are proposed for implementation. Final list to be confirmed:

1. Hopup (Komora hopup)
2. Inner Barrel (Lufa wewnętrzna)
3. Outer Barrel (Lufa zewnętrzna)
4. Motor (Silnik)
5. MOSFET
6. Spring (Sprężyna)
7. Gearbox (Gearbox)
8. Piston (Tłok)
9. Gears (Zębatki)
10. Stock (Kolba)
11. Grip (Chwyt)
12. Optics (Optyka)
13. Flashlight/Laser (Latarka/Laser)
14. Suppressor (Tłumik)
15. Magazine (Magazynek)
16. Rail/Mount (Szyna/Montaż)
17. Other (Inne)
