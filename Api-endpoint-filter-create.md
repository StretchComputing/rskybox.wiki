### Description
Create a new endpoint filter.

### Resource URI
```
/rest/v1/applications/<applicationId>/endpointFilters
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
  "localEndpoint"  : "<local_endpoint>",     // Required. Name of the local end point.
  "remoteEndpoint" : "<remote_endpoint>",    // Required. Name of the remote end point.                                        
}
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
   "id"       : "<endpoint_filter_id>",         // web safe ID of new endpoint filter
}
```

### apiStatus Values
```
100  SUCCESS
305  APPLICATION_ID_REQUIRED
327  LOCAL_ENDPOINT_REQUIRED
328  REMOTE_ENDPOINT_REQUIRED
605  APPLICATION_NOT_FOUND
```