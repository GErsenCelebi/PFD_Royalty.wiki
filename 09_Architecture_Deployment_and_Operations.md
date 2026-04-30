# Architecture, Deployment, and Operations (PFD_RoyaltyandCampaigns)

## Recommended Runtime
- PFD_RoyaltyandCampaigns_UI: React SPA for public and admin experiences.
- PFD_RoyaltyandCampaigns_API: ASP.NET Core Web API for auth, fan domain, integrations, and points services.
- PFD_RoyaltyandCampaigns_Campaigns: ASP.NET Core worker or API/service module for campaign rule execution and recalculation.
- Database: SQL Server.
- Target implementation environment: Visual Studio 2026.

## Project Split Recommendation
1. PFD_RoyaltyandCampaigns_UI
2. PFD_RoyaltyandCampaigns_API
3. PFD_RoyaltyandCampaigns_Campaigns
4. Database

## Logical Architecture
- UI owns fan-facing pages and embedded admin shell.
- API owns core CRUD, imports, validation, event capture, balances, and contracts.
- Campaigns module owns campaign qualification, scoring, ranking rebuilds, and scheduled recalculations.
- Campaigns module also owns election campaign lifecycle, candidate management rules, vote tallying, and result certification.
- SQL Server stores source transactions, derived scores, and audit logs.

## Data Flow Summary
1. External fan data and payment files are imported through admin workflows.
2. Access, purchase, attendance, referral, and poll events are captured through API endpoints.
3. Points engine evaluates active rules and writes ledger entries.
4. Campaign engine evaluates qualifying rules against events or ledger rows.
5. Campaign engine tallies election votes and certifies results for election campaign types.
6. Leaderboards are produced from campaign score entries and snapshot logic.
7. Public UI reads fan-facing views while admin UI reads operational and configuration views.

## Smoke Checklist
- Admin login works.
- Protected admin routes enforce auth.
- Fan and membership resources work.
- Imports produce auditable batch results.
- Points ledger updates after qualifying events.
- Campaign score recalculation completes successfully.
- Election candidate nomination, vote submission, and result certification succeed with audit logs.
- Leaderboard retrieval is healthy.
- API and DB connectivity are green.
