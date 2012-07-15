### Description
Get detailed information on the specified stream.

### Resource URI
```
/rest/v1/applications/<applicationId>/streams/<streamId>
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
  "apiStatus"       : "<status message of request>",  // contains success indication or error message if API
                                                      // request fails
  "id"              : "<stream_id>",                  // exact same stream ID that was passed in via the URL
  "status"          : "<status>",                     // stream status
  
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
221  APPLICATION_NOT_AUTHORIZED  (applicationId specified does not match the calling application)
305  APPLICATION_ID_REQUIRED
323  STREAM_ID_REQUIRED
605  APPLICATION_NOT_FOUND
XXX  STREAM_NOT_FOUND
```