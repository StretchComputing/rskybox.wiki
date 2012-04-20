# rSkybox
Watch your app from the best seat in the house ...

## What is rSkybox?
rSkybox is a 'application intelligence' tool that goes beyond analytics by ensuring your mobile application continually provides the value to end users that you intended it to provide. Implemented as a cloud-based service that is 100% accessible from any type of mobile device, rSkybox is available as a subscription service where you only pay for what you use.

To use rSkybox, a developer includes the rSkybox library inside their iOS, Android or HTML5 app and then inserts "smart logs" statements that invoke the rSkybox agent. Any issues detected are reported to the rSkybox service. Issues reported by multiple mobile clients are combined into common "incident" threads and -- based on user preferences -- are sent to members of the application team as either emails, text messages or both.   Each incident provides summary info (how many times the issue occurred, when it happened and an auto generated severity), device contextual info (platform, OS version, browser type, browser version, etc) as well as application contextual information (the last 20 actions the user performed as well as stack trace when appropriate). At any time, a user can generate a detailed incident report formatted so it can be readily used to create an ticket in any of the many issue tracking tools.

## Current Challenges
The software industry is constantly advancing. Today, it is possible for any size company to deploy a mobile application to the cloud thereby making it available to users literally across the globe. Sounds cool and it is, but with new technologies come new challenges. For example:

* high levels of innovation dictate that applications be released as soon as possible and as often as possible
* the client side code runs in a variety of smart phones that are widely distributed 
* server side code is deployed to the cloud, not your own servers
* applications are built on top of existing web services like analytics, geolocation, facebook, search, etc

Translation -- mobile applications are composed of many interconnected pieces that run in many different places where the pieces are constantly evolving. So how do you deal with that?

## Conventional Wisdom
In software development, much of the conventional wisdom focuses on eliminating defects. This is achieved using strategies like the following:

* Agile development processes that enhance the development team's understanding of the application requirements that are by nature constantly changing.
* Build the applications as a series of iterations.  The argument is complex entities in software or any other industry are never built in a single step but rather evolve in a series of steps over time.
* Leverage automated testing.  Manual testing is too difficult and time consuming to repeat every time a new version of the application is released.

At rSkybox, we believe conventional wisdom falls short.

## "r" Philosophy
We acknowledge and even emphasize that application problems cannot be prevented, therefore they need to be dealt with quickly, intelligently and completely. Are we saying developers should abandon the best practices described above?  No, these approaches are still the key strategies for building a quality product. But these approaches fall short because they are based primarily on the premise that in order to deliver a quality experience to the user, quality must be ensured before the application is put into the user's hands. Our contention is this "_quality goes in before the name goes on_" approach was never fully achievable and with advent of mobile and cloud technologies, it is even less so.

### Here's why ...
* Agile processes are a powerful way for a development team to bring clarity and understanding to application requirements and issues, but the team is always enhancing their understanding meaning defects will inevitably be introduced.
* Iterating on the application before releasing it will uncover many unexpected issues, but releasing it is just another iteration in a series of iterations. And like all the iterations before it, expect to find problems.
* Automated tests are a powerful way to run and verify every single line of code, but the test environment can never perfectly emulate the real environment. So code that works during testing can still encounter problems once it goes live.
* Finally, conventional wisdom primarily addresses quality by preventing defects. Not all problems are defects. For example:
    * The cloud based server hosting your app becomes overloaded and begins to respond slowly or not at all.
    * The Facebook service you are using was upgraded and they (not you) introduced a bug that is preventing some (not all) of your users from logging in.
    * The new iPhone feature that your app calls doesn't work on older iPhones and your app is crashing every time a user invokes that feature.  There are many permutations and combinations of iPhone software and hardware.  It is difficult and expensive to test your app on all of them.  And on the Android platform, it's an order of magnitude worse.

A bit confusing?  We agree.  That's why we built rSkybox.

## What rSkybox does
* inform you at the early signs of a problem
* help you identify the cause of the problem
* assist with verification so you can know with confidence that the problem is resolved correctly and completely

Wow, that sounds simple. It is. rSkybox strives to make it as simple to do as it is to say.

## How we do it
### Active Participation
A key to rSkybox's innovation is the technique used to solicit participation both from the mobile devices and from the mobile users themselves when appropriate.  In addition to the traditional monitoring, there is an ongoing interaction between the application development team, rSkybox's centralized processes as well as rSkybox's mobile 'agent' embedded in the mobile devices being monitored.

### Automation
As stated, a key goal of rSkybox is simplicity which is achieved by letting the rSkybox service do a lot of the heaving lifting. Developers who have spent hours analyzing log files have often thought "_there must be a better way_". Our approach is to automatically analyze the details, leverage the embedded agents for supporting information and then present a clean conceptual view consisting of incidents, severity and appropriate notification.

### Leveraging Technology
In a sort of 'fight fire with fire' strategy, rSkybox is built using the same mobile/cloud infrastructure that has resulted in some of the challenges it was designed to mitigate. rSkybox is 100% mobile and runs on any type of smart phone. It is deployed to the cloud and can be leveraged from any type of application (and even from the server).

## So may we suggest ...
rSkybox is not revolutionary. Rather it applies emphasis and innovation to a key aspect of application development that is finally getting the attention it deserves. That is, knowing your application is continually providing the value to users it was intended to provide. Here is what we suggest:

* develop using best practices with the goal of creating an application with zero defects
* release your application as frequently as the rate of innovation demands
* expect problems to occur and be prepared when they happen
* rely on 'intelligence', not users to report problems because even users that can often won't
* when a problem occurs, resolve it quickly and completely
* and then, rest in the confidence that your users are enjoying the experience that you had invisioned

Isn't that what it is all about?