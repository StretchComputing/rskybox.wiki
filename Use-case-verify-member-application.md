1. Person receives email indicating they been invited to application and clicks on embedded link to activate.
2. if person already a user, system confirms person is now a registered member for this application and marks their member status as 'active'. System displays membership confirmation screen.

## Extensions
### Person is NOT a rSkybox User
(alternate step 2 from Main Scenario)

2. System detects person has outstanding membership invitation, but is not yet a user of rSkybox. System displays user registration form with email address already filled in. New user can optionally specify first and last name fields.
3. Person completes the form and clicks submit.
4. System activates person's new user account and also activates the application membership that initiated this use case. (note: it is not necessary to verify the new user's email address since the user was responding to a membership invitation via an email that was sent to them). System displays confirmation to person indicating that the user account is active and their application membership is also active.
