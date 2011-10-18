### Description
Get detailed information on the specified beta tester.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/betaTesters/{betaTesterId}

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"   : "<status message of request>",  // contains success indication or error message if API
                                                  // request fails
  "id"          : "<beta_tester_id>",             // exact same beta tester ID that was passed in via the URL
  "userName"    : "<user_name>",                  // User name of beta tester. Could be email address, etc.
  "application" : "<application>",                // The application name that is being beta tested.
  "version"     : "<version>",                    // Application version number that is currently being used
                                                  // by the beta tester.
  "instanceUrl" : "<instance_url>",               // URL of service being accessed by application, if any.
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
304  BETA_TESTER_ID_REQUIRED
604  BETA_TESTER_NOT_FOUND
```

