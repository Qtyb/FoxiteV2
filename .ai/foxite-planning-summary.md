# Foxite MVP - Product Requirements Document Summary

## Document Info

| Field | Value |
|-------|-------|
| Product Name | Foxite |
| Version | MVP |
| Last Updated | January 2026 |
| Status | Planning Complete |

---

## 1. Product Overview

**Foxite** is a web application for ASG (Airsoft) players to manage their replica arsenal and track modifications. The MVP will be available in Polish and English from launch.

### 1.1 Core Problem

ASG players currently juggle between Excel spreadsheets, phone notes, photo galleries, and memory to track their equipment. There's no centralized tool to organize arsenal, modification history, and spending on upgrades.

### 1.2 Target Users (MVP Validation)

- **Primary:** The developer (active ASG shooter) and their team of several players
- **Purpose:** Validate if the tool provides real value before broader release

### 1.3 Tech Stack

- **Frontend:** Astro
- **Backend/Database:** Supabase
- **Storage:** Supabase Storage
- **Languages:** Polish + English (i18n from day 1)

### 1.4 Timeline & Resources

- **Duration:** 1 week
- **Team:** 1 developer
- **Approach:** Heavy AI-assisted code generation

---

## 2. Decisions Log

| # | Decision |
|---|----------|
| 1 | Tech stack: Astro + Supabase |
| 2 | OCR feature: Removed from MVP scope entirely |
| 3 | AI auto-categorization: Removed from MVP scope |
| 4 | MVP scope: Auth + replicas + modifications + cost summary (NO public profiles) |
| 5 | Authentication: Email + password with email verification |
| 6 | Monetization: Completely free, no limits |
| 7 | Producer/Model fields: Free text with auto-suggest from previously entered values |
| 8 | Replica states: "Available" / "Unavailable" with reason field (free text) |
| 9 | Modification history: Simple list sorted by date (descending) |
| 10 | Row Level Security: Must be implemented from day 1 |
| 11 | Validation group: User + their ASG team (small group of a few people) |
| 12 | Public profiles: REMOVED from MVP scope |
| 13 | Cost display: Show replica purchase price and modifications cost separately |
| 14 | Round counter: In scope with quick-add buttons: +10, +100, +1000, +2000 |
| 15 | Replica fields: All fields optional + new fields: Rate of Fire (ROF), Energy in Joules |
| 16 | Modification-replica relationship: Modifications always tied to a specific replica |
| 17 | Deletion mechanism: Soft-delete pattern with `deleted_on` and `deleted_by` flags; confirmation modal required for ALL deletions |
| 18 | Language: Polish AND English from day 1 (i18n required) |
| 19 | Modification fields: Name, category, cost, date, note (no photos) |
| 20 | Modification categories: Manual selection from predefined dropdown list (list TBD at implementation) |
| 21 | Data import: No import feature in MVP |
| 22 | Image handling: Max 5 photos per replica, 2MB limit, 1920px max dimension, client-side compression before upload |
| 23 | Thumbnail generation & lazy loading: Out of MVP scope |
| 24 | City field: Free text |
| 25 | State changes: User can change replica status and data freely without restrictions |

---

## 3. Functional Requirements

### 3.1 Authentication & Profile

- Email + password registration and login
- Email verification
- Basic player profile (nickname, city - free text)
- Profile is private only (no public sharing in MVP)

### 3.2 Replica Management

| Field | Required | Type |
|-------|----------|------|
| Name/Model | No | Free text with auto-suggest |
| Producer | No | Free text with auto-suggest |
| Purchase price | No | Number (PLN) |
| Purchase date | No | Date |
| Photos | No | Up to 5, max 2MB each, 1920px, client-side compression |
| Status | No | Enum: Available / Unavailable |
| Unavailability reason | No | Free text (when status = Unavailable) |
| Round counter | No | Number (manual input with quick-add buttons) |
| Rate of Fire (ROF) | No | Number |
| Energy (Joules) | No | Number |

**Operations:**
- CRUD operations for replicas
- List view of all user's replicas
- Detail view with modification history and cost summary
- Soft-delete mechanism (`deleted_on`, `deleted_by`)
- Confirmation modal required before any deletion

### 3.3 Modifications

| Field | Required | Type |
|-------|----------|------|
| Part name | Yes | Free text |
| Category | Yes | Dropdown (predefined list - TBD) |
| Cost | No | Number (PLN) |
| Installation date | No | Date |
| Note | No | Textarea |

**Predefined categories:** To be defined at implementation time (approximately 10-15 categories covering: hopup, barrel, motor, mosfet, spring, gearbox, stock, grips, optics, flashlight, etc.)

**Operations:**
- CRUD operations for modifications
- Always linked to a specific replica
- Chronological list (newest first)
- Soft-delete mechanism
- Confirmation modal required before any deletion

### 3.4 Cost Tracking

Display separately on replica detail view:
- Replica purchase price: X PLN
- Total modifications cost: Y PLN

### 3.5 Round Counter

- Numeric field per replica tracking total rounds fired
- Quick-add buttons: **+10**, **+100**, **+1000**, **+2000**
- Manual input also available

### 3.6 Internationalization (i18n)

- Polish language
- English language
- User can switch between languages
- All UI text, labels, and messages translated

---

## 4. User Stories

| # | User Story |
|---|------------|
| 1 | **As a player**, I want to add my replicas quickly (even with just a name) so I can start tracking without friction. |
| 2 | **As a player**, I want to log modifications with costs so I can see how much I've invested in each replica. |
| 3 | **As a player**, I want to track rounds fired with quick-add buttons so I can easily log after each game session. |
| 4 | **As a player**, I want to see total spending (replica + mods separately) so I understand my real investment. |
| 5 | **As a player**, I want to mark replicas as unavailable with a reason so I know which ones need attention and why. |
| 6 | **As a player**, I want to record technical specs (ROF, Joules) so I have complete replica documentation. |
| 7 | **As a player**, I want to use the app in my preferred language (Polish or English). |
| 8 | **As a player**, I want confirmation before deleting anything so I don't accidentally lose data. |

---

## 5. Data Model

```
User
├── id
├── email
├── nickname
├── city (free text)
├── preferred_language (pl/en)
├── created_at
├── deleted_on
└── deleted_by

Replica
├── id
├── user_id (FK)
├── name_model (free text)
├── producer (free text)
├── purchase_price (decimal, nullable)
├── purchase_date (date, nullable)
├── status (enum: available/unavailable)
├── unavailability_reason (text, nullable)
├── round_count (integer, default 0)
├── rate_of_fire (integer, nullable)
├── energy_joules (decimal, nullable)
├── created_at
├── deleted_on
└── deleted_by

ReplicaPhoto
├── id
├── replica_id (FK)
├── storage_url
├── display_order
├── created_at
├── deleted_on
└── deleted_by

Modification
├── id
├── replica_id (FK)
├── name (free text, required)
├── category (enum, required)
├── cost (decimal, nullable)
├── installation_date (date, nullable)
├── note (text, nullable)
├── created_at
├── deleted_on
└── deleted_by
```

---

## 6. UI/UX Notes

- All deletions require confirmation modal
- User can freely change any data without restrictions
- Round counter prominently displays quick-add buttons (+10, +100, +1000, +2000)
- Cost summary shows replica price and mod costs as separate line items
- Unavailability reason field appears/is relevant only when status = "Unavailable"
- Auto-suggest for producer/model pulls from user's own previously entered values

---

## 7. Technical Requirements

### 7.1 Security

- Row Level Security (RLS) mandatory from day 1
- Users can only access their own data
- Soft-delete pattern across all entities

### 7.2 Image Handling

- Max 5 photos per replica
- Max file size: 2MB
- Max dimension: 1920px (longest edge)
- Client-side compression before upload
- No thumbnail generation in MVP
- No lazy loading in MVP

---

## 8. Out of Scope for MVP

| Category | Excluded Features |
|----------|-------------------|
| AI Features | OCR receipt scanning, AI auto-categorization |
| Mobile | Mobile app, PWA |
| Social | Public profiles, profile sharing, comments, chat, follows |
| Teams | Team management, team features |
| Events | Events calendar, field maps |
| Commerce | Marketplace, data import (CSV/Excel) |
| Performance | Thumbnail generation, lazy loading |
| SEO | SEO optimization |

---

## 9. Success Criteria

Given the small validation group (developer + team):

| Metric | Target |
|--------|--------|
| Personal utility | Developer uses the app regularly for 2+ weeks |
| Team adoption | 3+ team members add their replicas and return to the app |
| Feature demand | Spontaneous requests for new features from team members |
| Completion rate | Users who start add at least 1 replica with 1 modification |

---

## 10. Unresolved Issues

| # | Issue | Status |
|---|-------|--------|
| 1 | Predefined category list for modifications | TBD at implementation |
| 2 | Error handling and validation messages | Unresolved |
| 3 | Onboarding flow for first-time users | Unresolved |
| 4 | Session management (duration, remember me, logout) | Unresolved |
| 5 | Language switching UX (settings page vs header toggle) | Unresolved |
| 6 | Default language detection (browser-based?) | Unresolved |
| 7 | ROF and Joules units/format display | Unresolved |
| 8 | Photo ordering mechanism | Unresolved |
| 9 | Auto-suggest behavior (min chars, max suggestions) | Unresolved |
| 10 | Form validation rules (max lengths, min/max values) | Unresolved |

---

## 11. Recommendations Applied

1. **Cut OCR from MVP:** Given 1-week timeline, OCR would consume 2-3 days. Validate core hypothesis first, add OCR in v1.1.

2. **Cut AI auto-categorization:** Replace with simple dropdown of predefined categories.

3. **Simplified MVP scope:** Auth + replicas + modifications + cost summary. Public profiles removed to reduce scope.

4. **All replica fields optional:** Low barrier to entry = faster first replica added = better onboarding.

5. **Simple cost formula:** `Total = Replica price + Σ(modification costs)`, displayed as two separate values.

6. **Round counter with quick-add:** Buttons +10, +100, +1000, +2000 for easy post-game logging.

7. **Soft-delete pattern:** `deleted_on` + `deleted_by` flags across all entities with confirmation modals.

8. **Free text with auto-suggest:** No predefined producer/model lists initially.

9. **RLS mandatory from day 1:** ASG players are privacy-sensitive. Non-negotiable.

10. **Image constraints:** 5 photos per replica, 2MB max, 1920px, client-side compression.

11. **i18n from day 1:** Polish and English required per business decision.

12. **Qualitative success metrics:** Focus on team adoption and organic feature requests rather than vanity metrics.
