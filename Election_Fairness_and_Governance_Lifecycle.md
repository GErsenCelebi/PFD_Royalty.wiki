# Election Fairness, Governance Lifecycle & Anti-Unfairness Controls

**Platform Version:** `v2.0` (December 2026)  
**Primary Modules:** `ElectionsController.cs`, `CampaignsController.cs`, `ElectionCandidatesController.cs`, `ElectionZeroCheck.tsx`, `CampaignFormPage.tsx`

---

## 1. Fairness by Design: Eliminating Unfair Situations Architecturally

In traditional club or association elections, disputes arise from procedural ambiguities: *Did the ballot box start empty? Were ineligible members added right before voting? Were rules or candidate lists edited mid-election? Could an administrator sign on behalf of an observer? Could a member vote twice across channels?*

PFD Royalty replaces manual trust with **hard API and database invariants** across every phase of the election lifecycle so that unfair actions fail with explicit HTTP enforcement codes (`400`, `401`, `403`, `405`, `409`, `422`) rather than relying on administrative discipline alone.

![Governance Lifecycle](images/diagram1_governance_lifecycle.png)

---

## 2. End-to-End 7-Stage Fair Election Lifecycle

```mermaid
flowchart TD
    S1["Stage 1: Draft & Independent Observer Zero-Count (Form-01)"] -->|"Ballots=0, Roll=0 + Observer Signed"| S2["Stage 2: Election Opens (Status = Live / Voting, Voter Roll Frozen)"]
    S2 -->|"Candidate/Date/Reset Locked"| S3["Stage 3: Eligible Active Member Authentication & MustChangePassword"]
    S3 -->|"IsolationLevel.Serializable"| S4["Stage 4: Single Vote via Online Portal OR On-Site Desk"]
    S4 -->|"Cross-Channel 409 Guard + 200 Idempotent Replay"| S5["Stage 5: Coercion-Resistant Self-Audit Verification"]
    S5 -->|"EndUtc Reached -> Status = Closed"| S6["Stage 6: Golden Reconciliation Check + Observer FinalTally Sign-Off"]
    S6 -->|"Roll == Vault & All Signatures Present"| S7["Stage 7: Official Certification (Status = Certified)"]
```

---

## 3. Seven Structural Safeguards Against Unfair Situations

### Safeguard 1 — Mandatory Pre-Election Zero-State Verification (`Form-01`)
* **Problem Prevented:** Pre-seeding phantom ballots before polls open ("ballot box stuffing before hour zero").
* **How It Works:**
  * Before voting begins, independent candidate observers inspect `GET /api/Elections/{campaignId}/zero-check` (and the Admin UI **Observer Zero-Check** screen).
  * The system verifies `ballotCount == 0`, `participationCount == 0`, and `isZeroStateValid == true`, alongside `eligibleVotersCount` and approved `candidatesCount`.
  * Observers sign `Stage = "ZeroCount"` cryptographically (`SHA-256` over campaign, stage, signer, role, count, timestamp).
  * **Zero-Count Lock (`ZERO_COUNT_INVALID`):** If even 1 vote already exists (`totalVotes > 0`), the API strictly forbids submitting a `ZeroCount` signature. Without a `ZeroCount` signature on record, final election certification is permanently blocked.

### Safeguard 2 — Independent Observer Authentication & Signature Immutability
* **Problem Prevented:** Administrators signing off protocols on behalf of competing candidates, or silently editing/deleting signed audit minutes after the fact.
* **How It Works:**
  * Independent observers log in through their own dedicated endpoint (`/api/auth/observer-login`) via the observer authentication modal in `ElectionZeroCheck.tsx`, obtaining an `Observer`-scoped token (`ValidateObserverToken`).
  * If an **Admin** attempts to call `POST /api/Elections/{id}/signatures`, the API rejects the request with `HTTP 403 Forbidden` (`ADMIN_CANNOT_SIGN_AS_OBSERVER`).
  * Anonymous requests return `HTTP 401 Unauthorized` (`AUTH_REQUIRED`).
  * **Append-Only Immutability:** `PUT /api/Elections/signatures/{id}` and `DELETE /api/Elections/signatures/{id}` always return `HTTP 405 Method Not Allowed` (`SIGNATURES_IMMUTABLE`). Once sealed, observer signatures can never be altered or removed.

### Safeguard 3 — Frozen Voter Roll Cutoff & Statutory Franchise Rules
* **Problem Prevented:** Last-minute membership padding ("importing sympathetic voters during an ongoing vote").
* **How It Works:**
  * During vote validation (`ElectionsController.SubmitVote`), the voter must satisfy statutory club franchise checks:
    1. `Membership.Status == "Active"`
    2. `Membership.IsEligibleToVote == true`
    3. `Membership.ValidUntil >= Today` (dues in good standing)
  * **Cutoff Date Enforcement (`VOTER_ROLL_FROZEN`):** Any membership whose `StartDate > DateOnly.FromDateTime(campaign.StartUtc)` is blocked from voting with `HTTP 403 Forbidden` (`VOTER_ROLL_FROZEN`), keeping the eligible voter denominator fixed throughout the election.

### Safeguard 4 — Live Election Mutability Lock & Strict UTC Windows
* **Problem Prevented:** Moving closing times earlier/later while voting is underway, swapping candidate order/names mid-election, or wiping live votes.
* **How It Works:**
  * **Time Window Bounds:** Submissions before `StartUtc` return `HTTP 400` (`ELECTION_NOT_STARTED`); submissions after `EndUtc` return `HTTP 400` (`ELECTION_CLOSED`); inactive statuses return `HTTP 400` (`ELECTION_NOT_ACTIVE`).
  * **Configuration Lock (`ELECTION_LOCKED_FOR_VOTING`):** Once an election campaign is active (`Voting` / `Live`), `CampaignsController` and `ElectionCandidatesController` reject modifications to campaign dates, settings, and candidate records with `HTTP 400`.
  * **Live Ballot Reset Lock:** Administrative vote reset endpoints reject unauthorized callers (`HTTP 403`) and prohibit resetting live production ballots.

### Safeguard 5 — "One Member, One Vote", Concurrency Guard & Idempotent Network Recovery
* **Problem Prevented:** Double voting via parallel browser tabs, voting online and at a physical desk, or losing a legitimate vote due to a dropped mobile connection.
* **How It Works:**
  * **Serializable Concurrency & Unique Constraints:** Vote casting and on-site check-in execute inside database transactions with `UNIQUE(CampaignId, MembershipId)` on `dbo.ElectionParticipationRoll`, `UNIQUE(CampaignId, AuditTrackingCode)` on `dbo.ElectionVotes`, and `IsolationLevel.Serializable` locking on cross-channel check-ins. Simultaneous double-click or race attacks yield one `200 OK` and `409 Conflict` for all duplicates.
  * **Idempotent Replay Protection (`isIdempotentReplay`):** If a voter clicks submit, their ballot commits to SQL Server, and the HTTP response drops on a weak network, retrying with the identical `ballotCode` safely returns `HTTP 200 OK` (`isIdempotentReplay: true`) without creating a second ballot in `dbo.ElectionVotes`.

### Safeguard 6 — Candidate Neutrality, Permutation Parity & Interim Result Blackout
* **Problem Prevented:** Bandwagon bias from leaked mid-day percentages or algorithmic ballot ordering skew.
* **How It Works:**
  * Public/voter endpoints return `voteCount = null` (`VoteCountsHiddenInActiveView`) until the election reaches `Closed` or `Certified`.
  * Candidates are ordered by official `SortOrder` (configured prior to campaign lock), and empirical permutation trials under inverted candidate ordering and IDs verified exact tally parity (`Test S`).

### Safeguard 7 — Golden Equation Check & Multi-Party Final Certification Gate
* **Problem Prevented:** Premature declaration of winners, unbalanced paper/online counts, or unratified results.
* **How It Works:**
  * `POST /api/Elections/{campaignId}/certify` enforces four mandatory prerequisites:
    1. Authenticated Admin caller (`401` if unauthenticated).
    2. Election campaign `Status == "Closed"` (`400 ELECTION_NOT_CLOSED` if still active).
    3. **Golden Reconciliation Equation Balanced:** `Count(ElectionParticipationRoll) == Count(ElectionVotes)`. Any mismatch yields `HTTP 422` (`GOLDEN_EQUATION_DISCREPANCY`).
    4. **Complete Observer Attestations:** Both `Stage = "ZeroCount"` AND `Stage = "FinalTally"` (which itself requires `Status == "Closed"`) must be signed in `dbo.ElectionRepresentativeSignatures`; missing either yields `HTTP 422` (`MISSING_ZERO_COUNT_SIGNATURE` or `MISSING_FINAL_TALLY_SIGNATURE`).

![Verification Flow](images/diagram4_verification_flow.png)
