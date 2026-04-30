# Project Charter and Scope (PFD_RoyaltyandCampaigns)

## Project Goal
Deliver an MVP fan engagement, loyalty, and campaigns platform for sports supporters, using a reusable admin-driven architecture and a modular API/backend design.

## Primary Objectives
- OBJ-01: Maintain verified fan membership data synchronized from an external fan system.
- OBJ-02: Enable card or QR based fan identification for fan house and event participation.
- OBJ-03: Record point-earning activities such as purchases, attendance, poll participation, promotions, referrals, and fan club activities.
- OBJ-04: Allow administrators to define campaigns and campaign rules without code changes.
- OBJ-05: Calculate loyalty points, campaign scores, and leaderboards from auditable event data.
- OBJ-05A: Support election campaigns for club offices with candidate nomination, membership eligibility checks, time-bounded voting, and auditable result publication.
- OBJ-06: Prepare a clean Phase 2 handoff for VS2026, React admin UI, ASP.NET Core API, and SQL Server.

## In-Scope
- Public fan-facing UI baseline for profile, rankings, polls, and share flows.
- Embedded admin site inside the UI solution using the same React admin approach as IstanbulApart.
- Fan master data, membership lifecycle, external profile import, and payment import.
- Access control event capture for QR/card scans.
- Purchase registration and point earning event capture.
- Loyalty points engine and points ledger.
- Poll creation, participation, and scoring support.
- Campaign definitions, qualification rules, ranking logic, and leaderboard outputs.
- Election campaign definitions, candidate nomination, voter eligibility validation, vote tallying, and result publication.
- Social sharing artifact generation requirements.
- Royalty domain ERD, workflow design, DB object inventory, implementation planning documents, and import-ready match schedule reference data.

## Out-of-Scope for MVP
- Native mobile applications.
- Ticketing, e-commerce, or merchandise integrations beyond planned extension notes.
- Real-time complex event streaming architecture.
- Sponsor billing, revenue sharing, or accounting settlement engines.
- Multi-club tenant isolation unless explicitly added later.

## Core Domain Scope
- Fans
- Memberships
- Fan Cards and QR Identities
- Fan Houses
- Access Events
- Purchases
- Sports, Leagues, Seasons, Teams, Venues, and Match Fixtures
- Generic Fan Activities such as picnic, meeting, competition, donation, and community events
- Point Event Types
- Point Earning Events
- Loyalty Points Ledger
- Polls and Poll Responses
- Campaigns and Campaign Rules
- Election Candidates, Votes, and Result Certifications
- Leaderboards and Rankings
- Social Sharing Artifacts
- Admin Users, Roles, and Audit Logs
- External Import Batches and Import Results
- Referral Relationships
- Attendance Events

## Assumed Business Design
- Loyalty points are driven by configurable business events, not only purchases.
- Match fixtures are only one possible event context; non-match fan activities must use the same earning and campaign pipeline.
- Campaigns consume qualifying events or ledger entries; they do not own the original transaction source.
- Election campaigns are a campaign subtype with dedicated candidate and vote records; they do not award loyalty points by default.
- Admin users configure point rules, campaign scopes, poll options, import mappings, leaderboard behavior, and activity definitions.
- One SQL Server database is sufficient for MVP, with modular separation in schema and service design.

## Initial DB Object Inventory
- Master tables: Sports, Leagues, Seasons, Teams, Venues, Fixtures, FixtureParticipants, ActivityTypes, Activities, ActivitySessions, PointEventTypes, PointRuleScopes, Roles.
- Fan and identity tables: Fans, FanProfiles, Memberships, FanCards, FanQrCodes, Referrals.
- Operational event tables: AccessEvents, AttendanceEvents, Purchases, PurchaseLines, FanActivityEvents, PointEarningEvents, PointsLedger, Polls, PollOptions, PollResponses, ElectionVotes, SocialShareEvents.
- Campaign and analytics tables: Campaigns, CampaignActivities, CampaignRules, CampaignParticipants, CampaignScoreEntries, ElectionCandidates, ElectionResultCertifications, LeaderboardSnapshots.
- Integration and governance tables: ImportBatches, ImportBatchRows, MembershipPaymentsImport, SocialShareTemplates, AdminUsers, UserRoles, AuditLogs.
- Views: vw_FanCurrentMembership, vw_FanPointsBalance, vw_CampaignLeaderboardCurrent, vw_PollParticipationSummary, vw_FanEngagementSummary, vw_FixtureSchedule, vw_ActivityParticipationSummary.
- Procedures: usp_ImportFanProfiles, usp_ImportMembershipPayments, usp_ImportFixtures, usp_RegisterPurchase, usp_RegisterAccessEvent, usp_RegisterAttendance, usp_RegisterFanActivityEvent, usp_AwardPoints, usp_RecalculateCampaignScores, usp_ClosePoll, usp_RegisterElectionVote, usp_CertifyElectionResult, usp_GenerateLeaderboardSnapshot.

## Success Metrics
- SM-01: Support at least 10,000 fan records in MVP design.
- SM-02: Every point balance can be traced to source events and rules.
- SM-03: New campaign definitions can be configured without schema redesign.
- SM-04: New use cases such as referrals, match attendance, donation drives, and fan club gatherings can be validated against the domain model without structural rework.
- SM-04A: Election campaigns can be configured with nomination and voting windows, active-member eligibility, and auditable candidate tallies without schema redesign.
- SM-05: Planning pack is complete enough to start Phase 2 solution scaffolding without major requirement ambiguity.
