# Release Roadmap and Delivery Plan (PFD_RoyaltyandCampaigns — v2.0)

**Current Status:** `v2.0` Production Live & Independently Audited (`23 / 23 Pass`) — December 2026

## M1 Planning Completion — Completed
- Finalized project charter, UI/API feature catalogs, user stories, acceptance test cases, use cases, and ERD playbook.

## M2 Solution Foundation — Completed
- Built `.NET 10.0` `PFDRoyalty.Api`, React 19 `PFDRoyalty.Landing`, React-Admin 5 / MUI 9 `PFDRoyalty.Admin`, and SQL Server schema.
- Implemented single-site MSBuild SPA packaging and WebDeploy publishing pipeline.

## M3 Core Community & Loyalty Implementation — Completed
- Implemented `Fans`, `Memberships`, CSV/Excel bulk imports (`ImportBatch`), `Activities`, `ActivitySessions`, `AttendanceEvents`, `MemberPoints` ledger, and `Leaderboards`.
- Deployed bilingual `EN/TR` public portal with Chapter Taxonomy (`/taxonomy`) and Sports Reference / Match Centre.

## M4 Campaign, Poll & Election Engine Implementation — Completed
- Implemented declarative `CampaignRules` (`Attendance`, `Purchase`, `Poll`, `Referral`), Match `Polls` with idempotent post-match `PollScoringService` evaluation, and social sharing.
- Implemented `Election` campaign lifecycle, candidate nomination/approval, voter eligibility rules, and on-site check-in (`Güncel Seçmen Listesi`).

## M5 Election Security Hardening & Anonymization — Completed
- Implemented Dual-Ledger Separation (`ElectionParticipationRoll` vs. anonymized `ElectionVotes` with `FanId = NULL` and `MembershipId = NULL`).
- Added AES-256-CBC `BallotSecurityService` tracking-code encryption, non-deterministic timestamp jitter ($\pm 30\text{s} \pm 500\text{ms}$), `EncryptedBallot` tamper sealing, and HMAC-signed `ElectionVoteAuditLogs`.
- Hardened authentication with PBKDF2-SHA256 (`100k` rounds), universal `MustChangePassword` enforcement, Single Active Session tracking, and `XssProtectionMiddleware` (CSP & sanitization).

## M6 Independent Security Audit (Rounds 1–3) & Remediation — Completed (October 2026)
- Separated dedicated Independent Observer authentication (`/api/auth/observer-login` + `ADMIN_CANNOT_SIGN_AS_OBSERVER` + `HTTP 405` signature immutability).
- Enforced Frozen Voter Roll cutoff (`VOTER_ROLL_FROZEN`), Live Election mutability lock (`ELECTION_LOCKED_FOR_VOTING`), interim result blackout (`voteCount: null`), and cross-user/admin receipt isolation.
- Achieved **23 / 23 VERIFIED PASS** across Tests A–W + **10 / 10 Adversarial Variants Blocked**, plus Release Provenance, External Anchor Vault, and active File Integrity Monitoring (FIM).

## M7 Production Operations & Election Monitoring (v2.0) — Active / Delivered (Nov–Dec 2026)
- Delivered `Live Turnout Monitor` (`ElectionTurnoutMonitor.tsx`) and `Observer Zero-Check` (`ElectionZeroCheck.tsx`) observer modal in production.
- Loaded 2026/27 football fixtures (Süper Lig & UEFA Champions League) for ongoing Match Centre and Loyalty campaigns.
- Updated Wiki & technical documentation suite to `v2.0`.
