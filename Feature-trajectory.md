# What rSkybox is NOT
Just for absolute clarity, let me emphasize what rSkybox does NOT do.
* rSkybox is not an analytics platform for measuring and reporting on user actions.
* rSkybox is not a performance management platform for monitoring the performance of an application and it's various components
* rSkybox is not a testing platform for doing QA of an application

A KEY point of rSkybox is the absolute focus on the User's Perspective.  Many of the tools and services that fall into one of the categories mentioned in "what rSkybox is not" take a technical or developer's perspective of the application.  There is nothing wrong with that -- it just one of the things that makes rSkybox different.  EVERYTHING rSkybox monitors and reports on is from the user's perspective.

### Value Assurance
rSkybox is about value assurance (as opposed to quality assurance).  From the user's perspective, we feel the value of an application can be quantified by three key aspects:
* what the app does -- features
* how easy it is to do it -- usability
* how well it does it  -- we feel this is an unnamed concept in application development -- it is the focus of rSkybox.

### Unnamed Concept
Some would call this unnamed concept quality.  But that's not correct (in our opinion). The focus of quality assurance is before an application is released -- the focus for rSkybox is after an application is released into the wild.  Quality is about eliminating defects, but many issues that impact "how well an app performs" are not defects at all or are not best described as "defects".

### rSkybox Goals
* Identify all problems
* Informs the application team when there is a problem
* Help debug and resolve the problem

Below, the rSkybox features are grouped based on which goal they help achieve. For each feature, the target release is identified (beta1, beta2, etc).

### Identify All Problems
* (beta 1) rSkybox agent in the mobile device identifies crashes and ALL other types of errors. All issues are identified. This could be a defect in the application code, using a deprecated feature of the mobile OS, a problem interfacing with an external service, bad data in the datastore, low memory on the mobile device, etc.
* (beta 2) Threshold Smart Logs.  They are used by the rSkybox agent to report a problem when and only when an condition has consistently exceeded some threshold value.  For example, a threshold log that monitors when the application communicates to its own cloud service can monitor that connection and report when network latencies are consistently exceeding the threshold value.

### Informs the Application Team When there is a Problem
* (beta 1) all rSkybox features are 100% accessible from any mobile device
* (beta 1) same problem from multiple mobile devices are summarized into a single thread or incident. A statistical sampling of detailed logs are taken, but not all logs for the same type of problem are saved. We believe "less is more" here.
* (beta 1) a severity level is automatically assigned by rSkybox. User can adjust sensitivity via user preferences.
* (beta 1) notifications to the application team is either via text messages or email.  Notifications are throttled by rSkybox and delivered as digest messages.  A user can specify how frequently to receive notification messages.
* (beta 1/beta 2) Any application team member can switch an incident to "stealth mode". In stealth mode, stats continue to be kept on an error, but notifications are disabled.  When a user views an incident in rSkybox they will be able to see the current stats (total count, # of users impacted, etc)

### Help Debug and Resolve the Problem
* (beta 1) Every single issue reported by any mobile device contains the context captured at the time of the error. This includes:
 a stack trace if appropriate
 the last 20 (or more) user actions
 the application version
 the mobile device OS version
 etc.
* (beta 2) When a mobile device reports a problem, the rSkybox server sends the current "incident context" to the rSkybox agent in the device.  If this is the first time this specific problem was reported by any user, then there would be no context.  But typically a problem would have already been reported.  The incident context contains an end user message that might say something like "this problem was first reported 2 weeks ago and has been resolved in the latest release. We recommend you download release  2.1"  NOTE: even if a problem has been resolved from a developers perspective, it doesn't mean the user is still not encountering the problem.  An important part of resolving problems is informing the user when to upgrade.
* (beta 2) Live Debugging.  If a user is encountering a difficult problem, the developer can coordinate with the user to activate live debugging on the mobile device.  Typically, only errors are sent to the rSkybox server.  In live debug mode, even detailed debug logs are sent.  The developer can watch the logs come in on their computer in real time. So as the user recreates the problem on their device, the developer can "see" exactly what is happening in the application. Note: this will be very useful even when a developer is debugging alone.  He or she can be trying to reproduce the problem on their mobile device and at the same time watch all the logs streaming in on their computer
* (beta 2) On tough issues, a developer can request a "detailed analysis" of an incident.  In a detailed analysis, rSkybox examines the list of end users and finds a representative sample of all usage scenarios. rSkybox then communicates with the rSkybox agents that are in the identified sample and is able to determine which versions of the OS, which versions of the application, etc the error is happening on.  And just as importantly, it will also report on which version the error is NOT happening on.