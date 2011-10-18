### Description
Create a new beta tester.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/betaTesters

### Method
HTTPS POST

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
201  URI of this new resource is in the response message, in the “Location” header field
500  Internal Server Error
```

### JSON Input
```
{
  "userName"    : "<user_name>",      // Required. User name of beta tester. Could be email address, etc.
  "application" : "<application>",    // Required. The application name that is being beta tested.
  "version"     : "<version>",        // Required. Application version number that is currently being used by
                                      // the beta tester.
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
```

