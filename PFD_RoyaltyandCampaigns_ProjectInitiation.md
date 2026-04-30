# PFD_RoyaltyandCampaigns

## Product Initiation Document (MVP Definition)

---

# 1. Product Overview

PFD_RoyaltyandCampaigns is a fan engagement and loyalty management platform designed for sports team supporters.

The system enables fans to maintain their membership, participate in match-related activities, interact with fan houses, and compete in gamified campaigns using royalty points.

The platform integrates fan membership data, purchase activity, and event participation to create a gamified experience that increases fan engagement and loyalty.

---

# 2. Key Objectives

- Maintain an active and verified fan membership system
- Enable digital identification of fans via QR code or card ID
- Increase fan engagement through polls and competitions
- Track purchases and convert them into royalty points
- Enable admins to create campaigns to gamify fan participation
- Enable admins to run club election campaigns with member candidates and time-bounded voting
- Rank fans based on their participation and loyalty points
- Allow social media sharing of fan engagement activities

---

# 3. Core Actors

## Fans
Supporters who interact with the platform through cards, polls, purchases, and campaigns.

## Administrators
System managers who configure campaigns, manage fans, and monitor engagement metrics.

## External Fan System
Central fan database that provides membership payment confirmations and fan profile data.

---

# 4. Core Concepts

## Fan Identity

Each fan has:

- FanID (internal system ID)
- ExternalFanID (from central fan system)
- CardID or QR Code
- Personal details
- Membership status
- Royalty points balance

---

## Membership

Fans must pay an **annual membership fee**.

Payment confirmation will be imported from the **central fan system** via:

- CSV
- TXT
- JSON

Imported payment data activates or renews fan memberships.

---

## Fan House Activities

Fan houses are physical locations where fans can:

- Enter using their fan card
- Purchase food and drinks
- Earn loyalty points for purchases

---

## Royalty Points

Fans accumulate points from:

- Purchases
- Campaign participation
- Poll participation
- Special promotions

Points are used to rank fans within campaigns.

---

## Campaigns

Admins create campaigns that:

- Run within a defined timeframe
- Accumulate points from specific activities
- Rank fans based on their contributions

Examples:

- Match prediction campaigns
- Spending competitions
- Attendance challenges
- Club president election campaigns

---

# 5. System Modules (MVP Scope)

1. Fan Management
2. Fan Profile Integration
3. Membership Integration
4. Access Control (Card / QR entry)
5. Purchase Tracking
6. Loyalty Points Engine
7. Poll Management
8. Campaign Management
9. Election Campaign Management
10. Leaderboard
11. Social Media Sharing
12. Admin Dashboard

---

# 6. Epics, Features, and User Stories

## Epic 1 – Fan Management

### Feature: Fan Registration

User Story  
As an admin  
I want to register fans into the system  
So that they can participate in activities.

Acceptance Criteria

- Create fan record
- Store personal details
- Assign FanID
- Generate CardID or QR

---

## Epic 2 – Fan Profile Integration

### Feature: Import Fan Profiles

User Story  
As an admin  
I want to import fan profiles from external systems  
So that fan data can be synchronized automatically.

Accepted Formats

- CSV
- TXT
- JSON

Acceptance Criteria

- Import external fan data
- Match or create FanID
- Update existing profiles
- Log import results

---

## Epic 3 – Membership Integration

### Feature: Payment Import

User Story  
As an admin  
I want to import membership payments from the central system  
So that memberships can be activated automatically.

Acceptance Criteria

- Import CSV / TXT
- Validate FanID
- Update membership status
- Log import results

---

## Epic 4 – Fan Card Access

### Feature: Card / QR Entry

User Story  
As a fan  
I want to enter the fan house using my card or QR code  
So that my visit is registered.

Acceptance Criteria

- Scan card or QR
- Validate fan membership
- Log entrance event

---

## Epic 5 – Purchase Tracking

### Feature: Purchase Registration

User Story  
As a cashier  
I want to register fan purchases  
So that loyalty points can be awarded.

Acceptance Criteria

- Link purchase to FanID
- Record purchase amount
- Generate loyalty points

---

## Epic 6 – Loyalty Points Engine

### Feature: Points Calculation

User Story  
As the system  
I want to convert purchases and activities into loyalty points  
So that fan engagement can be measured.

Acceptance Criteria

- Points rules configurable
- Points assigned automatically
- Points history stored

---

## Epic 7 – Match Polls

### Feature: Match Prediction Poll

User Story  
As a fan  
I want to predict match scores  
So that I can compete with other fans.

Acceptance Criteria

- Poll creation
- Score prediction submission
- Poll closing time

---

## Epic 8 – Campaign Management

### Feature: Campaign Creation

User Story  
As an admin  
I want to create campaigns  
So that fans can compete using loyalty points.

Acceptance Criteria

- Campaign name
- Start and end date
- Activity rules
- Campaign status

### Feature: Election Campaign

User Story  
As an admin  
I want to create a president election campaign  
So that eligible members can nominate and vote for candidates in a controlled timeframe.

Acceptance Criteria

- Campaign type is Election
- Office title is stored
- Nomination and voting windows are configurable
- Candidate nominations link to active members
- One vote per eligible member is enforced
- Result can be certified and published

---

## Epic 9 – Leaderboard

### Feature: Fan Ranking

User Story  
As a fan  
I want to see the campaign leaderboard  
So that I know my ranking.

Acceptance Criteria

- Ranking calculation
- Top fans displayed
- Campaign filter

---

## Epic 10 – Social Media Sharing

### Feature: Share Poll Results

User Story  
As a fan  
I want to share poll results on social media  
So that I can show my predictions and engagement.

Acceptance Criteria

- Share poll results
- Generate shareable image or link
- Support major social platforms

---

### Feature: Share Loyalty Points

User Story  
As a fan  
I want to share my loyalty points and ranking  
So that I can compete with other fans publicly.

Acceptance Criteria

- Generate shareable leaderboard snapshot
- Include fan nickname and points
- Share via social media platforms

---

# 7. MVP Definition

The MVP must include:

- Fan management
- Fan profile import
- Membership payment import
- Card / QR identification
- Purchase tracking
- Loyalty points engine
- Poll creation
- Campaign creation
- Election campaign creation
- Leaderboard
- Social sharing
- Admin dashboard

---

# 8. Non-Functional Requirements

## Performance

- Support 10,000+ fans
- Real-time card validation

## Security

- Secure fan data
- Role-based access control

## Scalability

- Support multiple fan houses
- Campaign scaling

---

# 9. Future Enhancements

- Mobile application
- Ticketing integration
- Merchandise store
- AI fan engagement analytics
- Smart fan reward systems
