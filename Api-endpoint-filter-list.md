### Description
Get a list of endpoint filters for this application. 

```
Two types of endpoint filters are returned in the list: existing filters created earlier by this member and 
'potential' filters that are derived (in an unspecified way) from incident events the server has historically
received. The two types of filters are differentiated by the 'id' field -- existing filters have an id,
potential filters do not.
```

### Resource URI
```
/rest/v1/applications/<applicationId>/endpointFilters
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Parameters
```
None
```

### Returns
```
200  Success
401  Authorization Error
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
  "endpointFilters" : [ {
    "id"          : "<endpoint_filter_id>",    // Assigned by rSkybox and used by API calls to identify the end point
                                               // filter. (as described above, 'potential' filters have no id)
    "active"      : <boolean>,                 // True if the filter is active, false otherwise. Potential filters
                                               // will always be false (inactive).
    "localEndPoint"  : "<local_endpoint>",     // Name of the local end point.
    "remoteEndPoint" : "<remote_endpoint>",    // Name of the remote end point.                                        
    "appId"       : "<application_id>",        // will always be the same as the application_id specified in URL
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
605  APPLICATION_NOT_FOUND
```