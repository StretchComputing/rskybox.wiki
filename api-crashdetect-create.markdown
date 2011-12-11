<link href="wiki/styles.css" rel="stylesheet"></link>
### Description
Create a crash detect log record.

### Resource URI
```
/rest/v1/applications/<applicationId>/crashDetects
```

### Method
HTTPS POST

### Authentication Required
No

### Authorization
Can be called by any user with applicationID (which should be kept secret)

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
500  Internal Server Error
```

### JSON Input
```
{
"summary"   : "<summary_message>", // Optional. Summary of the crash.
"userName"  : "<user_name>",       // Optional. User name of user running the application when the crash occurred.
"stackData" : "<stack_data>",      // Optional. Base64 encoded stack backtrace data.
"date"      : "<detected_date>"    // Optional. Date crash was detected. Crash is detected next time user runs app
                                   // after crash. Must be in format: YYYY-MM-DD kk:mm (24 hr clock).
}
```

### JSON Returned
```
{
"apiStatus" : "<status message of request>"  // Contains success indication or error message if API request fails.
}
```

### apiStatus Values
```
100  SUCCESS
305  APPLICATION_ID_REQUIRED
402  INVALID_DETECTED_DATE_PARAMETER
605  APPLICATION_NOT_FOUND
```

### TODO
```
Add a 'secret key' URL parameter.  This would allow the secret key to be changed if necessary for security reasons yet the application would stay the same.
```
