### Description
Confirm pending member.

### Resource URI
```
/rest/v1/applications/<applicationId>/appMembers/confirmation
```

### Method
HTTPS PUT

### Authentication Required
No

### Authorization
No restrictions

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Input
```
{
  "emailAddress"     : "<email_address>",      // Email address of pending member. Required.
  "confirmationCode" : "<confirmation_code>",  // Confirmation code of pending member. Required.
}
```

### JSON Returned
```
{
  "apiStatus"        : "<status message of request>",  // contains success indication or error message
                                                       // if API request fails
  "emailAddress"     : "<email_address>",              // email address of pending member
  "confirmationCode" : "<confirmation_code>",          // confirmationCode of pending member
}
```

### apiStatus Values
```
100  SUCCESS
214  MEMBER_NOT_PENDING_CONFIRMATION
215  MEMBER_NOT_A_REGISTERED_USER  // indicates user registration should be initiated
309  CONFIRMATION_CODE_IS_REQUIRED
313  EMAIL_ADDRESS_IS_REQUIRED
606  APP_MEMBER_NOT_FOUND
```
