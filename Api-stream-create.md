### Description
Create/Join a point-to-point stream. If stream by this name already exits and status in 'init', then the existing stream is joined if requested "spot" is still opened. This removes an ordering dependency so that either the member or the endUser can create the stream and the second one in will just join the stream. If endUser is making request, then the "spot" is opened if stream exists but has no endUser yet. If member is making the request, then the "spot" is opened if stream exists but has no member yet.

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
  "name"     : "<name>",      // Required. Stream name used to make the connection. Must be unique
                              // among all currently active streams. Case insensitive.
  "userId"   : "<user_id>",   // Required if called by endUser. Unique ID for user that does not change over time.
  "memberId" : "<user_id>",   // Required if called by member.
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
224  NAME_ALREADY_IN_USE
305  APPLICATION_ID_REQUIRED
324  EITHER_USER_ID_OR_MEMBER_ID_IS_REQUIRED
325  NAME_IS_REQUIRED
427  STREAM_ALREADY_HAS_END_USER
428  STREAM_ALREADY_HAS_MEMBER
429  BOTH_USER_ID_AND_MEMBER_ID_SPECIFIED
605  APPLICATION_NOT_FOUND


```