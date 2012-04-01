### Description
Confirm either the user's email address, phone number or both.

### Resource URI
```
/rest/v1/users/confirm
```

### Method
HTTPS PUT

### Authentication Required
No.  

### Authorization
Specified confirmation code 'authorizes' this request.

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Input
```
{
  "emailAddress"          : "<email_address>",      // Email address that is being confirmed. Either emailAddress or
                                                    // phoneNumber must be specified, but not both.
  "emailConfirmationCode" : "<confirmation_code>",  // Email address confirmation code. Exact same code that was (last)
                                                    // emailed to user.
  "phoneNumber"           : "<phone_number>",       // Phone Number that is being confirmed. Either emailAddress or
                                                    // phoneNumber must be specified, but not both.
  "phoneConfirmationCode" : "<confirmation_code>",  // Phone number confirmation code. Exact same code that was (last)
                                                    // sent to user via SMS message.
}
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
  "token"     : "<authentication_token>"        // authentication token used to authenticate most API requests.
}
```

### apiStatus Values
```
100  SUCCESS
204  USER_ALREADY_HAS_CONFIRMED_EMAIL_ADDRESS
205  USER_ALREADY_HAS_CONFIRMED_PHONE_NUMBER
206  USER_EMAIL_ADDRESS_NOT_PENDING_CONFIRMATION
207  USER_PHONE_NUMBER_NOT_PENDING_CONFIRMATION
308  EITHER_EMAIL_ADDRESS_OR_PHONE_NUMBER_IS_REQUIRED
317  EMAIL_ADDRESS_CONFIRMATION_CODE_IS_REQUIRED
318  PHONE_NUMBER_CONFIRMATION_CODE_IS_REQUIRED
417  INVALID_EMAIL_ADDRESS_CONFIRMATION_CODE
418  INVALID_PHONE_NUMBER_CONFIRMATION_CODE
419  EMAIL_ADDRESS_DOES_NOT_MATCH_ORIGINAL
420  PHONE_NUMBER_DOES_NOT_MATCH_ORIGINAL
607  EMAIL_ADDRESS_NOT_FOUND
608  PHONE_NUMBER_NOT_FOUND
```