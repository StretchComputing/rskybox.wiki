### Description
Create a client log.

**TODO**

  * support time zone passed in from client

### Resource URI
```
/rest/v1/applications/<applicationId>/clientLogs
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
  "summary"        : "<summary_message>",    // Optional. Summary of the crash. OS version and other context.
  "logLevel"       : "<log_level>",          // Log level. Possible values: [debug, info, error, exception].
                                             // Default is 'error'.
  "logName"        : "<log_name>",           // Required. Unique log name assigned by client app code. Used to
                                             // thread log messages together and enable/disable log entry points.
  "message"        : "<message>",            // log message
  "stackBackTrace" : ["part1", "part2", ...] // stack back trace where each 'part' of the stack is passed in
                                             // as a string.
  "userName"       : "<user_name>",          // User name of user providing feedback.
  "instanceUrl"    : "<instance_url>",       // ServiceNow instance URL that user was logged into when they
                                             // provided feedback.
  "date"           : "<created_date>",       // Optional.  If provided, use ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
                                             // If not provided, server will set createdDate to time this API request
                                             // is received.
  "appActions"  : [ {                        // FIFO queue of application actions with the most recent on the top
    "description" : "<description>",         // description of action.
    "timestamp"   : "<timestamp>",           // timestamp when action taken. Format: YYYY-MM-DDThh:mm:ss.fffZ
                                             // for backward compatibility, also support YYYY-MM-DD hh:mm:ss.SSS
    "duration"    : "<duration>",            // milli-seconds since last action. If first action, then -1.
  }, ...]

}
```


### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
  "logStatus" : "<log_status>",                 // Indicates the new status of the log entry point. Options 
                                                // include [active, inactive]. If 'inactive', this log message
                                                // should no longer be sent to the server
}
```

### apiStatus Values
```
100  SUCCESS
202  INVALID_LOG_LEVEL
305  APPLICATION_ID_REQUIRED
315  LOG_NAME_IS_REQUIRED
414  INVALID_TIMESTAMP_PARAMETER
415  INVALID_DURATION_PARAMETER
421  INVALID_CREATED_DATE_PARAMETER
605  APPLICATION_NOT_FOUND
```