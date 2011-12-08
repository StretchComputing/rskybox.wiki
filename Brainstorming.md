## Possible Features

1. **Billboard**. Like advertising, dedicate a portion of the page so the company who owns the app can communicate with their users.  Like ads, this space would not necessarily be dedicated, but could be used only occasionally. Examples include:

  * message of the day
  * promotions
  * known bugs/major bug fixes
  * simplified release notes

2. **Flexible Signup** using an email address OR a phone number.

  * allows receipt of a text message for confirmation
  * gives users a choice
  * might be more convenient for some users

3. **Severity Overlay**

  * implement a "leaky bucket" algorithm to determine severity of problem
  * each user on options page could use a slider control to determine what severity level results in a notification
  * severity a function of: #user experiencing the problem, the total number of occurrences, wide spread, etc

4. **Clients Monitoring Server**

  * rSkybox uses the server to monitor clients. But when an app uses cloud infrastructure, immediate access to how the servers is performing may not be available.
  * in this feature, each client the app runs on monitors the server interface. The combined view of all the clients creates a good indicator on how the server is functioning.
  * a key indicator could be success or failure of server calls and server call latency
  * iOS has indicator (I think) to know if wifi is working or not - so wifi problems could be filtered out)
  * a report could be generated weekly to show how the cloud infrastructure is performing

5. **iPad Log Viewer**

  * use Rails log viewer as starting point. This provides compelling access to log files.
  * leverage "touch" interface to further enhance log viewer.
  * implement via HTML5 or iOS?

6. **Poor Man Screen Sharing**
  * a user having a problem could contact tech support in realtime (from the options screen)
  * perhaps Twilio could be used to set up a phone conversation
  * once activated by the user, the support person could see exactly what the user sees (screen mirroring)
  * mirroring would be done via simple events, not real screen sharing
  * if nothing else, during the debugging session, client phone would go into detailed logging to the server via rSkybox.
  * the detailed logging would impact performance but only during the debugging session.

7. **Live Debugging**
  * admin could turn on debugging/logging right inside of the application itself via some backdoor

8. **Issue Triage**
  * when viewing issues, manager could create a (stackoverflow) issue using the context provided in the issue. Manager to edit context before submitting.
  * attempt to "match" against existing issues to see if anything like this has happened before

