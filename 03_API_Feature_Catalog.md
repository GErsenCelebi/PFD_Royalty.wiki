# API Feature Catalog (PFD_RoyaltyandCampaigns)

## API-F01 Authentication and Admin Identity Service
- Admin login and session/token issuance.
- Role and permission payload for admin resource authorization.

## API-F02 Fan Master and Membership Service
- Fan CRUD and query operations.
- Membership status retrieval and update semantics.
- External identity linkage with ExternalFanID.

## API-F03 Import and Synchronization Service
- Fan profile import from CSV, TXT, JSON.
- Membership payment import from CSV, TXT, JSON.
- Batch validation, error logging, duplicate detection, and idempotency support.

## API-F03A Sports Schedule Import and Fixture Service
- League, season, team, venue, and fixture master data.
- Schedule import from approved external sources.
- Fixture query endpoints for attendance, polls, and campaign qualification.

## API-F03B Generic Activity Definition and Scheduling Service
- Activity type catalog for picnic, meeting, competition, donation, seminar, and future fan club events.
- Activity and session setup with venue, date window, status, and optional capacity.
- Activity query endpoints for participation, points, and campaign qualification.

## API-F04 Access and Attendance Event Service
- Card/QR validation endpoint.
- Access event logging.
- Attendance registration for matches or defined activities.

## API-F05 Purchase and Activity Service
- Purchase registration linked to fan, venue, and amount.
- Referral registration and qualification workflow.
- Generic fan activity event ingestion linked to fixture or activity session when relevant.

## API-F06 Loyalty Points Engine Service
- Configurable point rules.
- Rule scopes by event type, activity type, campaign, season, team, or venue.
- Points award, adjustment, reversal, and ledger history.
- Balance computation and explanation payloads.

## API-F07 Poll Management Service
- Poll create/read/update/close.
- Poll option and response management.
- Prediction locking by closing time.
- Optional linkage to fixture or activity context.

## API-F08 Campaign Engine Integration Service
- Campaign create/read/update and state transitions.
- Qualifying rule definitions and scoring weight configuration.
- Campaign participation, score calculation, and ranking retrieval.
- Campaign type support for score-based campaigns and election campaigns.
- Election campaign lifecycle with nomination window, voting window, tallying, and certification.

## API-F08A Election Candidate and Vote Service
- Candidate nomination linked to existing fan and membership records.
- Voter eligibility validation based on active membership and campaign window rules.
- One-vote-per-member enforcement, vote audit history, tally query, and certified result payloads.

## API-F09 Leaderboard and Sharing Service
- Leaderboard queries by campaign, date range, fan segment, sport, league, fixture, or activity.
- Snapshot generation and social sharing payload endpoints.

## API-F10 Reporting and Dashboard Service
- Admin dashboard counters for membership, participation, campaign activity, imports, and activity performance.
- Domain summaries for operations and campaign effectiveness.

## API-F11 Error, Validation, and Audit Contract
- Consistent validation payloads.
- Audit trail on critical admin actions and recalculation operations.

## API-F12 Security and Configuration Baseline
- Environment-based secrets.
- No hardcoded credentials.
- Rate limiting and secure integration configuration assumptions.
