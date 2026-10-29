### **Description**

The Sign Up page allows new users to create a Matter Forte account. It collects the user’s full name, email address, password, and password confirmation.

The page also displays “I am signing up as” with an Admin role. The design does not show whether this is a fixed role or a selectable option. Its behaviour must follow the agreed registration rules, and the backend must determine whether the user is authorised to receive administrative access.

Users submit the form through Create Account. Existing users can return to Login, while the Terms of Service and Privacy Policy links let users review the relevant information before registering.

The page should explain validation problems clearly and provide feedback while account creation is processing.

**### User stories**
1. Account creation: As a new user, I want to enter my name, email, and password so that I can create a Matter Forte account.
2. Role clarity: As a new user, I want to understand the role associated with my account so that I know what type of account I am creating.
3. Password confirmation: As a new user, I want to confirm my password so that I can detect typing mistakes before registering.
4. Validation feedback: As a new user, I want clear messages about invalid or missing information so that I can successfully complete registration.
5. Legal information: As a new user, I want to review the Terms of Service and Privacy Policy so that I can understand the conditions of using the application and how my information is handled.
6. Existing account access: As an existing user, I want a Login link so that I can sign in without creating another account.

****Acceptance criteria****
1. Page content
   - The Matter Forte logo and “Create Your Account” heading are displayed.
   - The role area is displayed.
   - Full name, email, password, and password confirmation fields are displayed.
   - Create Account, Login, Terms of Service, and Privacy Policy controls are available.
2. Role handling
   - The role area clearly identifies the account type being requested.
   - If registration uses a fixed role, it is displayed as non-editable information.
   - If role selection is supported, only roles permitted by the agreed registration rules are offered.
   - The backend validates the requested role.
   - Changing a value on the device cannot grant unauthorised administrative access.
3. Full name and email
   - Full name and email are required.
   - A name containing only spaces is rejected.
   - The full-name field supports spaces and common name characters, including hyphens and apostrophes.
   - Leading and trailing spaces are removed from name and email values.
   - Email format is validated before submission.
4. Password and confirmation
   - Both password fields are required and masked.
   - The password must satisfy the application’s agreed password policy.
   - Password requirements are communicated to the user.
   - Password confirmation must exactly match the password.
   - A mismatch displays a clear message and prevents submission.
   - Password values are not trimmed, changed, or included in logs.
5. Successful registration
   - Submitting valid information creates one account with the authorised role.
   - Successful account creation is clearly communicated.
   - The user is directed to the agreed next step, such as email verification, Login, or the main application page.
   - The chosen destination is defined before implementation is completed.
6. Registration failures
   - A duplicate email does not create an additional account.
   - An existing-account response provides an appropriate next step under the application’s account-disclosure policy.
   - Network and service failures display an understandable message.
   - Failed requests preserve non-sensitive information, such as full name and email, so users can retry.
7. Loading behaviour
   - A loading state appears during account creation.
   - Additional submissions are prevented while the request is processing.
   - Loading ends when the request succeeds or fails.
8. Navigation and legal links
   - Selecting Login opens the Login page.
   - Terms of Service opens the correct terms content.
   - Privacy Policy opens the correct privacy content.
   - Reviewing legal information does not unnecessarily discard entered form details.
9. Accessibility and mobile use
   - All fields and controls have accessible labels.
   - Validation messages identify the relevant fields.
   - The form supports scrolling when needed.
   - The keyboard does not prevent access to the remaining fields or Create Account button.

Priority level: P1 — High