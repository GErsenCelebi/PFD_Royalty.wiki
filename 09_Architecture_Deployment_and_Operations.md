# Architecture, Deployment, and Operations (PFD_RoyaltyandCampaigns — v2.0)

**Last Updated:** December 2026 (`v2.0` Production Architecture)

## Production Runtime Stack

* **Backend API & Unified Host (`apps/PFDRoyalty.Api`):** ASP.NET Core Web API (`.NET 10.0`), Entity Framework Core 10.0, Swashbuckle 10.0 (`PFDRoyalty.Api.csproj`).
* **Public Supporter Portal (`apps/PFDRoyalty.Landing`):** React 19.1, TypeScript 5.9, Vite 7.1, React Router 7.8 — built into `PFDRoyalty.Api/wwwroot/`.
* **Admin Operations Console (`apps/PFDRoyalty.Admin`):** React 19.1, React-Admin 5.14, MUI 9.0, TypeScript 5.9, Vite 7.1 — built into `PFDRoyalty.Api/wwwroot/admin/`.
* **Database:** Microsoft SQL Server 2022 (`ApplicationDbContext` + migration scripts under `database/migrations/`).

## Solution & Single-Site Deployment Architecture

`PFDRoyalty.Api` acts as the unified single-site host serving the API, the bilingual Supporter Portal (`/`), and the Admin Portal (`/admin`) from a single IIS / Kestrel origin:

* **MSBuild SPA Build Pipeline (`PFDRoyalty.Api.csproj`):**
  * `<StaticWebAssetsEnabled>false</StaticWebAssetsEnabled>` prevents `.NET` compression/hash collisions during SPA rebuilds.
  * Target `BuildSpaTarget` (`BeforeBuild;ComputeFilesToPublish`) runs `npm run build` in `PFDRoyalty.Landing` and `PFDRoyalty.Admin`, copies output into `wwwroot/` and `wwwroot/admin/`, and refreshes MSBuild `Content` items with `CopyToPublishDirectory="PreserveNewest"`.
  * Published via WebDeploy to IIS hosting without nested `wwwroot` path corruption.

## Logical Architecture & Module Responsibilities

* **`PFDRoyalty.Landing` (Public Supporter UI):** Bilingual `EN/TR` experience covering `Home`, `Match Centre`, `Polls`, `Leaderboards`, `Election` (`Candidates`, `Ballot Verification`, `Vote`, `Results`), and `Community` (`/taxonomy`).
* **`PFDRoyalty.Admin` (Operations Console):** 21+ modules grouped across **Engagement**, **Elections**, **Reference Data**, **Operations**, and **Administration**, plus specialized consoles: `Observer Zero-Check`, `On-Site Votes & Check-In`, `Live Turnout Monitor`, and `Election Vote Audit Logs`.
* **`PFDRoyalty.Api` Controllers & Security Services:**
  * `XssProtectionMiddleware.cs` & `InputSanitizer.cs`: Perimeter payload validation & strict CSP / `X-Frame-Options` / `nosniff` security headers.
  * `AuthController.cs`, `AuthSecurity.cs`, `PasswordSecurity.cs`: PBKDF2-SHA256 credential hashing, `MustChangePassword`, HMAC-SHA256 tokens, single active session enforcement, and isolated `Observer` login.
  * `ElectionsController.cs` & `BallotSecurityService.cs`: Dual-ledger secret ballot (`ElectionParticipationRoll` with AES-256-CBC encrypted codes vs. anonymized `ElectionVotes` with `FanId = NULL`, `MembershipId = NULL`, `EncryptedBallot`, and $\pm 30\text{s}$ jitter), hybrid `OnSite` check-in under `IsolationLevel.Serializable`, signed `ElectionVoteAuditLogs`, `ZeroCount`/`FinalTally` observer seals, and Golden Equation `Certify` gate.
  * `PollScoringService.cs` & Engagement Controllers: Idempotent post-match scoring, declarative `CampaignRules`, `Activities`/`ActivitySessions`/`AttendanceEvents`, `MemberPoints` ledger, and `Leaderboards`.
  * `Program.cs` Startup Hardening: Automated enforcement dropping legacy `ElectionVotes` voter indexes, running `EncryptExistingParticipationCodesAsync`, and decorrelating historical timestamps.

## Production Smoke & Election-Readiness Checklist

* Admin login (`/api/auth/login`), Fan login (`/api/auth/fan-login`), and Observer login (`/api/auth/observer-login`) succeed with single-session tracking active.
* CSP and security response headers are present on all HTTP responses.
* Bulk fan/membership/fixture imports produce auditable `ImportBatch` / import summaries.
* Match polls lock at kickoff and `PollScoringService` awards points idempotently when scores are entered.
* Election pre-poll `GET /api/Elections/{id}/zero-check` confirms `ballotCount = 0`, `participationCount = 0`, and signed `ZeroCount` Form-01 observer seals.
* Online voting and On-Site check-in enforce `HTTP 409 Conflict` across channels under `IsolationLevel.Serializable`.
* `Live Turnout Monitor` shows `Online + OnSite == Vault` (`DENGELİ / BALANCED`).
* `POST /api/Elections/{id}/certify` validates Golden Reconciliation + `ZeroCount` + `FinalTally` signatures before transitioning campaign status to `Certified`.
