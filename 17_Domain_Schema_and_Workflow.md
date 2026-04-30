# Domain Schema and Workflow (PFD_RoyaltyandCampaigns)

## Design Principle
All royalty point outcomes must originate from auditable source events. A source event may come from a match, a fan activity, a purchase, a referral, a poll, or another approved club interaction.

## Core Entity Groups
- Context masters: Sport, League, Season, Team, Venue, Fixture, ActivityType, Activity, ActivitySession
- Fan masters: Fan, FanProfile, Membership, FanCard, FanQrCode
- Source events: AccessEvent, AttendanceEvent, Purchase, PurchaseLine, Referral, FanActivityEvent, PollResponse, ElectionVote
- Points model: PointEventType, PointRuleScope, PointRule, PointEarningEvent, PointsLedgerEntry
- Campaign model: Campaign, CampaignActivity, CampaignRule, CampaignParticipant, CampaignScoreEntry, ElectionCandidate, ElectionResultCertification, LeaderboardSnapshot
- Governance: ImportBatch, ImportBatchRow, AdminUser, Role, UserRole, AuditLog

## Workflow 1 Match-Based Points
1. Import fixture schedule.
2. Define a poll against a fixture using `Poll.FixtureId`.
3. Add multiple `PollOption` rows for the poll.
4. Accept one `PollVote` per fan while `UtcNow < Fixture.KickoffUtc`.
5. Update `Fixture.HomeTeamScore` and `Fixture.AwayTeamScore` after the match.
6. Evaluate winning poll option against submitted votes.
7. Write `MemberPoint` ledger entries.
8. Let campaign engine consume qualifying point events.

## Workflow 2 Non-Match Fan Activity Points
1. Define activity type such as picnic, meeting, competition, donation, or seminar.
2. Create activity and session.
3. Register participation or contribution as a source event.
4. Evaluate active point rules for the activity type.
5. Write points ledger entry.
6. Let campaign engine consume qualifying event or ledger row.

## Workflow 3 Purchase-Based Points
1. Register purchase.
2. Create purchase-linked source event.
3. Evaluate active spend rule.
4. Write points ledger entry.
5. Score eligible campaigns.

## Workflow 4 Referral-Based Points
1. Create referral relationship.
2. Validate referred fan membership completion or other success criteria.
3. Create qualifying source event.
4. Evaluate active referral rule.
5. Write points ledger entry.
6. Score eligible campaigns.

## Workflow 5 Election Campaign Voting
1. Create campaign with `CampaignType = Election`.
2. Configure office title, nomination window, voting window, and eligibility rules.
3. Register candidate nominations linked to existing fan or membership records.
4. Validate candidate eligibility and publish final ballot.
5. Accept one vote per eligible member during the voting window.
6. Write immutable election vote row and audit log entry.
7. Tally votes and certify final result.
8. If participation or outcome grants points, emit `MemberPoint` ledger entries via evaluation.

## Workflow 6 Fan Meeting / Event Participation
1. Create `Activity` and `ActivitySession`.
2. Register fan attendance via `AttendanceEvent`.
3. Validate attendance source and participation window.
4. Evaluate active point rules.
5. Write `MemberPoint` ledger entries.
6. Let campaign engine consume qualifying point events.

## Accuracy Rules
- Never calculate points directly from UI screens.
- Never store only totals without the underlying event history.
- Never couple campaign score storage to the original source event tables.
- Always allow event context to be either fixture-based or generic activity-based.
- Never model a governed club election as only a generic poll option list without candidate and voter eligibility records.
- Match prediction polls must use `FixtureId`, `PollOption`, and `PollVote`.
- Supporter points should be stored as ledger rows such as `MemberPoint`, not only as mutable totals.

## Phase 2 DB Guidance
- Use foreign keys from source events to fixture or activity session when applicable.
- Keep nullable context references where one event type does not need all context dimensions.
- Add indexes on fan, event date, campaign window, fixture, activity session, and membership status fields.
- Add unique constraints on election office plus voter plus campaign where only one vote is allowed, and indexes on candidate, campaign, and certification status fields.
