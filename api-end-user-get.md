### Description
Get detailed information on the specified end user.

### Resource URI
```
/rest/v1/applications/<applicationId>/endUsers/<endUserId>
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Returns
```
200  Success
401  Authorization Error
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"   : "<status message of request>",  // contains success indication or error message if API
                                                  // request fails
  "id"          : "<end_user_id>",                // Assigned by rSkybox and used by API calls to identify the user
  "userId"      : "<end_user_id>",                // unique ID assigned by 3rd party app and passed in to rSkybox  
  "userName"    : "<user_name>",                  // User name of end user for this app. Could be email address, etc.
  "application" : "<application>",                // The application name that end user is using.
  "version"     : "<version>",                    // Application version number that is currently being used
                                                  // by the end user.
  "instanceUrl" : "<instance_url>",               // URL of service being accessed by application, if any.
  "summary"     : "<summary>",                    // environment context info like OS version, app version, etc.
  "appId"       : "<application_id>",             // will always be the same as the application_id specified in URL
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
304  END_USER_ID_REQUIRED
305  APPLICATION_ID_REQUIRED
604  END_USER_NOT_FOUND
605  APPLICATION_NOT_FOUND
```
