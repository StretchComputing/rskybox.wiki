### Description
Create a client log.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/clientLogs

### Method
HTTPS POST

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
500  Internal Server Error
```

### JSON Input
```
{
  "logLevel"        : "<log_level>",        // Log level. Possible values: [debug, info, error, exception].
                                            // Default is 'error'.
  "message"         : "<message>",          // log message
  "stackBackTrace"  : "<stack_back_trace>", // stack back trace. Only applicable to exceptions.
  "userName"        : "<user_name>",        // User name of user providing feedback.
  "instanceUrl"     : "<instance_url>",     // ServiceNow instance URL that user was logged into when they
                                            // provided feedback.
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
202  INVALID_LOG_LEVEL
```

