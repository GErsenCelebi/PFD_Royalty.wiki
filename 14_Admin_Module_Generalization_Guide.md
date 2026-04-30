# Admin Module Generalization Guide (PFD_RoyaltyandCampaigns)

## Goal
Reuse the same React admin shell and login pattern used in IstanbulApart while replacing domain resources and workflows for the royalty and campaigns domain.

## Stable Layer (Do Not Rebuild Each Project)
- Admin layout, menu, dashboard shell
- Login page and auth bootstrap flow
- Shared data-provider abstraction and error handling
- Shared form, list, validation, and i18n wiring

## Variable Layer (Project-Specific)
- Fan, membership, event, poll, campaign, and leaderboard entities
- Election candidate, vote, and certification resources when campaign type is Election
- Admin menu/resource registry
- API endpoint names and field mappings
- Point rules, campaign rules, import rules, and business validations

## Suggested Resource Set
- Fans
- Memberships
- Import Batches
- Fan Houses
- Access Events
- Purchases
- Attendance Events
- Referrals
- Point Event Types
- Point Rules
- Points Ledger
- Polls
- Campaigns
- Election Candidates
- Leaderboards
- Share Templates
- Admin Users

## Done Criteria
- New project can onboard by updating ERD mapping resource registry and endpoint contracts.
- Login and auth flow remain unchanged.
- Core admin CRUD and operational workflows pass acceptance smoke tests.
