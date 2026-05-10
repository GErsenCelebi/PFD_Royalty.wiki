# PFD Royalty - User Manual

This manual provides a comprehensive functional guide to the PFD Royalty platform, detailing how processes are configured in the Backend (Admin Portal) and how they are experienced by supporters on the Frontend (Landing Site).

The workflows described here perfectly blend our architectural domain model (Controllers, DB schema) with our Agile User Stories.

---

## 1. Polls (Match & Event Polls)

### Backend (Admin Experience)
To activate a "Match Outcome" or "Man of the Match" poll, the Admin must first ensure the foundational Reference Data is prepared. Because all points must be tied to auditable events, polls cannot exist in a vacuum.

**Prerequisites & Setup:**
1.  **Reference Data Preparation:** Ensure the `Sport`, `League`, `Season`, and `Team` records exist (e.g., Football -> Super Lig -> 2025/2026 -> Our Club).
2.  **Fixture Creation:** The specific Match `Fixture` must be imported or created. The poll will be linked directly to this `FixtureId`.
3.  **Poll Creation (UI-US-014):** Navigate to the **Match Polls** dashboard. Create a new poll, link it to the Fixture, and define the `PollOptions` (e.g., Player A, Player B, Player C).
4.  **Campaign Rules (UI-US-012):** Ensure a `PointRule` is active that rewards "Poll Participation" or "Correct Prediction".

**Monitoring & Closing:**
Once the fixture is complete, the Admin logs in, updates the `Fixture.HomeTeamScore` / `Fixture.AwayTeamScore`, and closes the poll. The system's `usp_AwardPoints` engine evaluates the votes and securely credits the members' Points Ledger.

### Frontend (Fan Experience)
**Participation (UI-US-005):** 
Fans log into the Landing site. If the Fixture kickoff time has not yet passed (`UtcNow < Fixture.KickoffUtc`), the poll appears on their dashboard.
1.  The Fan clicks on their chosen `PollOption`.
2.  They click "Submit Vote".
3.  The system records a `PollResponse`.
4.  **Social Sharing (UI-US-007):** After voting, the fan is prompted to share their participation via a generated social share artifact to drive organic platform growth.

---

## 2. Elections (Club Offices)

The Election module (managed by `ElectionsController` and `ElectionCandidatesController`) is a specialized Campaign type with strict governance rules. It does not award loyalty points by default; it strictly manages secure voting.

### Backend (Admin Experience)
**Prerequisites & Setup:**
1.  **Campaign Creation (UI-US-015A):** The Admin navigates to Campaigns and creates a new Campaign with `CampaignType = Election`. They define the specific office title, the nomination window, and the strict voting window timeframe.
2.  **Candidate Nomination (UI-US-015B):** The Admin navigates to **Election Candidates** and links existing eligible members as official candidates for the ballot.

**On-Site Manual Voting (UI-US-015C):**
*The election process is hybrid; it supports both online and physical on-site voting.*
1.  **Eligible Voter Report:** On election day, the On-Site Election Admin opens the "Güncel Seçmen Listesi" (Eligible Voter Report).
2.  **Real-Time Sync:** This list automatically filters for active, paid members. If a member casts a vote online from home, they immediately disappear from this on-site list.
3.  **Manual Check-In:** When a member arrives physically, the Admin verifies their ID card, clicks the "Mark as Voted On-Site" button next to their name, and issues them a physical ballot. This immediately prevents them from logging into the Landing site and voting twice.
4.  **Certification:** Once the voting window closes, the system blocks duplicate votes and the Admin pushes the "Certify Results" button to publish the final tally.

### Frontend (Member Experience)
**Voting (UI-US-005A & API-US-013A):**
1.  Only users with an active `Membership` status (not standard "Fans") will see the Election module on the Landing site.
2.  During the active voting window, the Member views the certified Candidate list.
3.  They cast a single secure `ElectionVote`.
4.  If they try to vote again, or if they already voted manually at the on-site polling station, the API actively blocks the request.
5.  After certification, the final tally is published to the public dashboard.

---

## 3. General Fan Activities & Loyalty Points

### Backend (Admin Experience)
**Prerequisites & Setup:**
1.  **Activity Definition (UC-00A):** Admins define generic non-match events like "Fan Meeting", "Donation Drive", or "Picnic" using the `ActivitiesController`.
2.  **Session Setup:** They create an `ActivitySession` with a date and `Venue`.
3.  **QR/Card Entry (UI-US-011):** At the event, staff use the platform to scan Fan QR Codes or Fan Cards to generate `AttendanceEvent` or `AccessEvent` logs.

### Frontend (Fan Experience)
**Earning & Tracking (UI-US-003 & UI-US-006):**
1.  Fans attend the event and scan their QR code on the Landing site.
2.  The backend evaluates the `PointRule` and generates an immutable `PointsLedgerEntry`.
3.  The Fan logs in and checks their **Points Ledger** to see a complete, auditable history of how they earned their points, moving them up the Global Leaderboard.
