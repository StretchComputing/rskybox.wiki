## Main Success Scenario
1. User requests rskybox.com
2. System displays homepage including a "login" link
3. User clicks on the login link
4. System displays the login screen with:
  * first name input field
  * last name input field
  * username/email input field
  * password input field
  * link for alternate registration with google account.
5. User enters first name, last name, username and password and clicks login button.
6. System
  * verifies email address is unique
  * creates a new user in the 'pending' status and stores user data
  * sends a verification email to user
  * displays a confirmation page indicating email verification has been sent
7. End of use case.

## Extensions
### Register with Google Account
5a. User clicks on 'register with google account'
6a. System displays form with:
  * first name input field
  * last name input field
7a. User completes name fields and clicks submit
8a. System checks if user is currently logged in with google account. If so, goto to step 12a. Otherwise ...
9a. System redirects user to Google login screen
10a. User logs into Google account using Google account credentials.
11a. Google verifies login and redirects to rskybox
12a. System displays rskybox web application homepage
