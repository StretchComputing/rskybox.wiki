### Description
Clears the client-side cookie.

### Resource URI
```
/rest/v1/users/clearCookie
```

### Method
HTTPS PUT

### Authentication Required
Yes.  

### Authorization
Any user can clear their own cookie.

### Returns
```
200  Success
401  Unauthorized
500  Internal Server Error
```

### JSON Input
```
{
  <<<<< no JSON input for this API >>>>>>
}
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API request fails
}
```

### apiStatus Values
```
100  SUCCESS
```
