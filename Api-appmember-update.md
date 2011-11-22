### Description
Update specified application member. Only fields that currently can be updated are: 'role' and 'status'. If role changes from 'pending' to 'active', userId will be initialized.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/applications/<applicationId>/appMembers/{appMemberId}

### Method
HTTPS PUT

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Input
```
{
  "role"   : "<role>",    // Role of member. Options: [owner, manager, member]
  "status" : "<status>",  // Status of membership. Options: [pending, active]
}
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
}
```

### apiStatus Values
```
100  SUCCESS
201  INVALID_STATUS
307  APP_MEMBER_ID_REQUIRED
408  INVALID_ROLE
606  APP_MEMBER_NOT_FOUND
```
