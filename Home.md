# Welcome to the PFD Royalty & Democratic Governance Wiki (v2.0)

> **Platform Version:** `v2.0` (December 2026)  
> **Runtime Stack:** ASP.NET Core Web API (`.NET 10.0`) · Entity Framework Core 10 · SQL Server 2022 · React 19 + TypeScript 5.9 + MUI 9 (`Admin`) · Bilingual `EN / TR` Supporter Portal (`Landing`)  
> **Security Assurance:** **23 / 23 Tests (A–W) VERIFIED PASS (100% Compliance)** & 10 Adversarial Attack Variants Blocked (October 2026 Independent Audit — Round 3)

---

## Platform Vision: Three Integrated Pillars on One Foundation

**PFD Royalty** is a unified supporter community management, loyalty ("Royalty") engagement, and constitutional democratic governance platform built for sports clubs and supporter chapters (initially deployed for Prag Fenerbahçe Derneği).

Rather than fragmenting supporter identity across spreadsheets, third-party survey tools, and unsecured voting forms, PFD Royalty unifies **one verified member identity** across three cohesive pillars while keeping secret ballots strictly isolated from engagement scoring:

```mermaid
flowchart TB
    Member["Verified Club Member & Supporter Identity (Fans + Memberships)"]

    subgraph P1["Pillar 1: Community Management"]
        CM1["Member Roster & Statutory Tiers"]
        CM2["Bulk CSV/Excel Dues & CRM Imports"]
        CM3["Match Centre, Fixtures & Chapter Map"]
        CM4["Events, Picnics & QR Turnstile Attendance"]
    end

    subgraph P2["Pillar 2: Royalty & Loyalty Programs"]
        RL1["Campaigns & Declarative Point Rules"]
        RL2["Match & Event Polls (Auto-Scored)"]
        RL3["Immutable MemberPoints Ledger"]
        RL4["Global & Campaign Leaderboards + Sharing"]
    end

    subgraph P3["Pillar 3: Constitutional Elections"]
        EL1["Online, On-Site & Hybrid Channels"]
        EL2["Dual-Ledger Secret Ballot Vault"]
        EL3["Observer Zero-Check & Signatures"]
        EL4["Golden Reconciliation & Certification"]
    end

    Member --> P1
    Member --> P2
    Member -->|"Eligible Active Franchise Only"| P3
    P1 -->|"Qualifying Events"| P2
    P3 -.->|"Strictly Isolated: 0 Points, NULL Identity"| P2
```

---

## Core Capability Highlights (v2.0)

| Pillar | What It Delivers | Key Safeguards & Integration | Deep-Dive Wiki Page |
| :--- | :--- | :--- | :--- |
| **Safe & Invisible Elections** | Secret ballot vault completely decoupled from voter identities; defended against external attackers, compromised DB dumps, and malicious insiders. | Dual-ledger split, AES-256-CBC encrypted tracking codes (`ENC$v1$...`), `FanId = NULL` / `MembershipId = NULL`, non-deterministic $\pm 30\text{s}$ timestamp jitter, single-session enforcement, CSP & XSS perimeter middleware, interim count blackout (`voteCount = null`). | [[Security & External Isolation\|Election_Security_and_Anti_Tampering]] |
| **Fairness by Design** | Eliminates pre-poll seeding, mid-election rule edits, double voting, late ballot stuffing, and unverified tallies. | Mandatory pre-vote `ZeroCount` (`Form-01`) by independent observers, frozen voter roll cutoff dates, live campaign/candidate edit lock, `IsolationLevel.Serializable` concurrency guard, 3-stage idempotent replay recovery, Golden Equation certification gate. | [[Fairness & Governance Lifecycle\|Election_Fairness_and_Governance_Lifecycle]] |
| **Online, On-Site & Hybrid Elections** | Run fully remote e-elections, physical congress hall ballot desks, or simultaneous hybrid elections over one unified ledger. | Shared real-time `ElectionParticipationRoll` blocks cross-channel double voting (`HTTP 409`), live `On-Site Votes & Check-In` (`Güncel Seçmen Listesi`), and `Live Turnout Monitor` tracking `Online`, `OnSite`, and `DENGELİ (BALANCED)` status. | [[Online, On-Site & Hybrid Modes\|Online_OnSite_and_Hybrid_Elections]] |
| **Community Management & Royalty Programs** | Complete year-round club operations: CRM/dues imports, bilingual `EN/TR` portal, Match Centre, event attendance, polls, rules engine, and gamified leaderboards. | Immutable `MemberPoints` audit ledger, idempotent `PollScoringService` recalculation after fixture score updates, QR/card turnstile check-in, and zero point leakage into constitutional elections. | [[Community & Royalty Guide\|Community_Management_and_Royalty_Programs]] |
| **Independent Security Audit** | Independently verified end-to-end against live `.NET 10` Release binaries and SQL Server without mocks. | **23 / 23 PASS** across Tests A–W plus 10 adversarial exploit variants, backed by External Anchor Registry, Release Provenance hashes, and active File Integrity Monitoring (FIM). | [[Independent Security Audit\|Independent_Security_Audit_Report]] |

---

## Quick Navigation Directory

### Operational & Security Guides (Recommended Starting Points)
1. **[[Election Security and Anti-Tampering Architecture|Election_Security_and_Anti_Tampering]]** — Cryptographic design, dual-ledger ballot anonymity, external invisibility, anti-correlation defenses, and active tamper detection.
2. **[[Election Fairness and Governance Lifecycle|Election_Fairness_and_Governance_Lifecycle]]** — How unfair outcomes are structurally prevented from pre-election Zero-Check to multi-party `Certify`.
3. **[[Online, On-Site and Hybrid Elections|Online_OnSite_and_Hybrid_Elections]]** — Step-by-step guide to Online voting, On-Site physical polling desks, Hybrid synchronization, and the Live Turnout Monitor.
4. **[[Community Management and Royalty Programs|Community_Management_and_Royalty_Programs]]** — How memberships, events, Match Centre, polls, point rules, and leaderboards work together seamlessly.
5. **[[Independent Security Audit Report|Independent_Security_Audit_Report]]** — Complete Round 3 verification matrix (Tests A–W) and remediation record.
6. **[[User Manual (v2.0)|User_Manual]]** — Role-by-role operational walkthroughs for Administrators, Independent Observers, Desk Workers, and Supporter/Member Voters.

---

## How All Modules Fit Together in Production

![Match Polls Admin Dashboard](images/admin_header.png)

* **Single-Site Unified Hosting:** `PFDRoyalty.Api` (`.NET 10.0`) serves the REST API (`/api/*`), Swagger documentation (when enabled in non-production), the public bilingual Supporter Portal (`/`), and the React-Admin Operations Console (`/admin`) from a single IIS/Kestrel origin—simplifying TLS enforcement and eliminating cross-origin token exposure.
* **Two Portals, One Identity Store, Strict Role Separation:**
  * **Supporter Portal (`/`):** Members sign in with username, email, or membership number (`MEM-...`), inspect their Royalty Points & Leaderboard rank, vote in Match Polls, attend community events via QR, and (when eligible) enter the Election booth or verify their own ballot receipt.
  * **Admin Console (`/admin`):** Club administrators (`SuperAdmin`, `DeskWorker`) manage 21+ operational modules across **Engagement**, **Elections**, **Reference Data**, **Operations**, and **Administration**.
  * **Independent Observer Isolation:** Candidate observers authenticate via a dedicated observer session channel (`/api/auth/observer-login`) to sign immutable `ZeroCount` and `FinalTally` cryptographic seals; administrators are actively blocked (`HTTP 403`) from signing on an observer's behalf.

---

*This GitHub Wiki is the single operational and architectural source of truth for PFD Royalty v2.0. Reference specifications and domain playbooks remain accessible in the sidebar under **Architecture & Specifications**.*
