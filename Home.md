# Welcome to the PFD Royalty & Campaigns Wiki

## 🎯 The Business Case

Sports clubs and fan organizations have traditionally struggled to capture a holistic view of fan engagement. While ticket sales and merchandise purchases are tracked, a true fan's loyalty extends far beyond financial transactions. Fans attend community gatherings, participate in club elections, vote in match polls, and refer friends.

**PFD Royalty** is an MVP fan engagement, loyalty, and campaigns platform designed to bridge this gap. It provides a modular architecture to track, reward, and gamify the entire fan experience.

## 🤔 Why This Platform is Needed

1. **Holistic Fan Profiles:** It maintains verified fan membership data synchronized from external systems, giving administrators a single source of truth for who their active fans are.
2. **Unified Points Engine:** It provides a robust rules engine to convert qualifying activities (purchases, attendance, referrals, etc.) into auditable Loyalty Points.
3. **Dynamic Campaigns:** Administrators can define new engagement campaigns (like "Attend 5 matches to earn a badge") and scoring rules without requiring any code changes.
4. **Secure Elections:** It natively supports club elections, handling candidate nomination, strict active-member eligibility validation, time-bounded voting, and transparent result certification.
5. **Fan Gamification:** By tracking points and activities, the platform generates leaderboards and allows fans to share their rankings on social media, driving organic growth.

## 🛠️ How to Use This Platform

### For Administrators (Admin Portal)
Administrators will use the React-based **Admin UI** to configure the system. Core workflows include:
*   **User Management:** Importing external fan profiles and processing membership payments.
*   **Event Logging:** Registering purchases, scanning Fan QR codes for event access, and validating attendance.
*   **Campaigns & Polls:** Creating match polls, setting up targeted campaigns, and configuring the rules for how many points an activity is worth.
*   **Elections:** Nominating club members for office, opening voting windows, and certifying the final tally.

### For Supporters (Public App)
Fans interact with the system through a streamlined, mobile-friendly **Public UI** where they can:
*   View their current membership status and Loyalty Points balance.
*   Participate in match polls and cast secure votes during club elections.
*   Track their progress on global leaderboards.
*   Review their activity history (what they bought, what they attended).

---

## 📚 Documentation Navigation
Use the sidebar to explore the technical documentation, including:
*   **Project Charter & Scope:** Details on MVP boundaries and success metrics.
*   **User Stories (UI & API):** The backlog items driving the platform's development.
*   **Domain Schema:** Database models and Entity-Relationship designs.
*   **Architecture & APIs:** The technical blueprints for the .NET 9 API and React Frontend.

*This wiki is the single source of truth for the PFD Royalty project's technical and operational design.*
