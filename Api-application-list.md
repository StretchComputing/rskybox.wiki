### Description
Get a list of applications for the current user.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/applications

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Currently open to all users.

### Parameters
```
TODO: add a created date range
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
  "isAdmin        : <true_or_false>,                // true if the current user is an admin, false otherwise
  "applications"  : [ {
    "id"            : "<application_id>",
    "name"          : "<unique_application_name>",
    "version"       : "<current_application_version>",
    "date"          : "<created_date>",
    "role"          : "<current_user_role>
  }, {
    "id"            : "<application_id>",
    "name"          : "<unique_application_name>",
    "version"       : "<current_application_version>",
    "date"          : "<created_date>"
    "role"          : "<current_user_role>
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
//
// date: returns format MM/dd/yy kk:mm  (e.g. 7/4/11 14:45)
// role: posible values ['owner', 'manager', 'member']
```

### apiStatus Values
```
100  SUCCESS
```
