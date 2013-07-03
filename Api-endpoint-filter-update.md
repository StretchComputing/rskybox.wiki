### Description
Update specified endpoint filter. Only field that currently can be updated is 'active'. 

### Resource URI
```
/rest/v1/applications/<applicationId>/endpointFilters/<endpointFilterId>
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
401  Authorization Error
500  Internal Server Error
```

### JSON Input
```
{
  "active" : <boolean>,  // Set active to either true or false.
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
221  APPLICATION_NOT_AUTHORIZED  (applicationId specified does not match the calling application)
305  APPLICATION_ID_REQUIRED
329  ENDPOINT_FILTER_ID_REQUIRED
430  INVALID_ACTIVE_PARAMETER
605  APPLICATION_NOT_FOUND
611  ENDPOINT_FILTER_NOT_FOUND
```