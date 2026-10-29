**Description**
Displays a selected student’s profile and overall progress in Matter Forte. The page includes an initials avatar, full name, email address, phone number, LinkedIn details, and start date. It also provides back navigation and an edit control for authorised users.

**User stories**
- As a user, I want to view a student’s profile so that I can access their relevant information.
- As a user, I want to view contact details so that I can communicate with the student.
- As a user, I want to see the student’s start date so that I can understand their programme timeline.
- As a user, I want to view overall progress so that I can monitor the student’s development.
- As an authorised user, I want to edit student details so that their profile stays accurate.
- As a user, I want to return to the previous list so that I can continue browsing students.

**Acceptance criteria**
1. Display the profile of the student selected from the cohort list or search results.
2. Display an initials avatar and the student’s full name.
3. Display labelled fields for Email, Phone, LinkedIn, and Start date.
4. Populate all fields with the selected student’s saved information.
5. Display a clear placeholder when an optional profile field is unavailable.
6. Display an “Overall Progress” section using the student’s recorded progress data.
7. Show an informative empty state when no progress has been recorded.
8. Selecting the edit icon opens profile editing for users with permission.
9. Successfully saved edits appear on the profile.
10. Selecting the back arrow returns to the previous list and preserves its search and scroll position.
11. Restrict profile access and editing according to the user’s permissions.
12. Provide loading and error states.
13. Match the approved wireframe, supporting scrolling, responsive sizing, readable text, and accessible controls.

Priority: High — Must have