### Description
Get detailed information on the specified feedback.

### Resource URI
```
/rest/v1/applications/<applicationId>/feedback/<feedbackId>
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
  "id"          : "<feedback_id>",                // exact same feedback ID that was passed in via the URL
  "incidentId"  : "<incident_id>",                // ID of the 'owning' incident
  "date"        : "<recorded_date>",              // date feedback was recorded. Returns ISO 8601 format
                                                  // YYYY-MM-DDThh:mm:ss.fffZ
  "userId"      : "<user_id>,                     // unique user identifier
  "userName"    : "<user_name>",                  // user name potential combo of first and last name, phone, email
  "instanceUrl" : "<instance_url>",               // SNC instance URL the user was connected to when they
                                                  // provided the feedback
  "status"      : "<status>",                     // Status of feedback. Options: [new, archived]
  "appId"       : "<application_id>",             // will always be the same as the application_id specified in URL
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
601  FEEDBACK_NOT_FOUND
605  APPLICATION_NOT_FOUND
```