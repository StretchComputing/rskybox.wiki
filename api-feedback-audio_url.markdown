### Description
Get audio stream for specified feedback.

### Resource URI
```
/audio/<applicationId>/<feedbackId>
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
```

### Returned
Raw audio steam returned with mime type: **audio/mp4**

Note: audio stream is **not** base64 encoded

