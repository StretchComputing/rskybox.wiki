## Possible Features

1. **Live Debugging** (90% complete)
  * Remote debug session can be activated for a specific end user.
  * Discovery:
       * Phase 1. Help screen give live debug option. User clicks and session is pending.
       * Phase 2. Via rSkybox, member creates session and ids user. Next user log connects session.
  * activated and displayed on end user screen -- not on main Client Log screen
  * implemented as a sort of "stream". End user phone would send "chunks" of logs to app engine which would store the logs in memcache, not the datastore. rSkybox client would poll app engine periodically to get log chunks
  * when member navigates off the end user detailed log page, detailed logging instantly disabled. Need ways to make sure this type of logging is not inadvertently left on.
  * Can have two App Engine instances: normal and one with detailed logging turned on -- other than that, the exact same code base.  When detailed logging is turned on the specific remote phone, the phone changes it URL to point to the detailed logging app engine instance.  So during a debug session, we would have access to detailed logging both on the client and the server!
1. **Incidents are Resources** (25% complete)
  * resource as in uniform resource identifier (URI)
  * resource is an object with "extras".  It encapsulates many things including severity, status, versions and other contextual information.
  * uses semantic web and RDF concepts, but not in implementation (future work). Unlike a SQL database, RDF supports unstructured data that is loosely coupled and can be widely distributed where each piece of data only tells part of the story.
  * all incidents have a URL/URI which can be shared via email, sms, etc. The information in an incident can be used as a starting point for a github issue or for any other issue tracking tool.  Part of the information in an incident can be "semi-private" and shared via an URL+token in an email.  If the receiver (who can be any non-member) clicks on the link, they can view many parts of the incident, but not parts that need to remain private.
  * when a device reports an issue, the new or existing incident is returned to the the device. This provides the device with an enhanced contextual information allowing "smarter" handling of the issue going forward. This could include instantly informing the end user that "the problem you just encountered is a known issue that was reported 4 days ago and is currently being investigated" or "this problem has been resolved in the new version of the app, we recommend you download the new version".
1. **Log Remote Control**
  * any rSkybox member can completely control client logging
  * all client log insertion points are "visible" to the server (reported by client, not entered by app developer)
  * member can turn any log "on" or "off" or put the log into "count only" mode (client reports counts upon request)
  * logs can be configured for all users, or one end user at a time
  * for efficiency, client log configuration can be modified via a single client/server interaction (for efficiency reasons)
1. **Severity Overlay**
  * implement a "leaky bucket" algorithm to determine severity of problem
  * each rSkybox member on options page could use a slider control to determine what severity level results in a notification
  * severity a function of: #user experiencing the problem, the total number of occurrences, wide spread, etc
  * Member voting. Similar to like/unlike buttons, developers give their input on severity - so instead of one person deciding the priority of an issue, the team decides.
1. **Activity Feed**
  * integrated directly into rSkybox -- similar to rTeam's activity feed
  * contains auto-postings (e.g. "Joe: viewed client logs",  "Terry: inactivated log xyz")
  * supports manual postings by members
  * displays thumbnail of poster right in posting
  * eventually supports special click actions (e.g. click on 'log inactivated' posting and it displays that log thread)
1. **CrowdSourcing**
  * background: a fundamental principle of rSkybox is participation of the device based on the idea a single user device can participate at a higher level than a shared resource like a server.  CrowdSourcing extends the participation to the end user. New business models are now possible with the technologies of the web, cloud and mobile. rSkybox will allow you to put your users to work for which they will receive compensation.
  * select users are asked to participate. UserTesting.com is intentionally random -- this approach is anything but random. You can select users based on hardware/software version or even their willingness to report problems.
  * ways select end users can participate
    * beta testing
    * usability testing
    * live debugging sessions (especially needed to address a hw/sw version you don't have in house)
1. **iPad Log Viewer**
  * use Rails log viewer as starting point. This provides compelling access to log files to rSkybox members.
  * leverage "touch" interface to further enhance log viewer.
  * best on iPad form factor
  * implement via HTML5 or iOS?
1. **Billboard**
  * Like advertising, dedicate a portion of the page so the company who owns the app can communicate with their end users.  Like ads, this space would not necessarily be dedicated, but could be used only occasionally. Examples include:
  * message of the day
  * promotions
  * known bugs/major bug fixes
  * simplified release notes
1. **Clients Monitoring Server**
  * rSkybox uses the server to monitor clients. But when an app uses cloud infrastructure, immediate access to how the servers is performing may not be available.
  * in this feature, each client the app runs on monitors the server interface. The combined view of all the clients creates a good indicator on how the server is functioning.
  * a key indicator could be success or failure of server calls and server call latency
  * iOS has indicator (I think) to know if wifi is working or not - so wifi problems could be filtered out
  * a report could be generated daily/weekly/monthly to show how the cloud infrastructure is performing and emailed to rSkybox members
1. **Poor Man Screen Sharing**
  * an end user having a problem could contact tech support in realtime (from the options screen)
  * perhaps Twilio could be used to set up a phone conversation
  * once activated by the end user, the support person could see exactly what the end user sees (screen mirroring)
  * mirroring would be done via simple events, not real screen sharing
  * if nothing else, during the debugging session, client phone would send detailed logs to the server via rSkybox.
  * the detailed logging would impact performance but only during the debugging session.
  * debugging session could be automated so support person not needed. User would be asked to reproduce the problem in debug mode -- need incentive for end users to do this.
1. **Social Media**
  * integrate with twitter. This includes both support a separate twitter account were all applications notifications go as well as allowing a user to have notifications sent directly to their own twitter account.
  * integrate with Google Groups (@ app could have a google group for discussion)
  * integrate with stackoverflow
1. **How We Doing Screen**
  * in a transparent way, an end user -- probably from the options page -- could bring up a "How we doing" screen.
  * screen in a dashboard sort of format would report on performance of this user's app instance, app performance overall, service availability, etc.
  * could be activated from a Billboard notice
  * could be activated from a error popup (if app is using error popups)
  * this is a report card on how the app is doing
  * this data is "verified correct" by rSkybox - and independent third party.
  * with network effect, this because a app ranking mechanism that is based on "real" data
  * candidate for HTML5 
  * have a check-in capability so that becomes an indicator of how many users are aware of a current problem
1. **Custom Notifications to End Users**
  * notify users when issues they encountered have been resolved
  * meaningful release notes that highlight issues you, as an end user, experienced and are now fixed
  * these will occur automatically as the server associates which errors a users experiences and which bugs are fixed
1. **Send code to the client in response to logging/errors**
  * Allow the user to specify messages or possibly even code to send to the user if an incident occurs.
  * UI to let user create incidents and/or add messages/code to send to the client in response to incident reports.
1. **Capture more app actions on the client**
  * Could capture many (500+) app actions for use in analysis or as needed for detailed debugging.
1. **Full Blown Issue Tracking**
  * rSkybox has full blown, integrated issue tracking
  * it's 'rethink' of issue tracking considering: social, modern interfaces and disperse teams
  * of course, an issue is created with the full context of an incident -- no data entry needed
  * in fact, I'm not sure if there is a differentiation of types of incidents. Some incidents would leverage the additional features of full issue tracking, but everything is 'tracked' at some level
  * Activity Stream is the main interface
  * team members vote on severity with equal weight
  * replies bring issue to top of stream
  * filters: none | assigned to |
  * sorting: updated date | severity

## Completed or Partially Completed

1. **Flexible Signup**
  * rSkybox members can register using an email address OR a phone number
  * allows receipt of a text message for confirmation
  * gives members a choice
  * might be more convenient for some members
1. **Notification Throttling**
  * rskybox member needs to be able to control how many notifications messages are sent
  * options might include: instant notification, max one notification every 5 mins, max one notification every hour, etc
1. **Issue Triage**
  * when viewing issues, manager could create a (stackoverflow) issue using the context provided in the issue. Manager to edit context before submitting.
  * attempt to "match" against existing issues to see if anything like this has happened before
  * Decoupled architecture. rSkybox could implement a REST API that calls a generic "Issue Tracking Inteface" service.  The calls into this generic service would support creating new issues, updating status, etc.  We could implement the "seed" of a GAE generic service and make it available for download.  Someone using rSkybox could download this partial GAE project, create a GAE application and "finish" the service by calling into whatever issue tracking software they want.
1. **Issue Threading**
  * Like Gmail, rSkybox would group like messages into a single thread.
  * hard part is auto grouping these messages
  * issue screen could have a "match" button. user could select bits and pieces of text in an issue asking rSkybox to match on these pieces of text -- a human will be much better at matching than an algorithm
  * notification messages sent summarize threaded issues
