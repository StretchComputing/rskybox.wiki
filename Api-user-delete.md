### Description
Delete specified user. 

```
Special Case: {userId} = 'current' : If the user currently logged into their rSkybox account and they
are authorized to use the application, current user is deleted.
```

### Resource URI
```
/rest/v1/users/<userId>
```

### Method
HTTPS DELETE

### Authentication Required
Yes

### Authorization
```
  * A user can delete their own account with a userId of 'current'.
  * Super Admin can delete any account.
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
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
}
```

### apiStatus Values
```
100  SUCCESS
218  USER_NOT_AUTHORIZED
303  USER_ID_REQUIRED
600  USER_NOT_FOUND
```
