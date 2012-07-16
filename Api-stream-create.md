### Description
Create a stream. If stream by this name already exits and status in init, then the existing stream is joined. This removes an ordering dependency so that either the member or the endUser can create the stream and the second one in will just join the stream. If the stream has already been joined by both an endUser and member (status is complete), then an error is returned.

### Resource URI
```
/rest/v1/applications/<applicationId>/streams
```

### Method
HTTPS POST

### Authentication Required
Yes.

### Authorization
Must be a member of the application.

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
500  Internal Server Error
```

### JSON Input
```
{
  "name"     : "<name>",      // Stream name.
}
```

### JSON Returned
```
{
  "apiStatus"  : "<status message of request>",  // contains success indication or error message if API request fails
  "id"         : "<stream_id>",                  // web safe ID of new stream
  "created"    : <boolean>,                      // True if stream just created, false if the stream was joined.
}
```

### apiStatus Values
```
100  SUCCESS
305  APPLICATION_ID_REQUIRED
426  STREAM_NAME_ALREADY_USED
605  APPLICATION_NOT_FOUND
```