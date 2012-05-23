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
    "authHeader"    : "<authorization_header>",  // Pre-built HTTP authorization header with format:
                                                 // Basic rSkyboxLogin:<token_value>
                                                 // "rSkyboxLogin:<token_value>" portion is already Base64 encoded
    "authHeader"    : "<authorization_header>",  // the complete HTTP authorization header field
    "name"          : "<unique_application_name>",
    "version"       : "<current_application_version>",
    "date"          : "<created_date>",
    "role"          : "<current_user_role>",
    "numberOfOpenLogs"     : "<number_of_open_logs>",      // number of open logs. Does include those in stealth mode.
    "numberOfOpenCrashes"  : "<number_of_open_crashes>",   // number of open crashes. Does include those in stealth mode.
    "numberOfOpenFeedback" : "<number_of_open_feedback>"   // number of open feedback. Does include those in stealth mode.
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
// 'date' is in ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
// role: options [owner, manager, member]
```

### apiStatus Values
```
100  SUCCESS
```