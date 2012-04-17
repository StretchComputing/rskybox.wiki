### Description
Update specified incident.

### Resource URI
```
/rest/v1/applications/<applicationId>/incidents/<incidentId>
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
  "status"   : "<status>",    // Status of client log. Options: [open, closed]
  "severity" : "<severity>",  // Severity Options: [1 - 10]
  "tags"     : "<tags>",      // Well defined tags: [crash, log, feedback]. Well defined tags are
                              // mutually exclusive.  User defined tags are allowed.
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
319  INCIDENT_ID_REQUIRED
305  APPLICATION_ID_REQUIRED
400  INVALID_STATUS_PARAMETER
422  INVALID_SEVERITY_PARAMETER
423  INVALID_TAGS_PARAMETER
609  INCIDENT_NOT_FOUND
605  APPLICATION_NOT_FOUND
```
