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
5. User enters first name, last name, username and password and clicks the register button.
6. System
  * verifies email address is unique
  * creates a new user in the 'pending' status and stores user data
  * sends a verification email to user
  * displays a confirmation page indicating email verification has been sent
7. End of use case.

## Extensions
### Register with Google Account
(alternate step 5 from Main Scenario)

5. User clicks on 'register with google account'
6. System displays form with:
  * first name input field
  * last name input field
7. User completes name fields and clicks submit
8. System checks if user is currently logged in with google account. If so, goto to step 12. Otherwise ...
9. System redirects user to Google login screen
10. User logs into Google account using Google account credentials.
11. Google verifies login and redirects to rskybox
12. System displays rskybox web application homepage

### Email Address is Not Unique
(alternate step 6 from Main Scenario)

  6. System determines email address is already used and redisplays the registration page with an appropriate error message
  7. User enters a new email address and clicks the register button
  8. continue in Main Scenario with step 6
