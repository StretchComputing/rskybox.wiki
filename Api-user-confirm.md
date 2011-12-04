### Description
Confirm either the user's email address or phone number.

### Resource URI
```
/rest/v1/users/<userId>/confirm
```

### Method
HTTPS PUT

### Authentication Required
No.  

### Authorization
Confirmation done via embedded link in email or SMS. Confirmation cod in embedded link 'authorizes' this confirmation.

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Input
```
{
  "confirmationCode" : "<confirmation_code>",      // Confirmation code. Exact same code that was sent to user. It is
                                                   // associated wither with an emailAddress or phoneNumber - see following
                                                   // fields.
  "emailAddress"     : "<email_address>",          // Email address that is being confirmed. Either emailAddress or
                                                   // phoneNumber must be specified, but not both.
  "phoneNumber"      : "<phone_number>",           // Phone Number that is being confirmed. Either emailAddress or
                                                   // phoneNumber must be specified, but not both.
}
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
204  USER_ALREADY_HAS_CONFIRMED_EMAIL_ADDRESS
205  USER_ALREADY_HAS_CONFIRMED_PHONE_NUMBER
206  USER_EMAIL_ADDRESS_NOT_PENDING_CONFIRMATION
207  USER_PHONE_NUMBER_NOT_PENDING_CONFIRMATION
303  USER_ID_REQUIRED
308  EITHER_EMAIL_ADDRESS_OR_PHONE_NUMBER_IS_REQUIRED
405  EMAIL_ADDRESS_ALREADY_USED
600  USER_NOT_FOUND
700  EMAIL_ADDRESS_PHONE_NUMBER_MUTUALLY_EXCLUSIVE
```
