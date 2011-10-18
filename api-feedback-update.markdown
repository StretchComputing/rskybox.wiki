### Description
Update specified feedback. Only field that currently can be updated is 'status'.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/feedback/{feedbackId}

### Method
HTTPS PUT

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
500  Internal Server Error
```

### JSON Input
```
{
  "status" : "<status>",  // Status of feedback. Options: [new, archived]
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
300  FEEDBACK_ID_REQUIRED
601  FEEDBACK_NOT_FOUND
```

