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
  "date"        : "<created_date>",               // date and time application was created. Returns ISO 8601
                                                  // format YYYY-MM-DDThh:mm:ss.fffZ
  "role"        : "<current_user_role>",          // possible values: ['owner', 'manager', 'member']
  "token"       : "<token>",                      // application token
  "authHeader"  : "<authorization_header>",  // Pre-built HTTP authorization header with format:
                                             // Basic rSkyboxLogin:<token_value>
                                             // "rSkyboxLogin:<token_value>" portion is already Base64 encoded            
 "numberOfOpenLogs"     : "<number_of_open_logs>",    // number of open logs. Does include those in stealth mode.
 "numberOfOpenCrashes"  : "<number_of_open_crashes>",   // number of open crashes. Does include those in stealth mode.
 "numberOfOpenFeedback" : "<number_of_open_feedback>",  // number of open feedback. Does include those in stealth mode.
 "allFilterActive"      : <boolean>                     // true if ALL filter active for this app; false otherwise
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