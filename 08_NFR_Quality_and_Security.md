# NFR, Quality, and Security Baseline (PFD_RoyaltyandCampaigns — v2.0)

**Last Updated:** December 2026 (v2.0 — Post Round 3 Security Audit)

## Reliability
- **NFR-R-01:** Public and admin screens handle null or partial payloads safely (including redacted interim `voteCount: null` during live elections).
- **NFR-R-02:** API failures return structured, actionable error codes (`ELECTION_NOT_STARTED`, `ELECTION_CLOSED`, `VOTER_ROLL_FROZEN`, `CERTIFICATION_BLOCKED`, etc.) without exposing internal stack traces or secrets.
- **NFR-R-03:** Point balances and campaign scores are strictly reproducible from immutable `MemberPoints` ledger rows; `PollScoringService` recalculates fixture poll awards idempotently.
- **NFR-R-04:** Election vote counts and certified winners are reproducible from anonymized `ElectionVotes`, `ElectionParticipationRoll`, `ElectionVoteAuditLogs`, and immutable `ElectionRepresentativeSignatures` verified via the Golden Reconciliation Equation (`Roll == Vault`).
- **NFR-R-05 (Idempotency):** Retrying an election vote submission after a dropped network response with the identical `ballotCode` safely returns `HTTP 200 OK` (`isIdempotentReplay: true`) with zero duplicate ballots.

## Performance & Concurrency
- **NFR-P-01:** Architecture supports 10,000+ supporters/members with indexed pagination and filtered React-Admin queries.
- **NFR-P-02:** Card/QR validation and on-site election check-in operate in real time across distributed channels.
- **NFR-P-03:** Concurrent double-vote and cross-channel collision checks run under `IsolationLevel.Serializable` with unique DB indexes (`UQ (CampaignId, MembershipId)` and `IX (CampaignId, AuditTrackingCode)`), guaranteeing zero double votes even under parallel burst load (verified 10x concurrent race test).

## Usability & Localization
- **NFR-U-01:** Admin navigation and page hierarchy follow the React-Admin 5 / MUI 9 pattern across 5 structured sections (`Engagement`, `Elections`, `Reference Data`, `Operations`, `Administration`).
- **NFR-U-02:** Forms provide clear validation feedback and import batch reports.
- **NFR-U-03:** Supporter-friendly ballot confirmation includes 1-click assigned ballot insertion (`ELEC-XXXX-XXXX`) and self-audit verification.
- **NFR-L-01 & NFR-L-02:** Full `EN` / `TR` runtime language switching in `PFDRoyalty.Landing` and native UTF-8 support for Turkish characters (`İ`, `Ş`, `Ğ`, `Ü`, `Ö`, `Ç`).

## Data Integrity & Fair Governance
- **NFR-D-01:** All string inputs are sanitized via `InputSanitizer` / `SanitizedStringJsonConverter` and rejected on dangerous payloads via `XssProtectionMiddleware`.
- **NFR-D-02:** Referential integrity is maintained for fans, memberships, purchases, events, polls, and points ledgers.
- **NFR-D-03:** Import operations create auditable `ImportBatch` histories with duplicate handling.
- **NFR-D-04 (Secret Ballot Decoupling):** `dbo.ElectionVotes` explicitly enforces `FanId = NULL`, `MembershipId = NULL`, and has dropped all voter foreign key constraints (`FK_ElectionVotes_Fans`, `FK_ElectionVotes_Memberships`).
- **NFR-D-05 (Frozen Voter Roll & Mutability Lock):** Post-start memberships are blocked (`HTTP 403 VOTER_ROLL_FROZEN`), live election configuration/candidate mutations are blocked (`HTTP 400 ELECTION_LOCKED_FOR_VOTING`), and observer signatures are append-only (`PUT`/`DELETE` return `HTTP 405 SIGNATURES_IMMUTABLE`).

## Security (Verified v2.0 Controls)
- **NFR-S-01:** Secrets (`BallotEncryptionKey`, `HmacPepper`, DB credentials) are configuration-driven outside client bundles and repository documentation.
- **NFR-S-02:** HTTPS is enforced in production with strict response security headers (`Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `X-XSS-Protection: 1; mode=block`, `Referrer-Policy`, `Permissions-Policy`).
- **NFR-S-03 (Hardened Credentials & Single Active Session):** Passwords use PBKDF2-HMAC-SHA256 (`100,000` iterations, 16-byte CSPRNG salt, constant-time `FixedTimeEquals`). Mandatory reset (`MustChangePassword`) is enforced prior to voting. Session tokens use HMAC-SHA256 with database-backed **Single Active Session Enforcement** (`CurrentSessionId`).
- **NFR-S-04 (Role & Observer Isolation):** Strict separation across `Fan`, `Admin` (`SuperAdmin`, `DeskWorker`), and `Observer` (`/api/auth/observer-login` + `ValidateObserverToken`). Admins are blocked (`403`) from signing observer protocols.
- **NFR-S-05 (Anonymity & Anti-Correlation):** Tracking codes written to `ElectionParticipationRoll` are encrypted with AES-256-CBC (`ENC$v1$...` with HMAC-SHA256 deterministic IV), breaking SQL join paths against `ElectionVotes`. `ElectionVotes.SubmittedUtc` applies non-deterministic random jitter ($\pm 30\text{s} \pm 500\text{ms}$) to defeat temporal side-channel attacks.
- **NFR-S-06 (Privacy & Blackout):** Receipt endpoints strictly reject anonymous (`401`), cross-user (`401`), and admin (`403`) snooping; active elections withhold intermediate candidate totals (`voteCount: null`).
- **NFR-S-07 (Tamper Detection & FIM):** `EncryptedBallot` detects direct SQL candidate mutation (`TAMPER_DETECTED`); `ElectionVoteAuditLogs` store HMAC-SHA256 signatures and SHA-256 hashes; Release binaries undergo Provenance verification and active File Integrity Monitoring (FIM).

## Operability & Auditability
- **NFR-O-01:** Backup, restore, and rollback runbooks exist for production hosting and SQL Server.
- **NFR-O-02:** Startup self-healing (`Program.cs`) verifies dropped legacy indexes, retroactively encrypts plain participation codes, and decorrelates timestamps on boot.
- **NFR-O-03:** `Live Turnout Monitor` (`ElectionTurnoutMonitor.tsx`) and `Observer Zero-Check` (`ElectionZeroCheck.tsx`) provide real-time operational oversight for `Online`, `OnSite`, and `Hybrid` elections.
- **NFR-O-04 & NFR-O-05:** Point awards, imports, election state transitions, on-site check-ins, and observer signatures all generate immutable audit logs certified through `POST /api/Elections/{id}/certify`.
