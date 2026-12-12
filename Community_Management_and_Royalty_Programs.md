# Community Management & Royalty (Loyalty) Programs

**Platform Version:** `v2.0` (December 2026)  
**Primary Modules:** `FansController.cs`, `MembershipsController.cs`, `ImportsController.cs`, `ActivitiesController.cs`, `AttendanceEventsController.cs`, `PollsController.cs`, `PollScoringService.cs`, `CampaignsController.cs`, `CampaignRulesController.cs`, `MemberPointsController.cs`, `LeaderboardsController.cs`, `TaxonomyPage.tsx`

---

## 1. How Community, Royalty & Governance Work Together

While constitutional elections happen periodically under strict secrecy rules, a healthy club and supporter association lives **year-round** through matches, predictions, chapter meetups, membership renewals, and friendly competition.

PFD Royalty connects **Community Management** and **Royalty (Loyalty) Programs** directly to the same verified member repository (`Fans` + `Memberships`) that determines election eligibility—while enforcing a hard architectural boundary so loyalty points **never** leak into or buy election influence:

```mermaid
flowchart LR
    subgraph Community["1. Community & Reference Ecosystem"]
        F["Fans & Memberships"]
        IMP["Bulk CSV/Excel Imports"]
        MC["Sports, Leagues, Fixtures (Match Centre)"]
        ACT["Activities, Sessions & QR Attendance"]
        TAX["Bilingual Chapter Taxonomy (EN/TR)"]
    end

    subgraph Royalty["2. Royalty & Gamification Engine"]
        POL["Match & Event Polls"]
        PS["PollScoringService (Auto-Evaluation)"]
        RUL["Campaign Rules (Attendance, Purchase, Poll, Referral)"]
        LED["Immutable MemberPoints Ledger"]
        LB["Leaderboards & Social Share Cards"]
    end

    subgraph Governance["3. Constitutional Elections (Isolated)"]
        EL["Active Franchise Eligibility Check Only"]
        VLT["Secret Ballot Vault (Zero Points Awarded)"]
    end

    F --> Community
    F -->|"Qualifying Actions"| Royalty
    MC --> POL
    POL --> PS --> LED
    ACT --> RUL --> LED
    LED --> LB
    F -->|"Status=Active & Eligible"| EL --> VLT
```

---

## 2. Pillar A — Community Management

### 2.1 Verified Supporter & Membership Directory (`Fans` & `Memberships`)
* **Single Source of Truth:** Tracks all club supporters (`Fans`) and formal dues-paying members (`Memberships`) with `MembershipNumber`, `Status` (`Active`, suspended/expired), statutory `Tier` (e.g., `KongreUyesi`, `DivanUyesi`), `StartDate`, and `ValidUntil`.
* **Account Security Built In:** Every supporter account benefits from PBKDF2-SHA256 salted password hashes, multi-identifier login (`username`, `email`, or `MembershipNumber`), single-session integrity, and forced credential reset flows when bulk-onboarded.

### 2.2 Bulk CRM & Dues Imports (`ImportsController`)
* Administrators can import large fan rosters, updated membership statuses, and annual dues payment files via CSV/Excel directly in the Admin Portal.
* Every upload creates an auditable `ImportBatch` with row-level validation, duplicate detection, and summary reporting—preventing silent partial imports.

### 2.3 Sports Reference Hierarchy & Match Centre
* Under **Reference Data**, admins maintain `Sports` $\to$ `Leagues` $\to$ `Seasons` $\to$ `Teams` $\to$ `Venues` $\to$ `Fixtures` $\to$ `FixtureParticipants` (including Süper Lig and UEFA Champions League 2026/27 match schedules).
* Supporters browse upcoming and past matches inside the bilingual (`EN / TR`) **Match Centre** (`/match-centre`), seeing kickoff schedules and final scores linked to polls and campaigns.

### 2.4 Community Activities & QR/Card Attendance Tracking
* **Activities & Sessions (`ActivitiesController`, `ActivitySessionsController`):** Organizers define non-match community events across types (`Picnic`, `Meeting`, `Competition`, `Seminar`) with venue, schedule, capacity, and publication state (`Draft`, `Published`, `Closed`).
* **Attendance Capture (`AttendanceEventsController`):** At physical gatherings or watch parties, staff validate member QR codes or cards via scanner/turnstile/admin check-in (`AttendanceSource`: `Turnstile`, `Admin`, QR scanner) to record verifiable `AttendanceEvent` records.

### 2.5 Bilingual Experience & Chapter Taxonomy
* The public portal (`PFDRoyalty.Landing`) provides instant **English (`EN`) / Turkish (`TR`)** switching across every screen (`Home`, `Match Centre`, `Polls`, `Leaderboards`, `Election`, `Community`).
* The **Community / Domain Taxonomy** page (`/taxonomy`) gives supporters a clear chapter map uniting membership identity, club governance, and community engagement.

---

## 3. Pillar B — Royalty & Loyalty Programs

### 3.1 Match & Event Polls with Automated Post-Match Scoring
* Admins create **Match Polls** (`MatchOutcome` or Man of the Match) tied to a specific `FixtureId` with custom `PollOptions`.
* Polls automatically lock predictions at match kickoff (`UtcNow >= Fixture.KickoffUtc`).
* Once the match concludes and `HomeTeamScore` / `AwayTeamScore` are saved on the fixture, **`PollScoringService`** automatically evaluates winning options idempotently:
  - Prevents duplicate points by safely recalculating prior awards for that `PollId` if scores are corrected.
  - Resolves configured `CampaignRules` points awards and writes credits to `MemberPoints` and `CampaignParticipants`.
* After voting, fans can generate social share artifacts directly from the Polls view to grow club engagement organically.

### 3.2 Declarative Campaigns & Point Rules Engine
* Under **Engagement**, admins create `Campaigns` paired with declarative `CampaignRules` covering four rule types:
  - `Attendance` (match watch parties, picnics, seminars)
  - `Purchase` (merchandise or ticket purchases)
  - `Poll` (match poll participation and correct outcome predictions)
  - `Referral` (referring new verified supporters)
* Rules specify `Metric`, `Threshold`, `PointsAward`, and `IsActive` toggles—allowing new seasonal promotions without deploying code changes.

### 3.3 Immutable Points Ledger & Leaderboards
* **Auditability (`MemberPoints` / "Royalty Points"):** Every point award or adjustment is stored as a read-only transaction row recording `FanId`, `CampaignId`, `SourceType` (e.g., `PollPrediction`), `PointsDelta`, `Reason`, and `CreatedUtc`. Member point totals are always reproducible from ledger history.
* **Leaderboards (`Points Ledger` / `/leaderboards`):** Ranked standings per campaign and season motivate continuous supporter participation throughout the season.

---

## 4. Separation of Concerns: Loyalty vs. Constitutional Democracy

| Dimension | Royalty & Community Engagement | Constitutional Elections |
| :--- | :--- | :--- |
| **Who Can Participate?** | All registered Fans & Supporters (varies by poll/activity) | Strictly active, paid-up, non-expired Members (`IsEligibleToVote == true` before cutoff date) |
| **Vote Weight** | Based on engagement campaigns, streak rules, and predictions | Strictly **"One Member, One Vote"** (points and rank give zero extra ballot weight) |
| **Points Awarded?** | Yes — `MemberPoints` credited for polls, attendance, purchases, referrals | **No** — Election voting never awards loyalty points (prevents financial/gamified coercion) |
| **Anonymity** | Public attribution on `Leaderboards` and activity feeds | Unconditional **Secret Ballot** (`FanId = NULL`, `MembershipId = NULL`, AES-256 roll encryption) |
