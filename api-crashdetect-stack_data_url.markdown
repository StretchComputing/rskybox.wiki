### Description
Get crash stack data stream for specified crash detect.

### Resource URI
https://mobile-pulse.appspot.com/applications/<applicationId>/crashStackData/{crashDetectId}.plcrash

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Currently open to all users.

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

