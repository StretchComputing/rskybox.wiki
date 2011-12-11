### Description
Update specified application. Only field that currently can be updated is 'version'.

### Resource URI
```
/rest/v1/applications/{applicationId}
```

### Method
HTTPS PUT

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Returns
```
200  Success
401  Unauthorized
500  Internal Server Error
```

### JSON Input
```
{
  "version" : "<version>",  // New version of application.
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
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
605  APPLICATION_NOT_FOUND
```

### TODO
```
Allow the token to be changed.
```
