### Description
Request confirmation code for specified user. Used during user registration, the confirmation code can be requested either for specified email address or a specified phone number.

### Resource URI
```
/rest/v1/users/requestConfirmation
```

### Method
HTTPS POST

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
500  Internal Server Error
```

### JSON Input
```
{
  "emailAddress"            : "<email_address>",      // Either emailAddress or phoneNumber is required.
  "phoneNumber"             : "<phone_number>",       // Optional. Phone number of user.
  "mobileCarrierId"         : "<mobile_carrier_id>",  // Optional. User's mobile carrier ID (must use ID
                                                      // obtained from mobileCarriers API). Only applicable
                                                      // if phone number provided too.
}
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
```

### apiStatus Values
```
100  SUCCESS
403  INVALID_EMAIL_ADDRESS_PARAMETER
404  INVALID_MOBILE_CARRIER_PARAMETER
405  EMAIL_ADDRESS_ALREADY_USED
```
