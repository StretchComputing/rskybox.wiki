[rSkybox Notes](wiki/Notes)

[Minimum Viable Product](wiki/Minimum-Viable-Product)

## Architecture
* 100% client based
  * any user can just down load and use
  * App Engine could provide geolocation, usage statistics, etc
  * no update sets required
* Communication
  * Uses Direct Web Services via SOAP to Service-Now instance
* Security
  * uses basic authentication in each SOAP message
  * user credentials stored on the phone (user doesn't have to log in each time)

## Project Setup
* The Eclipse project is part of the github repository. Just import the existing project into your workspace.
* There is an external build action that is disabled by default in Eclipse. To use it:
    * install the jekyll ruby gem, from the command line:
        * sudo gem install jekyll
    * enable the Jeykll build action under project Properties -> Builders

## Use Cases
* [Register for Service](wiki/use-case-register-service)
* [Create New Application](wiki/use-case-create-new-application)
* [Add User to Application](wiki/use-case-add-user-application)
* [Verify User for Application](wiki/use-case-verify-user-application)
* [View Applications Details](wiki/use-case-view-application-details)
* [Remove User from Application](wiki/use-case-remove-user-application)
* [Delete Application](wiki/use-case-delete-application)
* [Manage Users for Application]

## To Do's
* host home page on GAE
* set up HTTPS for all app access
* non-HTTPS for rskybox.com
* link to app from home page

## App Engine REST APIs
### Application API
* [Create](wiki/api-application-create)
* [List](wiki/api-application-list)
* [Get](wiki/api-application-get)
* [Update](wiki/api-application-update)

### App Member API
* [Create](wiki/api-appmember-create)
* [List](wiki/api-appmember-list)
* [Get](wiki/api-appmember-get)
* [Update](wiki/api-appmember-update)
* [Resend Member Email Verification](wiki/api-appmember-resend-member-email-verification)

### Crash Detect API
* [Create](wiki/api-crashdetect-create)
* [List](wiki/api-crashdetect-list)
* [Get](wiki/api-crashdetect-get)
* [Update](wiki/api-crashdetect-update)
* [Get Stack Data URL](wiki/api-crashdetect-stack_data_url)

### Feedback API
* [Create](wiki/api-feedback-create)
* [List](wiki/api-feedback-list)
* [Get](wiki/api-feedback-get)
* [Update](wiki/api-feedback-update)
* [Get Audio URL](wiki/api-feedback-audio_url)

### Client Log API
* [Create](wiki/api-clientlog-create)
* [List](wiki/api-clientlog-list)
* [Get](wiki/api-clientlog-get)
* [Update](wiki/api-clientlog-update)

### User API
* [Create](wiki/api-user-create)
* [List](wiki/api-user-list)
* [Get](wiki/api-user-get)
* [Update](wiki/api-user-update)
* [Delete](wiki/api-user-delete)

### Beta Tester API
* [Create](wiki/api-betatester-create)
* [List](wiki/api-betatester-list)
* [Get](wiki/api-betatester-get)
* [Update](wiki/api-betatester-update)

### Mobile Carrier API
* [List](wiki/api-mobilecarrier-list)

## Limitations
* IP Address Access Control (if enabled, user can only use LiveFeed mobile app on company wifi)
* No Push Notifications to the phone

## Enhanced Version
* approaches
  * mid server
  * update set
* allows enhanced features like IP access control workaround, push notifications, etc

# Fruition
Temporarily placing pages for Fruition here until we have enough to warrant its own repository.

* [How to Register for LiveFeed Beta](wiki/fruition-livefeed-beta)
* [FruSuite](wiki/fruition-frusuite)
