### Description
Get a list of client logs.

### Resource URI
```
/rest/v1/clientLogs
```

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Currently open to all users.

### Parameters
status:
  Optional
  Default: 'new'
  Possible values: [new, archived, all]

Example: https://rskybox-stretchcom.appspot.com/rest/v1/clientLogs?status=archived

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"         : "<status message of request>",  // contains success indication or error message if API
                                                        // request fails
  "clientLogs" : [ {
    "id"              : "<client_log_id>",
    "date"            : "<created_date>",
    "userName"        : "<user_name>",
    "instanceUrl"     : "<instance_url>",
    "logLevel"        : "<log_level>",
    "message"         : "<message>",
    "stackBackTrace"  : "<stack_back_trace>",
    "status"          : "<status>"
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
// status options: [new, archived]
// date: returns format MM/dd/yy kk:mm  (e.g. 7/4/11 14:45)
```

### apiStatus Values
```
100  SUCCESS
400  INVALID_STATUS_PARAMETER
```
