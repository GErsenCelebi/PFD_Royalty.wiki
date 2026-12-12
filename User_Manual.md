# PFD Royalty — Comprehensive User & Operations Manual (v2.0)

**Platform Version:** `v2.0` (December 2026)  
**Target Roles:** Supporters / Club Members (`/`) · Club Administrators & Desk Workers (`/admin`) · Independent Candidate Observers (`Observer` Modal & `/api/auth/observer-login`)

This manual covers all four operational workflows of **PFD Royalty**: **Match & Event Polls**, **Constitutional Elections (Online, On-Site & Hybrid)**, **Community Management & Events**, and **Royalty Points & Leaderboards**.

---

## 1. Admin Portal Navigation Map (`/admin`)

The Admin Console (`PFDRoyalty.Admin` — React 19, React-Admin 5.14, MUI 9) organizes 21+ operational modules across five sections:

* **Engagement:** `Campaigns`, `Campaign Rules`, `Campaign Participants`, `Match Polls`, `Members` (`Fans`), `Royalty Points` (`MemberPoints`), `Points Ledger` (`Leaderboards`).
* **Elections:** `Election Candidates`, `On-Site Votes & Check-In` (`Güncel Seçmen Listesi`), `Election Votes`, `Observer Zero-Check` (`Form-01`), `Live Turnout Monitor`, `Election Vote Audit Logs`.
* **Reference Data:** `Sports`, `Leagues`, `Seasons`, `Teams`, `Venues`, `Fixtures`, `Fixture Participants`.
* **Operations:** `Activities` (`Picnic`, `Meeting`, `Competition`, `Seminar`), `Activity Sessions`, `Attendance Events`.
* **Administration:** `Admin Users` (`SuperAdmin`, `DeskWorker`, `ElectionObserver`).

---

## 2. Constitutional Elections (Online, On-Site & Hybrid)

> **Important:** Constitutional Elections never award Royalty Points and maintain unconditional voter anonymity (`FanId = NULL`, `MembershipId = NULL`, AES-256 encrypted roll codes, $\pm 30\text{s}$ timestamp jitter). See [[Security & External Isolation|Election_Security_and_Anti_Tampering]] and [[Online, On-Site & Hybrid Modes|Online_OnSite_and_Hybrid_Elections]].

```mermaid
graph TD
    A["1. Admin: Create Election Campaign and Approved Candidates"] --> B["2. Observers: Sign Zero-Count Protocol Form-01 via Observer Login"]
    B --> C["3. Election Opens: Status = Live or Voting (Voter Roll Frozen)"]
    C --> D{"4. Member Voting Channel"}
    D -- Online Portal --> E["5a. Member Logs In and Casts Secret Ballot"]
    D -- On-Site Physical Desk --> F["5b. Desk Verifies ID on Guncel Secmen Listesi and Checks In"]
    E --> G["API Serializable Guard Blocks Cross-Channel Double Voting"]
    F --> G
    G --> H["6. Monitor Live Turnout and Reconciliation Balance"]
    H --> I["7. Poll Closes -> Observers Sign FinalTally -> Admin Certifies"]
    style A fill:#ffcc00,stroke:#333,stroke-width:2px
    style E fill:#003366,stroke:#333,stroke-width:2px,color:#fff
    style F fill:#ffcc00,stroke:#333,stroke-width:2px
```

### 2.1 Administrator Setup & Pre-Poll Protocol
1. **Create Campaign:** In **Engagement → Campaigns**, create a campaign with `CampaignType = Election`, set `OfficeTitle`, `StartUtc`, and `EndUtc` (`Draft` status).
2. **Nominate Candidates:** In **Elections → Election Candidates**, link active club members, set `SortOrder`, tagline, biography, photo, and set `CandidateStatus = Approved`.
3. **Zero-State Verification (`Observer Zero-Check`):** Before voting starts, independent observers inspect `Observer Zero-Check` (`ballotCount = 0`, `participationCount = 0`) and sign **Form-01 (`ZeroCount`)** using the dedicated **Observer Login modal** (`/api/auth/observer-login`). Administrators are blocked from signing as observers (`HTTP 403`).
4. **Open Voting:** Transition the campaign to `Voting` or `Live`. Once active, candidate edits, campaign date edits, and ballot resets are automatically locked (`HTTP 400`).

### 2.2 Supporter / Member Online Voting (`/election/vote`)
1. Members authenticate on the Supporter Portal (`/`) using username, email, or `MEM-` membership number (accounts flagged with `MustChangePassword` must complete a personal password reset first).
2. Only verified active, paid-up members (`Status = Active`, `IsEligibleToVote = true`, `ValidUntil >= Today`, registered before `Campaign.StartUtc`) gain access to `/election/vote`.
3. The member reviews candidates, clicks **"Insert My Assigned Ballot"** (`ELEC-XXXX-XXXX`), and submits a single secret ballot.
4. Immediately after voting, the member can inspect `/election/verify` (`verify-receipt` confirms turnout participation without revealing choice; `ballot-vote` confirms sealed vault inclusion).

### 2.3 On-Site Physical Desk Check-In (`On-Site Votes & Check-In`)
1. Desk staff open **Elections → On-Site Votes & Check-In** (`Güncel Seçmen Listesi`).
2. Only eligible members who have **not** already voted online appear on the active check-in roll.
3. After checking government/club ID, staff record the check-in (`POST /api/Elections/{id}/on-site-checkin`, recording `StationId` and `DeskWorkerAdminUserId`).
4. The system immediately locks the online booth for that member under `IsolationLevel.Serializable`. Conversely, if the member already voted online, desk check-in fails with `HTTP 409 Conflict`.

### 2.4 Live Monitoring, Reconciliation & Certification
1. Monitor **Elections → Live Turnout Monitor** for real-time turnout (`Toplam Katılım`), `Online Kanal`, `Sandık / Fiziki Masa`, and Golden Equation status (`DENGELİ / BALANCED`).
2. Inspect **Elections → Election Vote Audit Logs** for HMAC-SHA256 audit log verification.
3. After `EndUtc`, close the election (`Status = Closed`), have independent observers sign `FinalTally`, and click **Certify** (`POST /api/Elections/{id}/certify`). Certification succeeds only when `Roll == Vault` and both `ZeroCount` and `FinalTally` observer signatures exist.

---

## 3. Match Polls & Automated Royalty Scoring

![Match Polls Admin Dashboard](images/admin_header.png)

```mermaid
graph TD
    A["1. Admin: Maintain Sport, League, Season, Teams and Fixtures"] --> B["2. Admin: Create Match Poll and Poll Options"]
    B --> C["3. Admin: Configure Campaign Rules for Polls"]
    C --> D["4. Fan: Login and Vote Before Kickoff"]
    D --> E["5. Fan: Share Prediction Artifact"]
    E --> F["6. Admin: Enter Final Match Score on Fixture"]
    F --> G["7. System: PollScoringService Evaluates Idempotently and Credits Ledger"]
    style A fill:#ffcc00,stroke:#333,stroke-width:2px
    style D fill:#003366,stroke:#333,stroke-width:2px,color:#fff
```

1. **Setup (`Reference Data` + `Match Polls`):** Ensure `Sport`, `League`, `Season`, `Team`, `Venue`, and `Fixture` exist (including bulk schedule imports such as Süper Lig or UEFA Champions League fixtures). Create a poll linked to `FixtureId` and configure `CampaignRules` (`Poll` rule type).
2. **Fan Voting (`/polls`):** Before `Fixture.KickoffUtc`, supporters cast their prediction (`PollVote`) and can generate a social share card.
3. **Post-Match Scoring (`PollScoringService`):** Once the Admin saves `HomeTeamScore` and `AwayTeamScore` on the fixture, `PollScoringService` evaluates winning predictions idempotently and credits `MemberPoints` and `CampaignParticipants`.

---

## 4. Community Management, Activities & Leaderboards

```mermaid
graph TD
    A["1. Admin: Import Members and Dues Payments (CSV/Excel)"] --> B["2. Admin: Create Community Activity and Session"]
    B --> C["3. Admin: Configure Attendance / Purchase / Referral Point Rules"]
    C --> D["4. Member: Attend Event and Scan QR / Card"]
    D --> E["5. Staff / Turnstile: Record AttendanceEvent"]
    E --> F["6. System: Write Immutable MemberPoints Transaction"]
    F --> G["7. Fan: Check Leaderboards (/leaderboards) and Chapter Map (/taxonomy)"]
    style A fill:#ffcc00,stroke:#333,stroke-width:2px
    style D fill:#003366,stroke:#333,stroke-width:2px,color:#fff
```

1. **Community Onboarding & Imports:** Maintain member rosters (`Members`) and dues validity (`Memberships`) using bulk CSV/Excel imports (`ImportsController`), tracked via auditable `ImportBatch` logs.
2. **Activities & QR Attendance:** Create community events (`Activities`: `Picnic`, `Meeting`, `Competition`, `Seminar`) and scheduled `ActivitySessions`. Record physical arrivals via **Attendance Events** (`Turnstile`, `Admin`, or scanner).
3. **Royalty Points & Leaderboards:** Every qualifying `Attendance`, `Purchase`, `Poll`, or `Referral` activity appends a verifiable entry to `MemberPoints` (**Royalty Points**), updating campaign and global rankings in real time on `/leaderboards`.
