### Description
Create a new end user. This API is idempotent (can be called multiple times with error or negative effect). When called periodically, it is used as a simulated PUSH mechanism from the server to the agent to allow the server to send information and commands to the agent (e.g. don't report this error anymore)

### Resource URI
```
/rest/v1/applications/<applicationId>/endUsers
```

### Method
HTTPS POST

### Authentication Required
Yes

### Authorization
No restriction.

### Returns
```
201  URI of this new resource is in the response message, in the “Location” header field
401  Authorization Error
500  Internal Server Error
```

### JSON Input
```
{
  "userId"      : "<user_id>",        // Required. Unique ID for user that does not change over time.
  "userName"    : "<user_name>",      // Optional. User name of end user. Does not need to be unique or same over time. 
                                      // No defined format but suggested to include a combination of the following 
                                      // fields if present: first name, last name, emailAddress, phoneNumber 
  "application" : "<application>",    // Required. The application name that is being by the end user.
  "version"     : "<version>",        // Required. Application version number that is currently being used by
                                      // the end user.
  "summary"     : "<summary_message>",// Optional. Summary info of execution environment (e.g. OS version, app version ...)
  "instanceUrl" : "<instance_url>",   // Optional. URL of service being accessed by application, if any.
}
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
}
```

### apiStatus Values
```
100  SUCCESS
305  APPLICATION_ID_REQUIRED
322  USER_ID_IS_REQUIRED
605  APPLICATION_NOT_FOUND
```
