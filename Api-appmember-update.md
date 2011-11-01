### Description
Update specified application member. Only fields that currently can be updated are: 'role' and 'status'.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/applications/<applicationId>/appMembers/{appMemberId}

### Method
HTTPS PUT

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
200  Success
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
301  CRASH_DETECT_ID_REQUIRED
602  CRASH_DETECT_NOT_FOUND
```
