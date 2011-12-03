### Description
Returns the user authentication token both in JSON return and as a cookie.

### Resource URI
```
/rest/v1/users
```

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Anyone with the right email address and password can access the token, though typically only done by the user.

### Parameters
```
email address: user's email address. Required
password: user's password. Required  

Example: /rest/v1/users?emailAddress=<email_address>&password=<password>
```

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"  : "<status message of request>",  // contains success indication or error message if API request fails
  "token"      : "<authentication_token>",       // authentication token used to authenticate most API requests
  "authHeader" : "<authorization_header>",       // Pre-built HTTP authorization header with format:
                                                 // Basic rSkyboxLogin:<token_value>
                                                 // "rSkyboxLogin:<token_value>" portion is already Base64 encoded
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
409  APP_MEMBER_ALREADY_ACTIVE
605  APPLICATION_NOT_FOUND
606  APP_MEMBER_NOT_FOUND
```
