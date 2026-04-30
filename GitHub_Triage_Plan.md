# GitHub Issue Triage and Election Prioritization

Based on the inspection of the `C:\Ersen\Projects_2025\PFD_Royalty\apps` directory, here is the assessment:
*   The `PFDRoyalty.Api` backend has extensive controllers scaffolded (Fans, Memberships, Polls, Elections, Leaderboards).
*   The `PFDRoyalty.Admin` frontend has been initialized, but the UI pages are currently empty/unbuilt.

## Proposed Changes

I will run a custom C# script against your GitHub repository using your Personal Access Token. The script will perform the following actions:

### 1. Mark Existing Functionality as "In Review"
Since the backend controllers are heavily scaffolded, I will update the state of the following backend API issues by adding an `in-review` label:
*   All `API-US` tickets related to Authentication, Fans, Points, Polls, and Campaigns (excluding Elections).

### 2. Prioritize Election Functionality
To get the Elections module fully functional and into the active sprint, I will tag the following specific issues with a `current-sprint` and `high-priority` label:

#### Frontend Election Tasks (To Be Built)
*   **[UI-US-005A]**: As an eligible club member, I can vote in an election campaign during the voting window.
*   **[UI-US-015A]**: As an admin, I can create an election campaign with nomination and voting windows.
*   **[UI-US-015B]**: As an admin, I can nominate eligible club members as election candidates and certify results.

#### Backend Election Tasks (To Be Verified/Completed)
*   **[API-US-013A]**: As a UI client, I can create election campaigns, nominate candidates, and submit member votes.
*   **[API-US-013B]**: As the system, I can block ineligible or duplicate election votes and return a certified tally.
