# Use Cases and Domain Validation (PFD_RoyaltyandCampaigns)

## Purpose
Capture business use cases and validate that the planned domain model, workflows, and DB objects can support them without structural redesign.

## Domain Validation Rule
Each new use case should be checked against:
- source event or transaction
- qualifying rule definition
- points ledger impact
- campaign impact
- leaderboard impact
- audit and exception handling

## UC-00 League and Match Schedule Import
- Actors: Admin, System, External Sports Schedule Source
- Trigger: New season setup or fixture refresh is needed.
- Preconditions: League, team, and approved source mapping are defined.
- Workflow: Import schedule source -> create or update league, season, team, venue, and fixture records -> expose fixtures to attendance, poll, and campaign modules.
- Core Entities: Sport, League, Season, Team, Venue, Fixture.
- Validation Result: Supported by current design.

## UC-00A Generic Fan Activity Setup
- Actors: Admin
- Trigger: A non-match fan activity such as picnic, meeting, competition, donation drive, seminar, or community event must be created.
- Preconditions: Activity type catalog exists.
- Workflow: Create activity -> define session/date/venue -> publish participation rules -> expose to admin and public workflows.
- Core Entities: ActivityType, Activity, ActivitySession, Venue.
- Validation Result: Supported by current design.

## UC-01 Membership Payment Import
- Actors: Admin, External Fan System
- Trigger: Payment file is received from external system.
- Preconditions: Import format and matching keys are defined.
- Workflow: Upload file -> validate rows -> match fan -> activate or renew membership -> log batch results.
- Core Entities: Fan, Membership, ImportBatch, ImportBatchRow.
- DB Objects Needed: membership tables, import batch tables, current membership view.
- Validation Result: Supported by current design.

## UC-02 Fan Profile Import and Synchronization
- Actors: Admin, External Fan System
- Trigger: Profile file export is received.
- Preconditions: ExternalFanID mapping rules exist.
- Workflow: Upload profile file -> validate rows -> create or update fan -> log results.
- Core Entities: Fan, ImportBatch, ImportBatchRow.
- Validation Result: Supported by current design.

## UC-03 Fan House Entry by Card or QR
- Actors: Fan, Staff, System
- Trigger: Fan card or QR is scanned at entry.
- Preconditions: Fan exists and membership validation rules are active.
- Workflow: Scan identity -> validate fan and membership -> allow or reject entry -> record access event.
- Core Entities: Fan, Membership, FanCard, FanQrCode, FanHouse, AccessEvent.
- Points Impact: Optional, if access or attendance should award points.
- Campaign Impact: Eligible if a campaign qualifies entry or attendance events.
- Validation Result: Supported by current design.

## UC-04 Purchase Earns Points
- Actors: Cashier, Fan, System
- Trigger: Fan makes purchase in fan house.
- Preconditions: Purchase capture endpoint and active point rule exist.
- Workflow: Register purchase -> create point earning event -> evaluate rule -> create points ledger row.
- Core Entities: Purchase, PointEarningEvent, PointRule, PointsLedgerEntry.
- Campaign Impact: Purchase event or derived ledger entry may qualify for campaign scoring.
- Validation Result: Supported by current design.

## UC-05 Match Attendance Earns Points
- Actors: Fan, Staff, System
- Trigger: Attendance at match or event is registered.
- Preconditions: Attendance event type and rule exist.
- Workflow: Register attendance -> link to fixture -> evaluate points rule -> create ledger entry -> optionally score campaign.
- Core Entities: Fixture, AttendanceEvent, PointEventType, PointRule, PointsLedgerEntry.
- Campaign Impact: Campaign can qualify on attendance count, specific event attendance, or attendance points.
- Validation Result: Supported by current design.

## UC-05A Fan Activity Attendance Earns Points
- Actors: Fan, Admin, System
- Trigger: Fan attends a club activity such as picnic, meeting, competition, seminar, or community event.
- Preconditions: Activity session and rule exist.
- Workflow: Register participation -> link to activity session -> evaluate points rule -> create ledger entry -> optionally score campaign.
- Core Entities: Activity, ActivitySession, FanActivityEvent, PointRule, PointsLedgerEntry.
- Campaign Impact: Campaign can qualify on participation count, activity type, or activity points.
- Validation Result: Supported by current design.

## UC-05B Donation or Community Support Earns Points
- Actors: Fan, Admin, System
- Trigger: Fan contributes to a donation or community support activity recognized by the club.
- Preconditions: Donation activity type and qualification rule exist.
- Workflow: Record donation-related activity event -> validate eligibility -> evaluate rule -> create ledger entry.
- Core Entities: ActivityType, ActivitySession, FanActivityEvent, PointRule, PointsLedgerEntry.
- Campaign Impact: Campaign can reward donation participation or donation tiers.
- Validation Result: Supported by current design.

## UC-06 Refer a New Member and Earn Points
- Actors: Existing Fan, Referred Fan, Admin, System
- Trigger: New member joins using an existing fan reference.
- Preconditions: Referral capture model and qualification rule exist.
- Workflow: Create referral link -> referred fan completes membership -> system checks qualification -> award points to referring fan.
- Core Entities: Referral, Fan, Membership, PointRule, PointsLedgerEntry.
- Campaign Impact: Campaign can reward successful referrals during campaign period.
- Validation Result: Supported by current design.

## UC-07 Poll Participation Earns Points
- Actors: Fan, Admin, System
- Trigger: Fan submits poll response before close time, optionally against a scheduled fixture or activity context.
- Preconditions: Poll exists and is open.
- Workflow: Submit response -> validate cutoff -> record response -> optionally award participation points.
- Core Entities: Fixture, Activity, Poll, PollOption, PollResponse, PointRule, PointsLedgerEntry.
- Campaign Impact: Campaign can reward poll participation or correct predictions.
- Validation Result: Supported by current design.

## UC-08 Campaign Based on Multiple Activities
- Actors: Admin, System, Fan
- Trigger: Admin creates campaign covering multiple activity types.
- Preconditions: Campaign rule model supports multiple qualifying event types and weighting.
- Workflow: Define campaign -> configure start/end date -> define qualifying activities and weights -> run calculation.
- Core Entities: Campaign, CampaignActivity, CampaignRule, CampaignScoreEntry.
- Examples: purchases plus attendance plus referrals plus donation activities.
- Validation Result: Supported by current design.

## UC-08A Election Campaign for Club President
- Actors: Admin, Eligible Member, System
- Trigger: Club opens a president election campaign.
- Preconditions: Campaign type supports Election, active membership eligibility rule is defined, and office/title is configured.
- Workflow: Create election campaign -> set nomination start/end -> nominate members as candidates -> validate candidate eligibility -> set voting start/end -> member submits one vote -> validate eligibility and duplicate-vote rule -> tally votes -> certify and publish result.
- Core Entities: Campaign, Membership, ElectionCandidate, ElectionVote, ElectionResultCertification.
- Points Impact: None by default. Election campaigns do not award loyalty points unless explicitly configured for participation analytics.
- Campaign Impact: Election campaign uses campaign lifecycle and audit model but replaces score ranking logic with vote tallying and certified winner determination.
- Validation Result: Supported with election campaign feature extension.

## UC-09 Leaderboard Publication
- Actors: Fan, Admin, System
- Trigger: Leaderboard is requested or snapshot is published.
- Preconditions: Campaign scores exist.
- Workflow: Query ordered scores -> return ranking -> optionally save snapshot for sharing and audit.
- Core Entities: CampaignScoreEntry, LeaderboardSnapshot.
- Validation Result: Supported by current design.

## UC-10 Social Sharing of Ranking or Poll Result
- Actors: Fan, System
- Trigger: Fan selects a share action.
- Preconditions: Share template and allowed payload are defined.
- Workflow: Generate share payload -> return preview or link -> log share event.
- Core Entities: SocialShareTemplate, SocialShareEvent.
- Validation Result: Supported by current design.

## Gap Review for Future Use Cases
- If a new use case introduces a new earning behavior, first decide whether it is:
  - a new source event type
  - a new activity type
  - a new qualification rule
  - a new campaign scoring rule
  - or a new settlement/accounting concept
- If it is only a new source event, activity type, or rule, current design should absorb it without redesign.
- If it introduces office-based voting, candidate nomination, or member eligibility constraints, extend the campaign model with election entities instead of overloading generic poll options.
- If it introduces external reward redemption, sponsor settlement, or wallet accounting, domain extension may be needed.

## Current Design Conclusion
The planned model is suitable for current and near-future royalty use cases, including purchases, match attendance, fan activity attendance, poll participation, referrals, donation drives, community events, and club election campaigns, because points are modeled as auditable event-driven ledger outcomes and campaigns are modeled as configurable orchestrators of qualifying events or election votes rather than owners of the original transaction.
