# API User Stories (PFD_RoyaltyandCampaigns)

## Authentication
- API-US-001: As a UI client, I can validate admin credentials via API.
- API-US-002: As a UI client, failed auth returns clear errors and does not leak sensitive details.

## Fan and Membership Domain
- API-US-003: As a UI client, I can fetch paginated fan lists and single fan details.
- API-US-004: As a UI client, I can create and update fan records and membership status data.
- API-US-005: As an operator, I can import fan profiles and membership payments with row-level result logs.

## Event and Points Domain
- API-US-006: As a UI client, I can validate card or QR entry and register access events.
- API-US-007: As a UI client, I can register purchases, attendance, referrals, and other point earning events.
- API-US-008: As the system, I can convert qualifying activities into points based on active rules.
- API-US-009: As an operator, I can query points ledger history and balances.

## Poll and Campaign Domain
- API-US-010: As a UI client, I can create polls, submit responses, and close polls.
- API-US-011: As a UI client, I can create campaigns and retrieve campaign scoring details.
- API-US-012: As the campaign engine, I can recalculate scores from qualifying events and date windows.
- API-US-013: As a UI client, I can retrieve leaderboard rankings and snapshots.
- API-US-013A: As a UI client, I can create election campaigns, nominate candidates, and submit member votes.
- API-US-013B: As the system, I can block ineligible or duplicate election votes and return a certified tally.

## Contract Stability
- API-US-014: As an operator, contract changes are versioned and documented.
- API-US-015: As a UI client, validation failures are actionable and consistent.
