What rSkybox is NOT
* rSkybox is not an analytics platform for measuring and reporting on user actions.
* rSkybox is not a performance management platform for monitoring the performance of an application and it's various components
* rSkybox is not a testing platform for doing QA of an application

A KEY point of rSkybox is the focus is on the User's Perspective.  Many of the tools and services that fall into one of the categories mentioned in "what rSkybox is not" take a technical or developer's perspective of the application.  There is nothing wrong with that -- it just one of the things that makes rSkybox different.  EVERYTHING it monitors and reports on is from the user's perspective.

rSkybox is about "value" assurance.  We feel the value of an application from a user's perspective can be categorized into three key aspects:
* what the app does -- features
* how easy it is to do it -- usability
* how well it does it  -- we feel this is an unnamed concept in the software industry -- it is the focus of rSkybox.

Unnamed Concept
Some would call this quality.  But that's not correct (in our opinion). The focus of quality assurance is before an application is released -- the focus for rSkybox is after an application is released into the wild.  Quality is about eliminating defects, but many issues that impact "how well an app performs" are not defects at all or are not best described as a "defect".

What rSkybox Goals
1 identify all problems
2 informs the application team when there is a problem
3 helps debug and resolve the problem

Below, the rSkybox features are placed into one of these three categories based on which goal it helps achieve. For each feature, the target release is identified (beta1, beta2, etc).

Identifies All Problems
* (beta 1) rSkybox agent in mobile device identifies crashes and ALL other types of errors. All issues are identified. This could be a defect in the application code, using a deprecated feature of the mobile OS, a problem interfacing with an external service, bad data in the datastore, low memory on the mobile device, etc.

Informs the Application Team When there is a Problem
* (beta 1) all rSkybox features are 100% accessible from any mobile device
* (beta 1) same problem from multiple mobile devices are summarized into a single thread or incident. A statistical sampling of detailed logs are taken, but not all logs are saved. We believe "less is more" here.
* (beta 1) a severity is automatically assigned by rSkybox. User can adjust sensitivity via user preferences.
* (beta 1) notifications to the application team is either via text messages or email.  Notifications are throttled by rSkybox and delivered as digest messages.  A user can specify how frequently to receive notification messages.
* (beta 1) Any application team member can switch an incident to "stealth mode". In stealth mode, stats continue to be kept on an error, but notifications are disabled.  When a user views an incident in rSkybox they will be able to see the current stats (total count, # of users impacted, etc)

Helps Debug and Resolve the Problem
* 