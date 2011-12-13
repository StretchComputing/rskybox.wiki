### Description
Request confirmation code for specified user. The confirmation code can be requested either for specified email address or a specified phone number. If both an email and phone number are provided, then email confirmation code will be sent.

Can be used prior to and as part of user registration process or it can be called after registration if email address or phone number still has not been confirmed.

Email Confirmation Sent contains an embedded link containing the following URL parameters:
```
* emailAddress=<email_address_for_which_confirmation_was_requested>
* confirmationCode=<confirmation_code_sent>
* preregistration=<boolean>  // true if user is not yet registered, false if the user is already registered
```

Phone Number Confirmation Sent contains an embedded link containing the following URL parameters:
```
* phoneNumber=<phone_number_for_which_confirmation_was_requested>
* confirmationCode=<confirmation_code_sent>
* preregistration=<boolean>  // true if user is not yet registered, false if the user is already registered
```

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
                                                      // Email address of registering user. (ok to request confirmation of
                                                      // an existing email address as long as it has not yet been confirmed.)
  "phoneNumber"             : "<phone_number>",       // Either emailAddress or phoneNumber is required.
                                                      // Phone number of registering user. (ok to request confirmation of
                                                      // an existing phone number as long as it has not yet been confirmed.)
  "mobileCarrierId"         : "<mobile_carrier_id>",  // Required if phoneNumber specified.
                                                      // User's mobile carrier ID (must use ID
                                                      // obtained from mobileCarriers API).
  "testApp"                 : <boolean>               // true - if called from the test app
                                                      // false or omitted - if not called from the test app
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
  "confirmationCode" : "<confirmation_code>"       // only returned if call was made with testApp == true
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
410  INVALID_PHONE_NUMBER
500  PHONE_NUMBER_AND_MOBILE_CARRIER_ID_MUST_BE_SPECIFIED_TOGETHER
```

### TODO  Free up "locked" email addresses
```
User A requests a confirmation code for an email address but fat fingers it and enters the wrong address.
That email address is effectively locked out since the system will not allow anyone to use that email address
for a new registration or to modify their email address (if their email has yet to be confirmed).  Need a CRON
job that frees up this locked email address after a certain amount of time.
```