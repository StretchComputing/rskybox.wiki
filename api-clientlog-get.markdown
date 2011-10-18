### Description
Get detailed information on the specified client log.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/clientLogs/{clientLogId}

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"       : "<status message of request>",  // contains success indication or error message if API
                                                      // request fails
  "id"              : "<client_log_id>",              // exact same client log ID that was passed in via the
                                                      // URL
  "date"            : "<created_date>",               // date client log was created. Returns format
                                                      // MM/dd/yyyy 'at' HH:mm a (e.g. 7/4/2011 at 7:45 PM)
  "userName"        : "<user_name>",                  // SNC user_name/login ID that provided the client log
  "instanceUrl"     : "<instance_url>",               // SNC instance URL the user was connected to when they
                                                      // provided the client log
  "logLevel"        : "<log_level>",                  // log level
  "message"         : "<message>",                    // log message
  "stackBackTrace"  : "<stack_back_trace>",           // stack back trace (present only if this was an
                                                      // exception)
  "status"          : "<status>",                     // Status of client log. Options: [new, archived]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
603  CLIENT_LOG_NOT_FOUND
```

