### Description
Get a list of client logs sorted in 'date' descending order.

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
```
status:
  Optional
  Description: if specified, only client logs with a matching incident ID are returned
  Default: 'new'
  Possible values: [new, archived, all]

incidentId:
  Optional
  Description: if specified, returned list is filtered using the specified incident ID
  Default: no default. If not specified, then no incident filtering is done.
  Possible values: incident ID of 'owning' incident

Example: https://rskybox-stretchcom.appspot.com/rest/v1/clientLogs?status=archived
```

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
    "incidentId"      : "<incident_id>",    // ID of the 'owning' incident
    "logName"         : "<log_name>",       // unique name/label assigned to the log by the client application code
    "date"            : "<created_date>",   // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
    "summary"         : "<summary_message>",
    "userId"      : "<user_id>,             // unique user identifier
    "userName"    : "<user_name>",          // user name potential combo of first and last name, phone, email
    "localEndPoint"  : "<local_endpoint>",  // Name of the local end point
    "remoteEndPoint" : "<remote_endpoint>", // Name of the remote end point
    "logLevel"        : "<log_level>",
    "message"         : "<message>",
    "stackBackTrace"  : ["part1", "part2", ...],
    "status"          : "<status>",
    "appActions"  : [ {                       // FIFO queue of application actions with the most recent on the top
      "description" : "<description>",        // description of the action.
      "timestamp"   : "<timestamp>",          // timestamp when action taken. Format: YYYY-MM-DDThh:mm:ss.fffZ
      "duration"    : "<duration>",           // milli-seconds since last action. If first action, then -1.
   }, ...]
    "appId"           : "<application_id>", // will always be the same as the application_id specified in URL
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
// status options: [new, archived]
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
400  INVALID_STATUS_PARAMETER
605  APPLICATION_NOT_FOUND
```