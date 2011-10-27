### Description
Get detailed information on the specified crash detect.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/applications/<applicationId>/crashDetects/{crashDetectId}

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
  "id"          : "<crash_detect_id>",            // exact same crash detect ID that was passed in via the URL
  "summary"     : "<summary_message>",            // summary message about the crash
  "date"        : "<detected_date>",              // date crash detect was detected. Returns format
                                                  // MM/dd/yyyy 'at' HH:mm a (e.g. 7/4/2011 at 7:45 PM)
  "userName"    : "<user_name>",                  // SNC user_name/login ID that provided the feedback
  "instanceUrl" : "<instance_url>",               // SNC instance URL the user was connected to when they
                                                  // provided the feedback
  "status"      : "<status>",                     // Status of crash detect. Options: [new, archived]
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

