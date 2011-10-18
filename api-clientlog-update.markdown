### Description
Update specified client log. Only field that currently can be updated is 'status'.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/clientLogs/{clientLogId}

### Method
HTTPS PUT

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
201  URI of this new resource is in the response message, in the “Location” header field
500  Internal Server Error
```

### JSON Input
```
{
  "status" : "<status>",  // Status of client log. Options: [new, archived]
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
302  CLIENT_LOG_ID_REQUIRED
603  CLIENT_LOG_NOT_FOUND
```

