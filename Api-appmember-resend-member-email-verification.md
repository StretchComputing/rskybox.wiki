### Description
Resends email verification to the specified member.

### Resource URI
```
/rest/v1/applications/<applicationId>/appMembers/<appMemberId>
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a manager of the application.

### Parameters
```
resend:
  Required
  Possible values: [true]

Example: https://mobile-pulse.appspot.com/rest/v1/applications/<applicationId>/appMembers/{appMemberId}?resend=true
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
  "apiStatus"    : "<status message of request>", // contains success indication or error message if API
                                                  // request fails
  "id"           : "<app_member_id>",             // exact same app member ID that was passed in via the URL
  "emailAddress" : "<email_address>",             // summary message about the crash
  "date"         : "<created_date>",              // date crash detect was detected. Returns format
                                                  // MM/dd/yyyy 'at' HH:mm a (e.g. 7/4/2011 at 7:45 PM)
  "role"         : "<role>",                      // role of member specified. Options: [owner, manager, member]
  "status"       : "<status>",                    // Status of crash detect. Options: [new, archived]
}
// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
212  USER_NOT_AUTHORIZED_TO_UPDATE_MEMBER
305  APPLICATION_ID_REQUIRED
307  APP_MEMBER_ID_REQUIRED
409  APP_MEMBER_ALREADY_ACTIVE
605  APPLICATION_NOT_FOUND
606  APP_MEMBER_NOT_FOUND
```
