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
// Required
  "password"                : "<password>",           // Password for user. Must be at least 6 characters.

// Required, with conditions
  "emailAddress"            : "<email_address>",      // Either email address or phone number is required. Email
                                                      // address of user. If email address is not pending
                                                      // confirmation, an error is returned.
  "emailConfirmationCode"   : "<email_conf_code>",    // Email Address confirmation code requested previously. 
                                                      // Required if email address specified; ignored otherwise.
  "phoneNumber"             : "<phone_number>",       // Either phone number or email address is required. Phone 
                                                      // number of the user. If phone number is not pending
                                                      // confirmation, an error is returned.
  "phoneConfirmationCode"   : "<phone_conf_code>",    // Phone Number confirmation code requested previously. 
                                                      // Required if phone number specified; ignored otherwise.
  "mobileCarrierId"         : "<mobile_carrier_id>",  // If phone number not used for confirmation code and phone
                                                      // number is being provided now, then this field is required. 
                                                      // User's mobile carrier ID (must use ID
                                                      // obtained from mobileCarriers API). Only applicable
                                                      // if phone number provided too.

// Optional
  "firstName"               : "<first_name>",         // First name of user.
  "lastName"                : "<last_name>",          // Last name of user.
  "sendEmailNotifications"  : <boolean>,              // Send email notifications. Options: [true, false].
                                                      // Default is false. Note: value is boolean, not a
                                                      // string.
  "sendSmsNotifications"    : <boolean>,              // Send sms notifications. Options: [true, false].
                                                      // Default is false. Only applicable if phoneNumber and
                                                      // mobileCarrier fields also provided; ignored
                                                      // otherwise. Note: value is boolean, not a string.
}
```
+ For the current HTML5 client implementation, we are only requiring the email address or phone number, the confirmation code, and a password. 

### JSON Returned
```
{
  "apiStatus"  : "<status message of request>",  // contains success indication or error message if API request fails
  "token"      : "<authentication_token>",       // authentication token used to authenticate most API requests. Note:
                                                 // only returned if user is either email or SMS confirmed.
  "authHeader" : "<authorization_header>",       // Pre-built HTTP authorization header with format:
                                                 // Basic rSkyboxLogin:<token_value>
                                                 // "rSkyboxLogin:<token_value>" portion is already Base64 encoded. Note:
                                                 // only returned if user is either email or SMS confirmed.
  "memberConfirmed" : <boolean>,                 // 'true' if creating this user also confirmed a pending user's
                                                 // membership. 'false' otherwise.
}
```

### apiStatus Values
```
100  SUCCESS
204  USER_ALREADY_HAS_CONFIRMED_EMAIL_ADDRESS
205  USER_ALREADY_HAS_CONFIRMED_PHONE_NUMBER
206  USER_EMAIL_ADDRESS_NOT_PENDING_CONFIRMATION
207  USER_PHONE_NUMBER_NOT_PENDING_CONFIRMATION
220  EMAIL_ADDRESS_AND_PHONE_NUMBER_MATCH_SEPARATE_USERS
308  EITHER_EMAIL_ADDRESS_OR_PHONE_NUMBER_IS_REQUIRED
311  PASSWORD_IS_REQUIRED
317  EMAIL_ADDRESS_CONFIRMATION_CODE_IS_REQUIRED
318  PHONE_NUMBER_CONFIRMATION_CODE_IS_REQUIRED
403  INVALID_EMAIL_ADDRESS_PARAMETER
404  INVALID_MOBILE_CARRIER_PARAMETER
412  PASSWORD_TOO_SHORT
417  INVALID_EMAIL_ADDRESS_CONFIRMATION_CODE
418  INVALID_PHONE_NUMBER_CONFIRMATION_CODE
501  NO_PHONE_NUMBER_TO_ASSOCIATE_WITH_CARRIER_ID
502  NO_CARRIER_ID_TO_ASSOCIATE_WITH_PHONE_NUMBER
607  EMAIL_ADDRESS_NOT_FOUND
608  PHONE_NUMBER_NOT_FOUND
```
