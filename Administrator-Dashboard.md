**Description**
Provides administrators with an overview of Matter Forte’s activity. The page displays total users, active internships, pending approvals, reported issues, and recent account activity. It also provides shortcuts for adding and managing users, notifications, and navigation to other administration pages.

**User stories**
- As an administrator, I want to view platform statistics so that I can monitor platform activity.
- As an administrator, I want to see pending approvals and reported issues so that I can address outstanding tasks.
- As an administrator, I want to add and manage users so that I can maintain platform accounts.
- As an administrator, I want to review recent activity so that I can track changes.

**Acceptance criteria**
1. Only authenticated administrators can access the page.
2. Display the “Administrator Dashboard” title and introductory text.
3. Display current totals for users, active internships, pending approvals, and reported issues.
4. Selecting pending approvals or reported issues opens the corresponding list.
5. Selecting “Add User” opens the user creation flow.
6. Selecting “Manage Users” opens the user management page.
7. Recent activity displays the user’s name, action, and timestamp, ordered from newest to oldest.
8. Selecting the notification icon opens notifications.
9. Bottom navigation provides access to Home, Users, Approvals, and Settings, with Home highlighted.
10. Provide loading, empty, and error states.
11. Match the approved wireframe’s colours and layout, with accessible controls, responsive sizing, and scrolling where needed.

Priority: High — Must have
Supports essential platform monitoring and administration.