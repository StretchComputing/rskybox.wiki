### Description
Get a list application members, pending and active.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/applications/<applicationId>/appMembers

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Currently open to all users.

### Parameters
```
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
  "appMembers"  : [ {
    "id"           : "<crash_detect_id>",
    "emailAddress" : "<summary_message>",
    "role"         : "<detected_date>",
    "status"       : "<user_name>",
  }, {
    "id"           : "<crash_detect_id>",
    "emailAddress" : "<summary_message>",
    "role"         : "<detected_date>",
    "status"       : "<user_name>",
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
//
// status options: [pending, active]
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
605  APPLICATION_NOT_FOUND
```
