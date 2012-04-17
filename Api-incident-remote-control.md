### Description
Remote control the mode of the specified incident. 

### Resource URI
```
/rest/v1/applications/<applicationId>/incidents/remoteControl/<incidentId>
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
  "mode" : "<mode>",  // Required. New mode of the incident. Options: [active, inactive]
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
316  MODE_IS_REQUIRED
319  INCIDENT_ID_REQUIRED
416  INVALID_MODE
605  APPLICATION_NOT_FOUND
609  INCIDENT_NOT_FOUND
```
