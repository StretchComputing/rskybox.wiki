**DEPRECATED**
Use Incident remote control instead

### Description
Remote control the mode of the client log with the specified name. 

### Resource URI
```
/rest/v1/applications/<applicationId>/clientLogs/remoteControl/<logName>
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
  "mode" : "<mode>",  // Required. New mode of the client log. Options: [active, inactive]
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
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
315  LOG_NAME_IS_REQUIRED
316  MODE_IS_REQUIRED
416  INVALID_MODE
605  APPLICATION_NOT_FOUND
```
