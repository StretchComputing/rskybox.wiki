### Description
Returns the user authentication token both in JSON and as a cookie.

### Resource URI
```
/rest/v1/users/token
```

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Anyone with the right username and password can access the token, though typically only done by the user.

### Parameters
```
userName: user's username. Can be either a confirmed email address or confirmed phone number. Required
password: user's password. Required  

Example: /rest/v1/users/token?userName=<user_name>&password=<password>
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
  "firstName"    : "<first_name>",               // User's first name 
  "lastName"     : "<last_name>",                // User's last name
  "emailAddress" : "<email_address>",            // User's email address 
  "phoneNumber"  : "<phone_number>",             // User's phone number
}
// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
200  INVALID_USER_CREDENTIALS
311  PASSWORD_IS_REQUIRED
312  USER_NAME_IS_REQUIRED



```