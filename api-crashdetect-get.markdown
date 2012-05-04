### Description
Get detailed information on the specified crash detect.

### Resource URI
```
/rest/v1/applications/<applicationId>/crashDetects/<crashDetectId>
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
  "apiStatus"   : "<status message of request>",  // contains success indication or error message if API
                                                  // request fails
  "id"          : "<crash_detect_id>",            // exact same crash detect ID that was passed in via the URL
  "incidentId"  : "<incident_id>",                // ID of the 'owning' incident
  "summary"     : "<summary_message>",            // summary message about the crash
  "date"        : "<detected_date>",              // date crash detect was detected. Returns ISO 8601
                                                  // format YYYY-MM-DDThh:mm:ss.fffZ
  "userId"      : "<user_id>,                     // unique user identifier
  "userName"    : "<user_name>",                  // user name potential combo of first and last name, phone, email
  "instanceUrl" : "<instance_url>",               // Monitored app instance URL the user was connected to when they
                                                  // provided the feedback
  "status"      : "<status>",                     // Status of crash detect. Options: [new, archived]
  "appActions"  : [ {                       // FIFO queue of application actions with the most recent on the top
    "description" : "<description>",        // description of the action.
    "timestamp"   : "<timestamp>",          // timestamp when action taken. Format: YYYY-MM-DDThh:mm:ss.fffZ
    "duration"    : "<duration>",           // milli-seconds since last action. If first action, then -1.
    }, ...]
  "appId"       : "<application_id>",            // will always be the same as the application_id specified in URL
}
// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
602  CRASH_DETECT_NOT_FOUND
605  APPLICATION_NOT_FOUND
```