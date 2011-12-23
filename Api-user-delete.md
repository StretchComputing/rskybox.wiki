### Description
Delete specified user. 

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
  * A user can delete their own account.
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
303  USER_ID_REQUIRED
600  USER_NOT_FOUND
```
