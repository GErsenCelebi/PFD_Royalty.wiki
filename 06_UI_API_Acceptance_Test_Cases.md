# UI and API Acceptance Test Cases (PFD_RoyaltyandCampaigns)

## UI Acceptance
- UI-AT-001: Valid admin credentials open the admin dashboard.
- UI-AT-002: Invalid credentials show login failure.
- UI-AT-003: Protected routes redirect when unauthenticated.
- UI-AT-004: Fan list, membership list, and import result screens render from API data.
- UI-AT-005: Fan create and edit forms enforce required validations.
- UI-AT-006: Poll creation and campaign creation forms save valid payloads.
- UI-AT-007: Leaderboard screen renders ranking data and campaign filters correctly.
- UI-AT-008: Public poll participation is blocked after poll closing time.
- UI-AT-008A: Election ballot is visible only to eligible members during the configured voting window.
- UI-AT-008B: Admin election campaign form saves office, nomination dates, voting dates, candidate list, and status transitions.
- UI-AT-009: Fan activity history displays mixed event types without UI failure.
- UI-AT-010: Language switching updates visible labels.

## API Acceptance
- API-AT-001: Auth endpoint returns success for valid credentials.
- API-AT-002: Auth endpoint returns proper error for invalid credentials.
- API-AT-003: Fan list endpoint supports pagination and filtering.
- API-AT-004: Fan detail endpoint returns profile, membership, and balance shape as documented.
- API-AT-005: Fan profile import logs valid, duplicate, and invalid rows.
- API-AT-006: Membership import activates or renews memberships for valid rows.
- API-AT-007: Card or QR validation endpoint logs an access event for eligible fans.
- API-AT-008: Purchase registration generates a point earning event and corresponding ledger record.
- API-AT-009: Attendance or referral events can qualify for points when active rules exist.
- API-AT-010: Poll response submission obeys poll closing rules.
- API-AT-011: Campaign score recalculation reflects qualifying events inside the campaign window.
- API-AT-012: Leaderboard endpoint returns ordered campaign rankings.
- API-AT-012A: Election candidate nomination rejects members who are inactive or already nominated for the same office when duplication is not allowed.
- API-AT-012B: Election vote submission accepts one vote from an eligible member inside the voting window and rejects duplicates or late votes.
- API-AT-012C: Election result endpoint returns candidate vote counts and certified winner after certification.
- API-AT-013: Validation and processing errors return readable message bodies.
