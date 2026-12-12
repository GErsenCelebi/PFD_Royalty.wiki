# Election Security, Secret Ballot & External Isolation Architecture

**Platform Version:** `v2.0` (December 2026)  
**Primary Modules:** `BallotSecurityService.cs`, `AuthSecurity.cs`, `PasswordSecurity.cs`, `XssProtectionMiddleware.cs`, `InputSanitizer.cs`, `ElectionsController.cs`, `Program.cs`

---

## 1. Security Objective: Safe, Secret & Invisible to Outside Actions

Democratic club elections require a rare architectural property: results must be **mathematically provable to observers and voters**, yet individual voting choices must remain **completely invisible** to outside attackers, unauthorized insiders, curious administrators, and even database administrators (DBAs) with direct SQL read access.

PFD Royalty enforces this through **six concentric security layers**:

1. **External Perimeter & HTTP Hardening** — blocks XSS, injection, framing/clickjacking, and cross-site abuse before requests reach application logic.
2. **Cryptographic Authentication & Single-Session Lock** — PBKDF2-HMAC-SHA256 credential storage, mandatory password resets, HMAC-signed session tokens, and strict single-device session invalidation.
3. **Strict Role Namespace Isolation** — cryptographically distinct token formats for Voters (`Fan`), Administrators (`Admin`), and Independent Observers (`Observer`).
4. **Dual-Ledger Secret Ballot & Zero-Join Boundary** — splits *who voted* from *what was voted* using AES-256-CBC encrypted tracking codes, permanently `NULL` voter foreign keys, and non-deterministic timestamp jitter.
5. **Interim Blackout & Receipt Privacy** — hides live vote counts (`voteCount = null`) during voting and prevents external, cross-user, or admin receipt snooping.
6. **Continuous Tamper Detection & Active Integrity Monitoring** — seals ballots with AES-256 payloads, logs immutable HMAC audit records, validates the Golden Reconciliation Equation, anchors snapshots externally, and watches release binaries via active File Integrity Monitoring (FIM).

![Election System Security Architecture](images/diagram2_system_architecture.png)

---

## 2. Layer 1 — External Perimeter & Web Defense (`XssProtectionMiddleware`)

Every HTTP request entering `PFDRoyalty.Api` passes through `XssProtectionMiddleware.cs` and `SanitizedStringJsonConverter.cs`:

* **Query-String & Payload Inspection:** Requests containing script injection or dangerous payloads detected by `InputSanitizer.HasDangerousPayload` are rejected immediately with `HTTP 400 Bad Request`.
* **Enforced HTTP Security Headers on Every Response:**
  * `Content-Security-Policy`: `default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com data:; img-src 'self' data: https: blob:; connect-src 'self' http://localhost:* https://* ws: wss:; frame-ancestors 'self'; object-src 'none'; base-uri 'self';`
  * `X-Content-Type-Options`: `nosniff`
  * `X-Frame-Options`: `SAMEORIGIN` (prevents external clickjacking iframes)
  * `X-XSS-Protection`: `1; mode=block`
  * `Referrer-Policy`: `strict-origin-when-cross-origin`
  * `Permissions-Policy`: `geolocation=(), camera=(), microphone=()`
* **Single-Site Origin Architecture:** Because `PFDRoyalty.Api` serves both the Supporter Portal (`/`) and Admin Console (`/admin`) from the same origin, authentication tokens do not need to traverse permissive third-party CORS origins.

---

## 3. Layer 2 & 3 — Credential Hardening, Single Active Sessions & Role Isolation

### 3.1 PBKDF2-HMAC-SHA256 Credentials & Mandatory Reset
* **Storage Format:** All passwords in `dbo.Fans` and `dbo.AdminUsers` are stored using `PBKDF2$100000${salt_hex}${hash_hex}` with a unique 16-byte CSPRNG salt and 100,000 HMAC-SHA256 iterations (`PasswordSecurity.cs`).
* **Constant-Time Verification:** Password verification executes via `CryptographicOperations.FixedTimeEquals` to eliminate side-channel timing leaks.
* **Universal Mandatory Password Reset (`MustChangePassword`):** Imported or newly provisioned member accounts flagged with `MustChangePassword = true` are intercepted upon login and required to set a private personal password before entering the voting booth.
* **Multi-Identifier Resolution:** Members can sign in using their username, normalized email, or membership badge number (with automatic prefix normalization such as `MEM-1907126` $\to$ `1907126`).

### 3.2 Cryptographic Tokens & Single Active Session Enforcement (`AuthSecurity.cs`)
Session tokens are Base64-encoded HMAC-SHA256 signed payloads with bounded expiration (14-day TTL) and are validated per request using constant-time byte comparison:

* **Distinct Role Namespaces:**
  * **Voter (`Fan`) Token:** `{fanId}:{username}:{sessionId}:{timestamp}:{signature}`
  * **Administrator (`Admin`) Token:** `admin:{userId}:{username}:{sessionId}:{timestamp}:{signature}`
  * **Observer (`Observer`) Token:** `observer:{observerId}:{username}:{role}:{sessionId}:{timestamp}:{signature}` (issued only via `POST /api/auth/observer-login`).
* **Single Active Session Lock:** Every new login writes a fresh `CurrentSessionId` into memory (`ConcurrentDictionary`) and persists it to SQL Server (`Fans.CurrentSessionId` / `AdminUsers.CurrentSessionId`). If another browser or external attacker attempts to replay an older token from a prior session—even across API restarts—the server rejects it immediately.

---

## 4. Layer 4 — Dual-Ledger Secret Ballot & External/Insider Invisibility

To make an individual's vote invisible both from outside the network and inside the database, vote casting executes an **atomic split** inside a database transaction (`ElectionsController.SubmitVote`) across two physically decoupled tables:

```mermaid
sequenceDiagram
    autonumber
    actor Voter as Eligible Member
    participant API as ElectionsController
    participant BSS as BallotSecurityService (AES-256)
    participant Roll as dbo.ElectionParticipationRoll
    participant Vault as dbo.ElectionVotes
    participant Audit as dbo.ElectionVoteAuditLogs

    Voter->>API: POST /api/Elections/{id}/votes (CandidateId, BallotCode)
    API->>API: Validate Fan Token + Single Session + Roll Cutoff
    API->>BSS: EncryptTrackingCode(trackingCode) -> ENC$v1$...
    API->>Roll: INSERT (CampaignId, MembershipId, FanId, ENC$v1$..., VotedUtc=now)
    Note over Roll: Records WHO voted. Zero candidate data stored.
    API->>BSS: Seal EncryptedBallot (campaignId:candidateId:trackingCode)
    API->>API: Compute non-deterministic jitter (-30s..+30s, -500..+500ms)
    API->>Vault: INSERT (CandidateId, FanId=NULL, MembershipId=NULL, PlainCode, EncryptedBallot, SubmittedUtc=now+jitter)
    Note over Vault: Records WHAT was voted. Zero voter identity stored.
    API->>Audit: INSERT (SHA256(code), IP, UA, SaltedSessionId, HMAC Sig, LogHash)
    API-->>Voter: 200 OK (Secret Ballot Sealed + Receipt Token)
```

### 4.1 What Makes the Link Structurally Invisible
1. **Permanent `NULL` Identity Columns (`dbo.ElectionVotes`):**
   - `FanId` and `MembershipId` in `dbo.ElectionVotes` are **explicitly written as `NULL`**, nullable by schema, and have had all legacy foreign keys (`FK_ElectionVotes_Fans`, `FK_ElectionVotes_Memberships`) permanently dropped (`database/migrations/04_anonymize_election_votes.sql`).
2. **Encrypted Participation Code & The Zero-Join Boundary (`BallotSecurityService.cs`):**
   - `dbo.ElectionParticipationRoll.AuditTrackingCode` is encrypted with **AES-256-CBC (PKCS7)** using an encryption key derived via SHA-256 from `ElectionSecurity:BallotEncryptionKey` and a deterministic 16-byte IV computed via `HMAC-SHA256(ElectionSecurity:HmacPepper, normalizedCode)`. Stored format: `ENC$v1$<Base64(IV || Ciphertext)>`.
   - `dbo.ElectionVotes.AuditTrackingCode` holds the plaintext vault code (`ELEC-XXXX-XXXX`).
   - Because one column contains ciphertext (`ENC$v1$...`) and the other holds plaintext (`ELEC-...`), a direct SQL `INNER JOIN` on `AuditTrackingCode` returns **0 rows**.
3. **Non-Deterministic Temporal Jitter (Side-Channel Prevention):**
   - Even if an attacker or DBA cannot join by ID or tracking code, matching timestamps (`VotedUtc == SubmittedUtc`) could leak correlation under low traffic.
   - `ElectionsController` therefore applies cryptographic random jitter to `ElectionVotes.SubmittedUtc` (`-30s` to `+30s` plus `-500ms` to `+500ms`) relative to `ElectionParticipationRoll.VotedUtc`.
4. **Startup Self-Healing (`Program.cs`):**
   - On every application startup, `Program.cs` verifies that legacy voter indexes on `ElectionVotes` remain dropped, calls `EncryptExistingParticipationCodesAsync` to encrypt any legacy plaintext roll codes, and executes SQL timestamp decorrelation on any matching timestamps.

---

## 5. Layer 5 — External Blackout & Receipt Privacy Controls

To prevent outsiders, competing camps, or malicious scripts from harvesting live election intelligence or coercing voters:

* **Interim Tally Blackout:** While an election is active (`Voting` or `Live`), `GET /api/Elections/active` and non-admin tally views redact candidate vote totals (`voteCount = null`). Real-time candidate standings are withheld from voters and external visitors until the election is closed/certified.
* **Strict Receipt Ownership Isolation:**
  * Anonymous receipt queries fail with `HTTP 401` (`AUTH_REQUIRED`).
  * Voter B attempting to read Voter A's receipt fails with `HTTP 401` (`RECEIPT_ACCESS_FORBIDDEN`).
  * Even administrators attempting to query an individual voter's receipt fail with `HTTP 403` (`ADMIN_RECEIPT_ACCESS_FORBIDDEN`).
* **Coercion-Resistant Two-Tier Verification:**
  * `GET /api/Elections/verify-receipt/{trackingCode}` confirms inclusion on the turnout roll (timestamp + channel `Online`/`OnSite`) **without exposing any candidate selection**.
  * `GET /api/Elections/ballot-vote/{ballotCode}` checks the vault ballot and cryptographic seal integrity without exposing voter identity.
* **Redacted Admin Turnout Feeds:** Administrative turnout logs (`GetAdminTurnoutRoll`) omit unencrypted tracking code bridges so administrators cannot correlate member check-ins to vault entries.

---

## 6. Layer 6 — Tamper Detection, Immutable Logs & Release Provenance

1. **Cryptographic Ballot Payload Seal (`EncryptedBallot`):**
   - When a vote enters `dbo.ElectionVotes`, `EncryptedBallot` seals `{campaignId}:{candidateId}:{trackingCode}` via `BallotSecurityService`.
   - Whenever `GET /api/Elections/ballot-vote/{ballotCode}` inspects a ballot, it decrypts `EncryptedBallot` and asserts that the sealed candidate ID matches `ElectionVote.ElectionCandidateId`. Any raw SQL candidate swap immediately flags `isTampered: true` and `tamperStatus: "TAMPER_DETECTED"`.
2. **Signed Tamper-Evident Audit Log (`dbo.ElectionVoteAuditLogs`):**
   - Every online vote creates an audit log containing `BallotTrackingHash` (SHA-256), `ClientIpAddress`, `UserAgent`, a campaign-salted anonymous `SessionId` (`SHA256("PFD_AUDIT_SALT_{campaignId}_{trackingCode}")`), an HMAC-SHA256 `DigitalSignature`, and a canonical SHA-256 `LogHash`.
   - Administrators and auditors can inspect and mathematically verify signatures via `GET /api/Elections/{campaignId}/audit-logs` and `GET /api/Elections/audit-verify`.
3. **The Golden Reconciliation Equation:**
   $$\text{Count}(\text{ElectionParticipationRoll}) \equiv \text{Count}(\text{ElectionVotes})$$
   - Executed by `GET /api/Elections/{campaignId}/reconciliation` and enforced inside `POST /api/Elections/{campaignId}/certify`. Any deleted or stuffed ballot shifts the difference away from zero (`DISCREPANCY_DETECTED`) and hard-blocks certification (`HTTP 422 CERTIFICATION_BLOCKED`).
4. **External Anchor, Release Provenance & Active Runtime FIM:**
   - Verified in Round 3 audit Tests **T**, **U**, and **W**: compiled Release binary (`PFDRoyalty.Api.dll`) hashes match Git provenance and in-memory loaded modules; external anchor snapshots detect out-of-band DB tampering (`ANCHOR_MISMATCH_ALARM`); and an active File Integrity Monitoring (FIM) watcher alerts immediately if a deployed binary byte is altered on disk during an election freeze.

---

## 7. Threat Model & Mitigation Summary

| Threat Actor / Scenario | Attack Vector | Enforced Defense | Verified Status |
| :--- | :--- | :--- | :--- |
| **External Attacker (Web)** | XSS payload, SQL injection, iframe clickjacking, cross-origin abuse | `XssProtectionMiddleware`, `InputSanitizer`, CSP/XFO/nosniff headers, single-site hosting | **Active in Middleware** |
| **External Account Takeover / Replay** | Stolen legacy credentials, concurrent multi-device token replay | PBKDF2-SHA256 (100k rounds), `MustChangePassword`, HMAC session tokens + single active session lock | **Verified (Test A, B)** |
| **Vote Buyer / Coercer** | Demands proof of candidate choice or queries another member's receipt | Anonymous `401`, cross-user `401`, admin `403`; public receipt hides candidate selection; interim `voteCount = null` | **Verified (Test D, S)** |
| **Rogue DBA (SQL Read Access)** | `JOIN` between voter roll and votes, or timestamp matching | `FanId = NULL`, `MembershipId = NULL`, AES-256 encrypted roll tracking code (0-row SQL join), $\pm 30\text{s}$ jitter | **Verified (Test C, V)** |
| **Rogue DBA (SQL Write Tampering)** | Swapping candidate IDs or deleting/inserting phantom ballots | `EncryptedBallot` seal (`TAMPER_DETECTED`), Golden Equation (`422 CERTIFICATION_BLOCKED`), External Anchor | **Verified (Test P, Q, U)** |
| **Compromised Server Admin** | Impersonating an observer to sign Zero-Count / Final Tally, or reading receipts | Observer-only JWT namespace (`403 ADMIN_CANNOT_SIGN_AS_OBSERVER`), append-only signatures (`405`), receipt lock (`403`) | **Verified (Test R, D)** |
| **Runtime Binary Manipulation** | Swapping DLLs on hosting disk mid-election | Release Provenance SHA-256 check + Active FIM watcher alarm | **Verified (Test T, W)** |
