### Description
Get a list of crash detects.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/applications/<applicationId>/crashDetects

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Currently open to all users.

### Parameters
```
status:
  Optional
  Default: 'new'
  Possible values: [new, archived, all]

Example: https://tr-sandbox.appspot.com/rest/crashDetects?status#archived
```

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"     : "<status message of request>",  // contains success indication or error message if API
                                                    // request fails
  "crashDetects"  : [ {
    "id"          : "<crash_detect_id>",
    "summary"     : "<summary_message>",
    "date"        : "<detected_date>",
    "userName"    : "<user_name>",
    "instanceUrl" : "<instance_url>",
    "status"      : "<status>"
  }, {
    "id"          : "<crash_detect_id>",
    "summary"     : "<summary_message>",
    "date"        : "<detected_date>",
    "userName"    : "<user_name>",
    "instanceUrl" : "<instance_url>",
    "status"      : "<status>"
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
//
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
