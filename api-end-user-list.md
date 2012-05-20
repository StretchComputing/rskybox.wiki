### Description
Get a list of end users for this application.

### Resource URI
```
/rest/v1/applications/<applicationId>/endUsers
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Parameters
```
pageSize:
  Optional
  Default: 25
  Possible values: 0 < pageSize <= 1000

cursor:
  Should not be specified for first page, and must be specified for all the following pages. If not present,
    then assumes this is the request for the 'first' page. NOTE: when doing pagination with the cursor, the
    the 'status' and 'tag' fields must remain the same during the series of calls. 'pageSize' can be modified
    for each page retrieved.
  Default: NA
  Possible values: must match exactly the cursor returned by the server in the previous call to this API

Example: /rest/v1/applications/<applicationId>/endUsers?pageSize=10
```

### Returns
```
200  Success
401  Authorization Error
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
  "cursor"    : "<cursor_value>",               // opaque cursor value. Used in next API call to do
                                                // pagination.
  "endUsers" : [ {
    "id"          : "<end_user_id>",            // Assigned by rSkybox and used by API calls to identify the user
    "userId"      : "<end_user_id>",            // unique ID assigned by 3rd party app and passed in to rSkybox  
    "userName"    : "<user_name>",
    "application" : "<application>",
    "version"     : "<version>",
    "instanceUrl" : "<instance_url>",
    "summary"     : "<summary>",               // environment context info like OS version, app version, etc.
    "appId"       : "<application_id>",        // will always be the same as the application_id specified in URL
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
425  INVALID_PAGE_SIZE_PARAMETER
605  APPLICATION_NOT_FOUND
```