### Description
Update specified crash detect. Only field that currently can be updated is 'status'.

### Resource URI
```
/rest/v1/applications/<applicationId>/crashDetects/<crashDetectId>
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
  "status" : "<status>",  // Status of crash detect. Options: [new, archived]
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
301  CRASH_DETECT_ID_REQUIRED
305  APPLICATION_ID_REQUIRED
602  CRASH_DETECT_NOT_FOUND
605  APPLICATION_NOT_FOUND
```

