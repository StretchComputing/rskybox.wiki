### Description
Get detailed information on the specified crash detect.

### Resource URI
```
/rest/v1/applications/<applicationId>/appMembers/<appMemberId>
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be member of application.

### Returns
```
200  Success
401  Authorization Error
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"    : "<status message of request>", // contains success indication or error message if API
                                                  // request fails
  "id"           : "<app_member_id>",             // exact same app member ID that was passed in via the URL
  "emailAddress" : "<email_address>",             // email address of app member
  "phoneNumber"  : "<phone_number>",              // phone number of app member. Only returned if specified.
  "date"         : "<created_date>",              // date crash detect was detected. Returns format
                                                  // MM/dd/yyyy 'at' HH:mm a (e.g. 7/4/2011 at 7:45 PM)
  "role"         : "<role>",                      // Role of member. Options: [owner, manager, member]
  "status"       : "<status>",                    // Status of crash detect. Options: [new, archived]
  "appId"        : "<application_id>",            // will always be the same as the application_id specified in URL
}
// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
307  APP_MEMBER_ID_REQUIRED
605  APPLICATION_NOT_FOUND
606  APP_MEMBER_NOT_FOUND
```

### TODO
```
* Checking that application ID provided, but not yet checking if application ID is valid - seems like expensive check
```