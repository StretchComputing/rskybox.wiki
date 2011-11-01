### Description
Update specified application. Only field that currently can be updated is 'version'.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/applications/{applicationId}

### Method
HTTPS PUT

### Authentication Required
No

### Authorization
Currently open to all users.

### JSON Input
```
{
  "version" : "<version>",  // Current version of application.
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
605  APPLICATION_NOT_FOUND
```
