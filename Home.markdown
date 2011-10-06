[Mobile-Pulse Notes](wiki/Notes)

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

## App Engine REST APIs
### Crash Detect
* [Create Crash Detect API](wiki/api/crash_detect/create)
* [Get a List of Crash Detects API](wiki/api/crash_detect/list)
* [Get Crash Detect Info API](wiki/api/crash_detect/get)
* [Update Crash Detect API](wiki/api/crash_detect/update)
* [Get Crash Stack Data URL](wiki/api/crash_detect/stack_data_url)

### Feedback
* [Create Feedback API]
* [Get a List of Feedbacks API]
* [Get Feedback Info API]
* [Update Feedback API]
* [Get Audio Feedback URL]

### Client Log
* [Create Client Log API]
* [Get a List of Client Logs API]
* [Get Client Log Info API]
* [Update Client Log API]

### User
* [Create User API]
* [Get a List of Users API]
* [Get User Info API]
* [Update User API]

### Beta Tester
* [Create Beta Tester API]
* [Get a List of Beta Tester API]
* [Get Beta Tester Info API]
* [Update Beta Tester API]

### Mobile Carrier
* [Get a List of Mobile Carriers API]


## Limitations
* IP Address Access Control (if enabled, user can only use LiveFeed mobile app on company wifi)
* No Push Notifications to the phone


## Enhanced Version
* approaches
  * mid server
  * update set
* allows enhanced features like IP access control workaround, push notifications, etc
