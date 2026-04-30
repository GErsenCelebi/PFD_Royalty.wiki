# ERD Update Playbook (PFD_RoyaltyandCampaigns)

## When Starting This Project
1. Confirm fan loyalty and campaigns ERD from the approved use cases.
2. Map ERD entities to admin resources.
3. Map each resource to API endpoints and campaign engine responsibilities.
4. Define field-level validation, display formatting, and import mapping rules.
5. Review DB object inventory: tables, indexes, views, procedures, and audit needs.
6. Run contract and acceptance smoke planning review.

## ERD-to-Admin Mapping Template
- Entity Name:
- Admin Resource Name:
- Primary Key Field:
- List Fields:
- Create/Edit Fields:
- Related Child Resources:
- API Endpoints:
- Campaign Qualification Impact:
- Mapper Rules:

## Initial ERD Entity Set
- Sport
- League
- Season
- Team
- Venue
- Fixture
- FixtureParticipant
- ActivityType
- Activity
- ActivitySession
- Fan
- FanProfile
- Membership
- FanCard
- FanQrCode
- FanHouse
- AccessEvent
- AttendanceEvent
- Purchase
- PurchaseLine
- Referral
- FanActivityEvent
- PointEventType
- PointRuleScope
- PointRule
- PointEarningEvent
- PointsLedgerEntry
- Poll
- PollOption
- PollResponse
- Campaign
- CampaignActivity
- CampaignRule
- CampaignParticipant
- CampaignScoreEntry
- ElectionCandidate
- ElectionVote
- ElectionResultCertification
- LeaderboardSnapshot
- ImportBatch
- ImportBatchRow
- SocialShareTemplate
- SocialShareEvent
- AdminUser
- Role
- UserRole
- AuditLog

## Core Modeling Rules
- Every points-producing business action must become a source event row before points are awarded.
- A source event may reference a fixture, an activity session, a purchase, a referral, or another auditable context.
- Point rules must be data-driven and scoped so new activity types can be added without schema redesign.
- Campaign scoring must read qualifying events or ledger rows, not overwrite the source event history.
- Election campaigns must link candidates to existing fan or member records and enforce one vote per eligible member for each election office.
- Attendance is a generic concept and must support both match attendance and non-match activity attendance.

## Contract Change Checklist
- Any renamed keys?
- Any new point event types?
- Any new activity types?
- Any changes to qualification logic?
- Any date or time format changes?
- Any new required fan identity fields?
- Any import protocol changes?
- Any leaderboard sorting rule changes?
- Any election eligibility, nomination, or certification rule changes?

## Regression Checklist
- Login still works.
- Protected routes still block unauthenticated access.
- Fan, membership, fixture, activity, and import flows still succeed.
- Event capture still creates auditable source rows.
- Points ledger still balances correctly.
- Campaign recalculation still produces expected ranking order.
- Poll closing and submission rules still function.
- Election nomination, vote submission, and certification rules still function.
