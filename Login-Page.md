**### Description**

The Login page allows existing Matter Forte users to access their accounts using an email address and password.

The page contains a welcome heading, the Matter Forte logo, an email field, a password field, a Login button, and a Sign Up link for users who do not have an account.

It should guide users through signing in by identifying missing or incorrectly formatted information, showing progress while a login request is being processed, and explaining unsuccessful attempts.

The registration prompt should read “Don’t have an account? Sign Up.” The design currently says “Already have an Account? Sign Up,” which does not match the purpose of the link.

**### User stories**
1. Account access: As a registered user, I want to enter my email address and password so that I can securely access my account.
2. Input validation: As a user, I want the form to identify missing or invalid information so that I can correct it before submitting.
3. Login feedback: As a user, I want to know when my login request is processing or has failed so that I understand what to do next.
4. Registration navigation: As a new user, I want a Sign Up link so that I can create an account.
5. Accessible form use: As a user who relies on assistive technology, I want clearly labelled fields and controls so that I can complete the login process.

### **Acceptance criteria**
1. Page content
   - The page displays the welcome heading and Matter Forte branding.
   - Email and password fields are displayed.
   - A Login button is displayed.
   - The text “Don’t have an account? Sign Up” appears beneath the form.
2. Email entry
   - The email field accepts an email address.
   - Leading and trailing spaces are removed before submission.
   - An empty email field produces a required-field message.
   - An incorrectly formatted email produces a clear validation message.
   - A suitable email keyboard is used on mobile devices.
3. Password entry
   - The password field is required.
   - Password characters are masked.
   - Password values are submitted exactly as entered, without trimming or changing characters.
   - Passwords are not included in application logs or error messages.
4. Successful login
   - Selecting Login with valid inputs submits an authentication request.
   - Valid credentials create an authenticated session.
   - The user is redirected to the application’s main page.
5. Unsuccessful login
   - Invalid credentials display a clear message, such as “Email or password is incorrect.”
   - The message does not disclose whether the email address belongs to an account.
   - The user remains on Login and can correct their details.
6. Loading and connection errors
   - A visible loading state appears while the request is processing.
   - Additional submissions are prevented until the request finishes.
   - A network or service failure displays an understandable error and allows retry.
   - The entered email is preserved after an unsuccessful request.
7. Navigation and accessibility
   - Selecting Sign Up opens the Sign Up page.
   - Inputs have accessible labels rather than relying only on placeholder text.
   - Validation messages identify the relevant field.
   - The form can be completed when the mobile keyboard is open, with scrolling available where needed.

Priority level: P1 — High