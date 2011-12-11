### Description
Get detailed information on the specified application.

### Resource URI
```
/rest/v1/applications/{applicationId}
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
401  Unauthorized
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"   : "<status message of request>",  // contains success indication or error message if API
                                                  // request fails
  "id"          : "<application_id>",             // exact same application ID that was passed in via the URL
  "name"        : "<unique_application_name>",    // summary message about the crash
  "version"     : "<version>",                    // current application version
  "date"        : "<created_date>",               // date and time application was created. Returns format
                                                  // MM/dd/yyyy 'at' HH:mm a (e.g. 7/4/2011 at 7:45 PM)
  "role"        : "<current_user_role>",          // possible values: ['owner', 'manager', 'member']. If current user is not
                                                  // a member of the application, role is not returned
  "token"       : "<token>"                       // application token
}
// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
605  APPLICATION_NOT_FOUND
```
