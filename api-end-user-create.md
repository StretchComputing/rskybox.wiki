### Description
Create a new end user.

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
  "userName"    : "<user_name>",      // Required. User name of end user. Can be any field unique tot he user 
                                      // like authentication token, email address, etc.
  "application" : "<application>",    // Required. The application name that is being by the end user.
  "version"     : "<version>",        // Required. Application version number that is currently being used by
                                      // the end user.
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
312  USER_NAME_IS_REQUIRED
605  APPLICATION_NOT_FOUND
```

