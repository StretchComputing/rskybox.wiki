### Description
Create a new user.

### Resource URI
```
/rest/v1/users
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
  "firstName"               : "<first_name>",         // Optional. First name of user.
  "lastName"                : "<last_name>",          // Optional. Last name of user.
  "confirmationCode"        : "<conf_code>",          // Required. Confirmation code requested previously.
  "emailAddress"            : "<email_address>",      // Required if confirmation code sent via email. 
                                                      // Email address of user. If email address used to get
                                                      // confirmation code, then it must be the same as that.
  "phoneNumber"             : "<phone_number>",       // Required if confirmation code sent via SMS message.
                                                      // Phone number of user. If phone number used to get
                                                      // confirmation code, then it must be the same as that.     
  "mobileCarrierId"         : "<mobile_carrier_id>",  // If phone number not used for confirmation code and phone
                                                      // number is being provided now, then this field is required. 
                                                      // User's mobile carrier ID (must use ID
                                                      // obtained from mobileCarriers API). Only applicable
                                                      // if phone number provided too.
  "sendEmailNotifications"  : <boolean>,              // Send email notifications. Options: [true, false].
                                                      // Default is false. Note: value is boolean, not a
                                                      // string.
  "sendSmsNotifications"    : <boolean>,              // Send sms notifications. Options: [true, false].
                                                      // Default is false. Only applicable if phoneNumber and
                                                      // mobileCarrier fields also provided; ignored
                                                      // otherwise. Note: value is boolean, not a string.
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
309  CONFIRMATION_CODE_IS_REQUIRED
403  INVALID_EMAIL_ADDRESS_PARAMETER
404  INVALID_MOBILE_CARRIER_PARAMETER
405  EMAIL_ADDRESS_ALREADY_USED
```

