### Description
Get detailed information on the specified feedback.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/feedback/{feedbackId}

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
  "apiStatus"   : "<status message of request>",  // contains success indication or error message if API
                                                  // request fails
  "id"          : "<feedback_id>",                // exact same feedback ID that was passed in via the URL
  "date"        : "<recorded_date>",              // date feedback was recorded. Returns format MM/dd/yyyy
                                                  // 'at' HH:mm a (e.g. 7/4/2011 at 7:45 PM)
  "userName"    : "<user_name>",                  // SNC user_name/login ID that provided the feedback
  "instanceUrl" : "<instance_url>",               // SNC instance URL the user was connected to when they
                                                  // provided the feedback
  "status"      : "<status>",                     // Status of feedback. Options: [new, archived]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
601  FEEDBACK_NOT_FOUND
```

