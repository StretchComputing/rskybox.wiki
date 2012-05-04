### Description
Get detailed information on the specified client log.

### Resource URI
```
/rest/v1/applications/<applicationId>/clientLogs/<clientLogId>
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
401  Authorization Error
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"       : "<status message of request>",  // contains success indication or error message if API
                                                      // request fails
  "id"              : "<client_log_id>",              // exact same client log ID that was passed in via the
                                                      // URL
  "incidentId"      : "<incident_id>",                // ID of the 'owning' incident
  "logName"         : "<log_name>",                   // unique log name assigned by the client application code
  "logMode"         : "<log_mode>",                   // Mode of the log identified by the logName. Options
                                                      // include [active, inactive]
  "date"            : "<created_date>",               // date client log was created. Returns ISO 8601 format
                                                      // YYYY-MM-DDThh:mm:ss.fffZ
  "summary"         : "<summary_message>",            // summary info like OS version, etc.
  "userId"          : "<user_id>,                     // unique user identifier
  "userName"        : "<user_name>",                  // user name potential combo of first and last name, phone, email
  "instanceUrl"     : "<instance_url>",               // SNC instance URL the user was connected to when they
                                                      // provided the client log
  "logLevel"        : "<log_level>",                  // log level
  "message"         : "<message>",                    // log message
  "stackBackTrace"  : ["part1", "part2", ...]         // stack back trace
  "status"          : "<status>",                     // Status of client log. Options: [new, archived]
  "appActions"  : [ {                       // FIFO queue of application actions with the most recent on the top
    "description" : "<description>",        // description of the action.
    "timestamp"   : "<timestamp>",          // timestamp when action taken. Format: YYYY-MM-DDThh:mm:ss.fffZ
    "duration"    : "<duration>",           // milli-seconds since last action. If first action, then -1.
   }, ...]
  "appId"           : "<application_id>",   // will always be the same as the application_id specified in URL
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
603  CLIENT_LOG_NOT_FOUND
605  APPLICATION_NOT_FOUND
```