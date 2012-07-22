### Description
Get a list of active streams sorted in 'date' descending order.

### Resource URI
```
/rest/v1/applications/<applicationId>/streams
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Parameters
```
NA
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
  "apiStatus"         : "<status message of request>",  // contains success indication or error message if API
                                                        // request fails
  "streams" : [ {
    "id"             : "<stream_id>",        // unique ID of stream
    "endUserId"      : "<end_user_id>",      // ID of end user if end user has joined the stream
    "memberId"       : "<member_id>",        // ID of member if member has joined the stream
    "createdDate"    : "<created_date>",     // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
    "status"         : "<status>",           // Possible values: [init, open, closed]
    "name"           : "<name>",             // unique name/label assigned to the log by the client application code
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