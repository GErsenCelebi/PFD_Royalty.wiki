# API Feature Catalog (PFD_RoyaltyandCampaigns — v2.0)

## API-F01 Authentication, Password Hardening & Role Isolation (`AuthController`, `AuthSecurity`, `PasswordSecurity`)
- `POST /api/auth/login` (Admin), `POST /api/auth/fan-login` (Member via username, email, or `MEM-` membership number), and `POST /api/auth/observer-login` (Dedicated Independent Observer authentication).
- `POST /api/auth/fan-register`, `POST /api/auth/fan-change-password` (`MustChangePassword` enforcement), `GET /api/auth/validate-session`, and `POST /api/auth/fan-logout`.
- PBKDF2-HMAC-SHA256 (`100,000` rounds, 16-byte salt, constant-time verification), HMAC-SHA256 session tokens, and **Single Active Session Enforcement** via cache + DB `CurrentSessionId`.

## API-F02 Security Perimeter & Sanitizing Middleware (`XssProtectionMiddleware`, `InputSanitizer`)
- Global inspection of query strings (`HTTP 400` on dangerous payloads) and JSON string sanitization (`SanitizedStringJsonConverter`).
- Enforced security response headers: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `X-XSS-Protection`, `Referrer-Policy`, `Permissions-Policy`.

## API-F03 Fan Master, Membership & Bulk Import Services (`FansController`, `MembershipsController`, `ImportsController`)
- Supporter and Membership CRUD with statutory fields (`Status`, `Tier`, `StartDate`, `ValidUntil`, `IsEligibleToVote`).
- Auditable CSV/Excel imports for member rosters, dues payments, and sports fixtures (`ImportBatch` tracking).

## API-F04 Reference Data, Activities & Attendance Services
- Endpoints for `Sports`, `Leagues`, `Seasons`, `Teams`, `Venues`, `Fixtures`, and `FixtureParticipants`.
- Community event management (`ActivitiesController`, `ActivitySessionsController`) and QR/Card/Turnstile capture (`AttendanceEventsController`).

## API-F05 Loyalty Engine, Polls & Leaderboards (`PollsController`, `PollScoringService`, `CampaignRulesController`, `MemberPointsController`, `LeaderboardsController`)
- Declarative `CampaignRules` (`Attendance`, `Purchase`, `Poll`, `Referral`) and immutable `MemberPoints` transactions.
- Automatic idempotent post-match evaluation (`PollScoringService.EvaluateFixtureAsync`) crediting winning `PollPrediction` points without duplication.
- Campaign and global `Leaderboards` endpoints (`GET /api/Campaigns/{id}/leaderboard`).

## API-F06 Secure Constitutional Election Engine (`ElectionsController`, `BallotSecurityService`, `ElectionCandidatesController`, `ElectionVotesController`)
- **Active Ballot & Eligibility:** `GET /api/Elections/active` — enforces membership rules, cutoff date, generates deterministic `ELEC-XXXX-XXXX` code, and redacts live candidate counts (`voteCount = null`) during voting.
- **Secret Ballot Casting (`POST /api/Elections/{id}/votes`):** Atomic split between `ElectionParticipationRoll` (AES-256-CBC encrypted `AuditTrackingCode`) and `ElectionVotes` (`FanId = NULL`, `MembershipId = NULL`, `EncryptedBallot` seal, $\pm 30\text{s} \pm 500\text{ms}$ timestamp jitter). Supports 3-stage idempotent replay (`isIdempotentReplay: true`) and blocks concurrent/duplicate votes (`HTTP 409`).
- **On-Site & Hybrid Desk (`GET /eligible-members`, `POST /on-site-checkin`):** Runs under `IsolationLevel.Serializable` for Admin/Observer operators; prevents cross-channel Online + On-Site double voting (`HTTP 409`).
- **Pre-Poll & Observer Protocol (`GET /zero-check`, `POST /signatures`, `PUT`/`DELETE /signatures/{id}`):** Verifies `ballotCount == 0` and `participationCount == 0`; enforces Observer-only JWTs (`403 ADMIN_CANNOT_SIGN_AS_OBSERVER`), pre-vote `ZeroCount` validation (`ZERO_COUNT_INVALID`), post-close `FinalTally` validation, and immutable append-only signatures (`HTTP 405 SIGNATURES_IMMUTABLE`).
- **Self-Audit & Tamper Detection (`GET /verify-receipt/{code}`, `GET /my-receipt`, `GET /ballot-vote/{code}`):** Strict ownership isolation (`401`/`403`), zero candidate leakage on public verification, and `EncryptedBallot` decryption check raising `TAMPER_DETECTED` on SQL modification.
- **Audit Logs & Reconciliation (`GET /audit-logs`, `GET /audit-verify`, `GET /turnout-roll`, `GET /reconciliation`):** Verifies signed `ElectionVoteAuditLogs` (HMAC-SHA256 signature + SHA-256 log hash) and the Golden Reconciliation Equation (`Roll == Vault`).
- **Certification Gate (`POST /api/Elections/{id}/certify`):** Requires closed status, balanced Golden Equation (`HTTP 422 CERTIFICATION_BLOCKED` on discrepancy), and both `ZeroCount` and `FinalTally` observer signatures.
- **Mutability Locks (`CampaignsController`, `ElectionCandidatesController`):** Rejects edits to live election schedules or candidate rosters (`HTTP 400 ELECTION_LOCKED_FOR_VOTING`).
