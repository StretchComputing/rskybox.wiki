### Description
Update specified application member. Only fields that currently can be updated are: 'role' and 'status'. If role changes from 'pending' to 'active', userId will be initialized.

### Resource URI
```
/rest/v1/applications/<applicationId>/appMembers/<appMemberId>
```

### Method
HTTPS PUT

### Authentication Required
Yes

### Authorization
```
* User must be owner of the application to update a member with original role of manager or a new role of manager.
* User must be a manager of the application to update a member.
```

### Returns
```
200  Success
401  Authorization Error
500  Internal Server Error
```

### JSON Input
```
{
  "role"   : "<role>",    // Role of member. Options: [manager, member]. Member cannot be made an owner.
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
212  USER_NOT_AUTHORIZED_TO_UPDATE_MEMBER
213  USER_NOT_AUTHORIZED_TO_UPDATE_MEMBER_WITH_SPECIFIED_ROLE
307  APP_MEMBER_ID_REQUIRED
408  INVALID_ROLE
606  APP_MEMBER_NOT_FOUND
```
