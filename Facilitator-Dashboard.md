**Description**

The Facilitator Dashboard gives facilitators an overview of students and internships. It shows the total number of students, the number of internships, and how many students are ready for an internship or still preparing.

A Recent Students list shows student names, readiness status, and portfolio status. The sidebar provides access to Dashboard, Student, Internships, Reports, and Settings. Facilitators can also open notifications and their profile.

**User stories**
- As a facilitator, I want to see the total number of students so I know how many students I am overseeing.
- As a facilitator, I want to see the number of internships so I can keep track of internship opportunities.
- As a facilitator, I want to see how many students are ready for internships so I can identify those ready for placement.
- As a facilitator, I want to see how many students are still preparing so I can understand where support may be needed.
- As a facilitator, I want to view recent students and their progress so I can quickly check their readiness and portfolio status.
- As a facilitator, I want to open other sections from the sidebar so I can manage students, internships, reports, and settings.
- As a facilitator, I want to access notifications and my profile so I can stay informed and manage my account.

**Acceptance criteria**
1. Page content
   - The Matter Forte logo, “Facilitator Dashboard” heading, and welcome message are displayed.
   - The sidebar includes Dashboard, Student, Internships, Reports, and Settings.
2. Summary cards
   - Four cards display Total Students, Internships, Ready for Internship, and In Progress.
   - Each card shows the current number from the application’s records.
   - Cards show zero when there are no matching records.
3. Recent Students
   - The list shows each student’s name, readiness status, and portfolio status.
   - The information matches the student’s current records.
   - A clear message appears when there are no students to display.
4. Navigation
   - Each sidebar link opens the correct page.
   - The current page is clearly highlighted.
   - The notification icon opens notifications.
   - The profile icon opens the facilitator’s profile or account menu.
5. Loading and errors
   - A loading indicator appears while information is being fetched.
   - If information cannot load, the page shows a helpful message and an option to try again.
6. Access and display
   - Only signed-in users with facilitator access can open the page.
   - Text, cards, and controls remain readable and usable on supported screen sizes.

Priority: High