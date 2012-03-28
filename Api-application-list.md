### Description
Get a list of applications where the current user is a member or a pending member.

### Resource URI
```
/rest/v1/applications
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Any user can list their applications.

### Parameters
```
TODO: add a created date range
```

### Returns
```
200  Success
401  Unauthorized
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"     : "<status message of request>",  // contains success indication or error message if API
                                                    // request fails
  "isAdmin"        : <boolean>,                     // 'true' if the current user is an admin, 'false' otherwise
  "applications"  : [ {
    "id"            : "<application_id>",
    "token"         : "<application_token>",
    "name"          : "<unique_application_name>",
    "version"       : "<current_application_version>",
    "date"          : "<created_date>",
    "role"          : "<current_user_role>"
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
//
// date: returns format MM/dd/yy kk:mm  (e.g. 7/4/11 14:45)
// role: options [owner, manager, member]
```

### apiStatus Values
```
100  SUCCESS
```
