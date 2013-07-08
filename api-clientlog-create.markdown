### Description
Create a client log.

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
  "incidentId"     : "<incident_id>",        // Optional. Client specifies incident ID if it is already known to the
                                             // client. Clients can track incidents associated to a logName.
  "summary"        : "<summary_message>",    // Optional. Summary of the crash. OS version and other context.
  "logLevel"       : "<log_level>",          // Log level. Possible values: [debug, info, warn, error].
                                             // Default is 'error'.
  "logName"        : "<log_name>",           // Required. Unique log name assigned by client app code. Used to
                                             // thread log messages together and enable/disable log entry points.
  "message"        : "<message>",            // log message
  "stackBackTrace" : ["part1", "part2", ...] // stack back trace where each 'part' of the stack is passed in
                                             // as a string.
  "userId"      : "<user_id>",               // Optional. Unique ID for user that does not change over time.
  "userName"    : "<user_name>",             // Optional. User name of end user. Does not need to be unique or same over time.
                                             // No defined format but suggested to include a combination of the following 
                                             // fields if present: first name, last name, emailAddress, phoneNumber 
  "localEndpoint"  : "<local_endpoint>",     // Optional. Name of the local end point. If localEndpoint is specified,
                                             // then remoteEndpoint must also be specified.
  "remoteEndpoint" : "<remote_endpoint>",    // Optional. Name of the remote end point. If remoteEndpoint is specified,
                                             // then localEndpoint must also be specified.                                        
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
  "incident"       : {
      "id"              : "<incident_id>",       // incident ID
      "number"         : "<number>",             // incident number unique for the application
      "status"         : "<status>",             // Possible values: [open, closed]
      "severity"       : "<severity_level>",     // Possible values: 1 - 10 with 10 being the highest. User interface
                                                 // can assign names and or colors to these levels.
      "name"           : "<name>",               // unique name/label assigned to the log by the client application code
      "lastUpdatedDate": "<last_updated_date>",  // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
      "createdDate"    : "<created_date>"         // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
      "tags"           : ["tag1", "tag2", ...]   // at least one of the tags will be well known [crash, log, feedback]
      "eventCount"     : "<event_count>",        // total count of the 'well known tag' events (e.g. log count, crash count)
      "message"        : "<message>",
      "remoteControlMode" : "<remote_control_mode>", // Possible values: [active, inactive]
   }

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
503  LOCAL_AND_REMOTE_ENDPOINTS_MUST_BE_SPECIFIED_TOGETHER
605  APPLICATION_NOT_FOUND
609  INCIDENT_NOT_FOUND
```