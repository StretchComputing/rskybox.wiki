### Description
Get a list of client logs.

### Resource URI
```
/rest/v1/applications/<applicationId>/clientLogs
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Parameters
status:
  Optional
  Default: 'new'
  Possible values: [new, archived, all]

Example: https://rskybox-stretchcom.appspot.com/rest/v1/clientLogs?status=archived

### Returns
```
200  Success
401  Authorization Error
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"         : "<status message of request>",  // contains success indication or error message if API
                                                        // request fails
  "clientLogs" : [ {
    "id"              : "<client_log_id>",  // id assigned by app engine as a unique key
    "logName"         : "<log_name>",       // unique name/label assigned to the log by the client application code
    "date"            : "<created_date>",   // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
    "userName"        : "<user_name>",
    "instanceUrl"     : "<instance_url>",
    "logLevel"        : "<log_level>",
    "message"         : "<message>",
    "stackBackTrace"  : "<stack_back_trace>",
    "status"          : "<status>",
    "appId"           : "<application_id>", // will always be the same as the application_id specified in URL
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
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
400  INVALID_STATUS_PARAMETER
605  APPLICATION_NOT_FOUND
```