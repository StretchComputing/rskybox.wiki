### Description
Delete specified user. 

### Resource URI
https://mobile-pulse.appspot.com/rest/users/{userId}

### Method
HTTPS DELETE

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
201  URI of this new resource is in the response message, in the “Location” header field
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
600  USER_NOT_FOUND
```
