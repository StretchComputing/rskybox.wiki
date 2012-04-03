### User Story
* An unique issue is reported by a mobile client based on the error ID and version of the application.
* rSkybox begins to monitor the issue (via memcache for efficiency)
* If the issue is an error or exception, an incident is created immediately. 'watch' level are watched w/o incident.
* rSkybox assigns a severity to the incident.
* rSkybox queues up a notification to members of the applications.  All changes in severity result in a notification.
* rSkybox continues to monitor the incident. The first twenty reported logs are saved. After that, statistical sampling is done with preference given to other clients and different versions of the app reporting the same problem.
* As more of the same issue are reported, thresholds are checked and rSkybox will increase the severity as appropriate.
* If the number of times the same issue is reported exceeds a threshold, rSkybox will auto throttle the clients and turn the issue off until member intervention.
* As members view the incident, they each can 'vote' the severity of the incident up or down.
* A member can close an incident. This archives it as well. 
* A member can add a note to an incident at any time (even after it is closed)
* A member can request an incident report that will be emailed to them in a very detailed format.  For now, the member can copy-and-paste the report to create an issue in their issue tracking service.

### Types of Incidents
* an specific issue (and all of its occurrences) logged by the code
* end user difficulties (too many issues reported by the same user)
* server problems (maybe this is the same as the first one)
* user reported problems (can still send app actions context even if issue manually reported)