### Description
Delete specified endpoint filter. 

### Resource URI
```
/rest/v1/applications/<applicationId>/endpointFilters/<endpointFilterId>
```

### Method
HTTPS DELETE

### Authentication Required
Yes

### Authorization
```
  * A user can delete their own endpoint filters.
```

### Returns
```
200  Success
401  Unauthorized
500  Internal Server Error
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
218  USER_NOT_AUTHORIZED
329  ENDPOINT_FILTER_ID_REQUIRED
611  ENDPOINT_FILTER_NOT_FOUND
```