### Description
Get a list application members, pending and active.

### Resource URI
```
/rest/v1/applications/<applicationId>/appMembers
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
  "apiStatus"     : "<status message of request>",  // contains success indication or error message if API
                                                    // request fails
  "appMembers"  : [ {
    "id"           : "<app_member_id>",
    "emailAddress" : "<email_address>",
    "phoneNumber"  : "<phone_number>",
    "role"         : "<role>",
    "status"       : "<status>",
    "appId"        : "<application_id>",           // will always be the same as the application_id specified in URL
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
// role options: [owner, manager, member]
// status options: [pending, active]
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
605  APPLICATION_NOT_FOUND
```

### TODO
```
* Checking that application ID provided, but not yet checking if application ID is valid - seems like expensive check
```
