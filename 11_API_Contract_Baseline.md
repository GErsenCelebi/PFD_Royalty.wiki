# API Contract Baseline (PFD_RoyaltyandCampaigns)

## Base URL Pattern
- https://<host>/api

## Authentication
- POST /Auth/login
- Request: username, password
- Response baseline: userId, username, displayName, 
ole, permissions, message, optional token or session fields

## Sports and Fixture Resources
- GET /Sports
- GET /Leagues
- GET /Seasons
- GET /Teams
- GET /Fixtures?leagueId=...&seasonId=...&teamId=...
- POST /Imports/fixtures

## Fan and Membership Resources
- GET /Fans?range=[start,end]&filter=...
- GET /Fans/{id}
- POST /Fans
- PUT /Fans/{id}
- GET /Memberships/{fanId}
- POST /Imports/fans
- POST /Imports/memberships

## Access and Event Resources
- POST /Access/validate
- POST /Access/events
- POST /Purchases
- POST /AttendanceEvents
- POST /Referrals
- POST /PointEvents
- GET /PointsLedger/fan/{fanId}
- GET /PointsBalance/fan/{fanId}

## Poll and Campaign Resources
- GET /Polls
- POST /Polls
- POST /Polls/{id}/responses
- POST /Polls/{id}/close
- GET /Campaigns
- POST /Campaigns
- PUT /Campaigns/{id}
- POST /Campaigns/{id}/recalculate
- GET /Campaigns/{id}/leaderboard
- GET /Campaigns/{id}/candidates
- POST /Campaigns/{id}/candidates
- PUT /Campaigns/{id}/candidates/{candidateId}
- POST /Campaigns/{id}/votes
- GET /Campaigns/{id}/results
- POST /Campaigns/{id}/certify

## Reporting and Sharing Resources
- GET /Dashboard/summary
- GET /Leaderboards/{campaignId}
- POST /Leaderboards/{campaignId}/snapshot
- POST /Sharing/preview

## Contract Rules
- Stable id fields are mandatory.
- Fan, event, and campaign payloads use documented date and time formats.
- Campaign payloads support `campaignType`, `nominationStartUtc`, `nominationEndUtc`, `votingStartUtc`, `votingEndUtc`, `officeTitle`, and election eligibility flags when type is `Election`.
- Error responses include readable messages and validation details.
- Import endpoints return batch ids and row-level result summaries.
- Balance and ranking endpoints must be traceable to source events or score entries.
- Election vote and result endpoints must be traceable to candidate, voter eligibility decision, immutable vote record, and certification log.

