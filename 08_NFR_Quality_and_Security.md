# NFR, Quality, and Security Baseline (PFD_RoyaltyandCampaigns)

## Reliability
- NFR-R-01: Public and admin screens must handle null or partial payloads safely.
- NFR-R-02: API failures must return actionable responses without exposing internals.
- NFR-R-03: Point balances and campaign scores must be reproducible from source events.
- NFR-R-04: Election vote counts and certified winners must be reproducible from immutable vote records and certification audit logs.

## Performance
- NFR-P-01: MVP design must support 10,000+ fans.
- NFR-P-02: Card or QR validation must be near real time for operational usage.
- NFR-P-03: Leaderboard queries must remain responsive for active campaign periods.

## Usability
- NFR-U-01: Admin navigation and page hierarchy remain consistent with the shared admin pattern.
- NFR-U-02: Forms provide clear validation feedback and import result explanations.
- NFR-U-03: Activity and points explanations are understandable to admins and fans.

## Localization
- NFR-L-01: Visible text supports target languages.
- NFR-L-02: Character encoding remains correct for all locales.

## Data Integrity
- NFR-D-01: Inputs are trimmed, typed, and length-limited.
- NFR-D-02: Referential links between fan, membership, purchases, events, and campaign scores are preserved.
- NFR-D-03: Import operations are auditable and support duplicate handling.
- NFR-D-04: One-vote-per-member rules and candidate-to-member links are enforced by durable data constraints.

## Security
- NFR-S-01: Production secrets are externalized.
- NFR-S-02: HTTPS is enforced in production.
- NFR-S-03: Auth token or session handling follows secure defaults.
- NFR-S-04: Role-based access control limits admin operations by function.
- NFR-S-05: Fan personal data and membership data are handled according to privacy requirements.
- NFR-S-06: Election voting must validate active-member eligibility and prevent unauthorized ballot submission or result tampering.

## Operability
- NFR-O-01: Backup and restore runbook exists and is tested.
- NFR-O-02: Logging and health checks exist for UI, API, and campaigns engine.
- NFR-O-03: Rollback steps are documented and executable.
- NFR-O-04: Recalculation and import operations produce auditable logs.
- NFR-O-05: Election state changes, candidate approvals, vote submissions, and certifications produce auditable operational logs.
