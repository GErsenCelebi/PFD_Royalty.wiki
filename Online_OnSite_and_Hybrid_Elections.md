# Online, On-Site & Hybrid Election Modes

**Platform Version:** `v2.0` (December 2026)  
**Primary Modules:** `ElectionsController.cs`, `EligibleVoterListStable.tsx`, `ElectionTurnoutMonitor.tsx`, `ElectionVoteListStable.tsx`, `ElectionPage.tsx`, `ElectionVerifyPage.tsx`

---

## 1. Supporting Every Club Election Format on One Ledger

Club general assemblies and presidential elections have different operational realities: some chapters conduct **100% Online** remote elections for geographically dispersed members, others run **On-Site** in-person ballot boxes at a congress hall, and many run **Hybrid** elections combining an online voting window with physical polling desks.

PFD Royalty natively supports all three modes over a **single unified `dbo.ElectionParticipationRoll` and `dbo.ElectionVotes` architecture**, eliminating manual Excel reconciliation and preventing cross-channel double voting in real time.

![Dual Channel Hybrid Flow](images/diagram3_dual_channel_flow.png)

---

## 2. Comparison of Supported Election Modes

| Capability | Online Mode | On-Site Mode (Physical Desk) | Hybrid Mode (Online + On-Site) |
| :--- | :--- | :--- | :--- |
| **Voter Interface** | Supporter Portal (`/election`, `/election/vote`) | Congress Hall Desk + Admin `On-Site Votes & Check-In` (`EligibleVoterListStable.tsx`) | Remote members use `/election/vote`; in-person members check in at physical desks |
| **Identity Verification** | Username, Email, or `MEM-` Membership # + PBKDF2 password + mandatory reset | Photo ID checked by Desk Worker / Observer against `Güncel Seçmen Listesi` | Both enforced per channel on the same frozen member franchise |
| **Ballot Token** | HMAC-SHA256 compact code (`ELEC-XXXX-XXXX`) | Desk-generated receipt (`ELEC-ONSITE-XXXX`) + physical paper ballot | Tracked uniformly by `VoteSource` (`Online` vs `OnSite`) |
| **Double-Vote Guard** | Unique `(CampaignId, MembershipId)` + `ballotCode` duplicate check | `IsolationLevel.Serializable` checks Roll before issuing paper ballot | **Bidirectional Real-Time Block (`HTTP 409`):** online voters disappear from desk roll; on-site check-ins lock online booth |
| **Secret Ballot Guarantee** | `FanId = NULL`, `MembershipId = NULL`, AES-256 encrypted roll code, time jitter | Physical ballot enters physical box; desk check-in stores optional anonymized vault entry | Unified Golden Equation balances `Online + OnSite == Vault Total` |
| **Live Turnout & Audit** | Live turnout count, `verify-receipt`, `ballot-vote`, signed `ElectionVoteAuditLogs` | Station ID (`DESK-1`, etc.) & Desk Worker log recorded on Roll | `Live Turnout Monitor` displays `Online Kanal`, `Sandık / Fiziki Masa`, & `DENGELİ (BALANCED)` |

---

## 3. How Each Mode Operates End-to-End

### 3.1 Online Elections
1. **Access & Eligibility (`GET /api/Elections/active`):**
   - Only authenticated users holding an active, eligible, paid-up `Membership` (registered on or before `Campaign.StartUtc`) can open the online voting booth on `/election/vote`.
2. **Casting the Vote (`POST /api/Elections/{id}/votes`):**
   - Voter selects their candidate and confirms their assigned `ELEC-XXXX-XXXX` ballot code (auto-filled via 1-click button on the voting card).
   - Inside a database transaction, the backend writes an encrypted tracking entry to `ElectionParticipationRoll` (`VoteSource = "Online"`) and an anonymized sealed ballot (`FanId = NULL`, `MembershipId = NULL`, $\pm 30\text{s}$ jitter) to `ElectionVotes`, plus a signed HMAC record in `ElectionVoteAuditLogs`.
3. **Self-Audit Without Coercion (`/election/verify`):**
   - After voting, voters can query `GET /api/Elections/verify-receipt/{code}` (confirms roll participation without disclosing choice) and `GET /api/Elections/ballot-vote/{code}` (confirms vault presence and cryptographic seal integrity).

### 3.2 On-Site Physical Desk Elections
1. **Desk Eligibility Roll (`Güncel Seçmen Listesi`):**
   - Polling desk staff and observers open **Elections → On-Site Votes & Check-In** in the Admin Portal.
   - The system fetches eligible, active, non-expired members who have **not yet voted** (`GET /api/Elections/{id}/eligible-members`).
2. **Physical Check-In (`POST /api/Elections/{id}/on-site-checkin`):**
   - Requires an authenticated **Admin** or **Observer** token (`AUTH_REQUIRED` otherwise).
   - Under `IsolationLevel.Serializable`, the endpoint verifies that the member has not already voted, writes `VoteSource = "OnSite"`, `StationId` (e.g., `DESK-1`), and an encrypted `ELEC-ONSITE-XXXX` token to `ElectionParticipationRoll`, and records the anonymized on-site vault entry in `ElectionVotes`.
   - The member receives their physical paper ballot to drop into the physical ballot box.

### 3.3 Hybrid Elections (Real-Time Cross-Channel Collision Guard)

```mermaid
sequenceDiagram
    autonumber
    actor Member as Club Member
    participant Portal as Supporter Portal (Online)
    participant Desk as Polling Desk (On-Site)
    participant API as ElectionsController (Serializable TX)
    participant Roll as dbo.ElectionParticipationRoll

    alt Scenario A: Member votes Online first, then tries Physical Desk
        Member->>Portal: Cast Online Ballot
        Portal->>API: POST /votes
        API->>Roll: Insert (MembershipId, Source="Online") -> Committed
        Note over Desk: Member immediately removed from On-Site Eligible Voter List
        Member->>Desk: Requests physical ballot at congress desk
        Desk->>API: POST /on-site-checkin
        API->>Roll: Serializable check -> MembershipId already present
        API-->>Desk: HTTP 409 Conflict (Online vote already recorded)
    else Scenario B: Member checks in On-Site first, then tries Online Portal
        Member->>Desk: Verified with ID at physical station
        Desk->>API: POST /on-site-checkin
        API->>Roll: Insert (MembershipId, Source="OnSite") -> Committed
        Member->>Portal: Opens mobile app to vote again
        Portal->>API: POST /votes
        API->>Roll: Serializable check -> MembershipId already present
        API-->>Portal: HTTP 409 Conflict (On-Site check-in already recorded)
    end
```

* **Zero Synchronization Window Delays:** Both channels query and write to the identical unique constraint (`UQ (CampaignId, MembershipId)`) inside `IsolationLevel.Serializable`. There is no batch sync delay—protection is instantaneous to the millisecond.

---

## 4. Real-Time Visibility: Live Turnout Monitor (`ElectionTurnoutMonitor.tsx`)

During live Online, On-Site, or Hybrid voting, board members and observers monitor election health from **Elections → Live Turnout Monitor** in `/admin`:

* **Toplam Katılım (Turnout):** Live count and turnout percentage against frozen eligible voters (e.g., `64 / 72` — `%88.9`).
* **Online Kanal:** Real-time count of portal-cast electronic ballots.
* **Sandık / Fiziki Masa:** Real-time count of verified physical desk check-ins.
* **Denetim Dengesi (Reconciliation Balance):** Live check of the Golden Equation (`Roll.Count() == Vault.Count()`), displaying **`DENGELİ (BALANCED)`** when synchronized or raising an alert if any discrepancy occurs.
* **Election Votes Analytics (`ElectionVoteListStable.tsx`):** Displays sealed vault entries (with voter identities omitted), candidate tallies/shares when closed or authorized, and real-time voting pace telemetry.
