### Description
Delete specified user. 

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/users/{userId}

### Method
HTTPS DELETE

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
200  Success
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
