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
Yes

### Authorization
No restrictions.

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
401  Authorization Error
500  Internal Server Error
```

### JSON Input
```
{
"summary"   : "<summary_message>", // Optional. Summary of the crash.
"userName"  : "<user_name>",       // Optional. User name of user running the application when the crash occurred.
"stackData" : "<stack_data>",      // Optional. Base64 encoded stack backtrace data.
"date"      : "<detected_date>"    // Optional. Date crash was detected. Crash is detected next time user runs app
                                   // after crash. Must be in ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
                                   // For backward compatibility, also support  YYYY-MM-DD kk:mm (24 hr clock).
                                   // If not provided, server will set 'date' to time this API request is received.
"appActions"  : [ {                         // FIFO queue of application actions with the most recent on the top
    "description" : "<description>",        // description of action.
    "timestamp"   : "<timestamp>",          // timestamp when action taken. Format: YYYY-MM-DDThh:mm:ss.fffZ
                                            // For backward compatibility, also support YYYY-MM-DD hh:mm:ss.SSS
    "duration"    : "<duration>",           // milli-seconds since last action. If first action, then -1.}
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