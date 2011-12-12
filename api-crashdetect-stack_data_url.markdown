### Description
Get crash stack data stream for specified crash detect.

### Resource URI
```
/crashStackData/<applicationId>/<crashDetectId>.plcrash
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Returns
```
200  Success
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
605  APPLICATION_NOT_FOUND

```

### Returned
Raw crash stack data steam returned with mime type: __application/octet-stream__

Note: crash stack data stream is __not__ base64 encoded

