# UI Feature Catalog (PFD_RoyaltyandCampaigns — v2.0)

## UI-F01 Public Fan Identity and Profile
- Multi-identifier supporter sign-in (`Username`, `Email`, or `MEM-` Membership Number).
- Mandatory password reset (`MustChangePassword`) modal enforced prior to portal voting access.
- Single active session handling and profile view with membership tier/status and Loyalty Points balance.

## UI-F02 Public Leaderboard and Ranking Experience
- Global and campaign leaderboard pages (`/leaderboards`).
- Supporter ranking cards and season/campaign filtering.

## UI-F03 Match Centre & Poll Participation Experience
- Match Centre (`/match-centre`) displaying upcoming and completed fixtures across leagues and seasons.
- Match prediction and poll response UI (`/polls`) with kickoff lock (`UtcNow < KickoffUtc`) and post-match scored states.

## UI-F03A Election Voting & Self-Audit Verification Experience
- Supporter Election portal (`/election`, `/election/candidates`, `/election/vote`, `/election/results`) gated to active, eligible members.
- Candidate showcase cards (photo, tagline, introduction, social links), 1-click **"Insert My Assigned Ballot"** (`ELEC-XXXX-XXXX`), interim result blackout during active voting, and final certified tally view.
- Public & Private Ballot Verification screen (`/election/verify`) allowing voters to confirm participation inclusion (`verify-receipt`) and sealed vault integrity (`ballot-vote`) without exposing identity.

## UI-F04 Social Sharing Experience
- Generated share artifacts for poll predictions, campaign participation, and leaderboard rankings.

## UI-F05 Community Chapter Taxonomy & Activity History
- Chapter Taxonomy page (`/taxonomy`) presenting club governance and community structure.
- Activity, attendance, purchase, referral, and `MemberPoints` audit history.

## ADMIN-F01 Admin Authentication & Observer Isolation
- Admin login console (`/admin`) with PBKDF2-SHA256 verification and Single Active Session enforcement.
- Dedicated **Independent Observer Authentication Modal** inside `Observer Zero-Check` connecting to `/api/auth/observer-login`.

## ADMIN-F02 Admin Core Layout (React-Admin 5 + MUI 9)
- Unified admin shell grouped into five sections: **Engagement**, **Elections**, **Reference Data**, **Operations**, and **Administration**.

## ADMIN-F03 Fan, Membership & User Management
- Manage `Members` (`Fans`), statutory `Memberships` (`Active`, `Tier`, `ValidUntil`, `IsEligibleToVote`), and RBAC `Admin Users` (`SuperAdmin`, `DeskWorker`, `ElectionObserver`).

## ADMIN-F04 Import Operations
- CSV/Excel imports for member rosters, membership payments, and sports schedules (`Süper Lig`, `UEFA Champions League 2026/27`) with `ImportBatch` validation summaries.

## ADMIN-F05 Reference Data & Access Operations
- Complete hierarchy for `Sports`, `Leagues`, `Seasons`, `Teams`, `Venues`, `Fixtures`, and `Fixture Participants`.
- QR/Card/Turnstile attendance scanning and `Attendance Events` logs (`Turnstile`, `Admin`).

## ADMIN-F06 Activities & Events Management
- Non-match community `Activities` (`Picnic`, `Meeting`, `Competition`, `Seminar`) and scheduled `Activity Sessions`.

## ADMIN-F07 Points and Rules Management
- Declarative `Campaign Rules` (`Attendance`, `Purchase`, `Poll`, `Referral`), immutable `Royalty Points` (`MemberPoints`) audit ledger, and read-only `Points Ledger` (`Leaderboards`).

## ADMIN-F08 Poll & Campaign Management
- `Match Polls` creation, fixture linking, option setup, and automatic post-match scoring via `PollScoringService`.
- `Campaigns` management covering both engagement campaigns and `Election` campaigns with live-voting mutability lock enforcement.

## ADMIN-F09 Election Governance, Hybrid Operations & Monitoring Suite
- **Election Candidates:** Nomination, approval/withdrawal, ballot `SortOrder`, and media/social metadata.
- **Observer Zero-Check (`ElectionZeroCheck.tsx`):** Pre-election `Form-01` zero-count audit (`ballotCount = 0`, `participationCount = 0`) and immutable multi-party cryptographic signature capture.
- **On-Site Votes & Check-In (`EligibleVoterListStable.tsx`):** Real-time filtered eligible voter roll (`Güncel Seçmen Listesi`) for in-person physical check-in and double-vote locking.
- **Live Turnout Monitor (`ElectionTurnoutMonitor.tsx`):** Real-time dashboard showing `Toplam Katılım`, `Online Kanal`, `Sandık / Fiziki Masa`, and Golden Equation status (`DENGELİ / BALANCED`).
- **Election Votes (`ElectionVoteListStable.tsx`):** Sealed vault ballot monitor with voter identity redacted (`FanId = NULL`, `MembershipId = NULL`).
- **Election Vote Audit Logs (`ElectionVoteAuditMonitor.tsx`):** Real-time inspection and mathematical verification of HMAC-SHA256 vote audit records.

## UI-F06 Localization Framework
- Instant `EN` / `TR` bilingual switching across the Supporter Portal (`PFDRoyalty.Landing`) and localized election audit terminology in `/admin`.
