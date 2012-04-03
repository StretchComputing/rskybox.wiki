### User Story
* An unique issue is reported by a mobile client based on the error ID and version of the application.
  * (this is the version the user enters for the application in rSkybox, correct?)
* rSkybox begins to monitor the issue (via memcache for efficiency)
* If the issue is an error or exception, an incident is created immediately. 'watch' level are watched w/o incident.
  * (what is 'watch' level)
* rSkybox assigns a severity to the incident.
  * (how is this done? what is the initial severity?)
* rSkybox queues up a notification to members of the applications.  All changes in severity result in a notification.
  * (applications, plural?)
* rSkybox continues to monitor the incident. The first twenty reported logs are saved. After that, statistical sampling is done with preference given to other clients and different versions of the app reporting the same problem.
  * (above the identity of the incident seems to be based on the version. there will need to be some mechanism for watching for the same 'error/exception' only without regard for the version.)
* As more of the same issue are reported, thresholds are checked and rSkybox will increase the severity as appropriate.
* If the number of times the same issue is reported exceeds a threshold, rSkybox will auto throttle the clients and turn the issue off until member intervention.
  * (this will only work if the application developers have put mechanisms in their client to turn off issues)
* As members view the incident, they each can 'vote' the severity of the incident up or down.
  * (I like!)
* A member can close an incident. This archives it as well.
  * (What is the difference between 'closing' and 'archiving'?) 
* A member can add a note to an incident at any time (even after it is closed)
  * (this sort of implies that we'll have some searching capabilities so past information can be located and retrieved)
* A member can request an incident report that will be emailed to them in a very detailed format.  For now, the member can copy-and-paste the report to create an issue in their issue tracking service.
  * (some issue tracking services allow you to create issues via email. might be interesting if we could do this for the user automatically)
* A member can manually merge and/or connect incidents that they feel relate to each other.  Some sort of linking mechanism between incidents will be required.

### Types of Incidents
* an specific issue (and all of its occurrences) logged by the code
* end user difficulties (too many issues reported by the same user)
  * (so we'll need to keep records of issues per user per application per version?)
* server problems (maybe this is the same as the first one)
* user reported problems (can still send app actions context even if issue manually reported)
  * (don't quite understand the parenthetical statement above)