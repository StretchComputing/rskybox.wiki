### Description
Update specified stream. Only field that currently can be updated is 'status'. Currently, can only be used to close a stream.

### Resource URI
```
/rest/v1/applications/<applicationId>/streams/<streamId>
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
  "status" : "<status>",  // Requested new status of stream. Options: [closed]. Can only be used to close stream.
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
201  INVALID_STATUS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
221  APPLICATION_NOT_AUTHORIZED  (applicationId specified does not match the calling application)
305  APPLICATION_ID_REQUIRED
323  STREAM_ID_REQUIRED
605  APPLICATION_NOT_FOUND
610  STREAM_NOT_FOUND
```