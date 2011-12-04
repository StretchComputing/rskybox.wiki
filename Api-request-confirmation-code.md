### Description
Request confirmation code for specified user. Used during user registration, the confirmation code can be requested either for specified email address or a specified phone number. If both an email and phone number are provided, then email confirmation code will be sent.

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
                                                      // Email address of registering user.
  "phoneNumber"             : "<phone_number>",       // Either emailAddress or phoneNumber is required.
                                                      // Phone number of registering user.
  "mobileCarrierId"         : "<mobile_carrier_id>",  // Required if phoneNumber specified.
                                                      // User's mobile carrier ID (must use ID
                                                      // obtained from mobileCarriers API).
}
```

### JSON Returned
```
{
  "apiStatus"    : "<status message of request>",  // success indication or error message if API request fails
  "emailAddress" : "<email_address>",              // Only returned if confirmation code sent via email. Exact
                                                   // same emailAddress as in the JSON input
  "phoneNumber"  : "<phone_number>",               // ONly returned if confirmation code sent via phone number.
                                                   // Exact same phoneNumber as in the JSON input
}
```

### apiStatus Values
```
100  SUCCESS
204  USER_ALREADY_HAS_CONFIRMED_EMAIL_ADDRESS
205  USER_ALREADY_HAS_CONFIRMED_PHONE_NUMBER
308  EITHER_EMAIL_ADDRESS_OR_PHONE_NUMBER_IS_REQUIRED
403  INVALID_EMAIL_ADDRESS_PARAMETER
404  INVALID_MOBILE_CARRIER_PARAMETER
405  EMAIL_ADDRESS_ALREADY_USED
410  INVALID_PHONE_NUMBER
500  PHONE_NUMBER_AND_MOBILE_CARRIER_ID_MUST_BE_SPECIFIED_TOGETHER
```
