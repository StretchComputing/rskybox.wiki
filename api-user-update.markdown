### Description
Update specified user. If a modifiable field is not specified in the JSON Input, then its value is not modified. If a non-modifiable field is specified, it is silently ignored. 

```
Special Case: {userId} = 'current' : If the user currently logged into their rSkybox account and they
are authorized to use the application, current user information is updated as requested.
```

### Resource URI
```
/rest/v1/users/<userId>
```

### Method
HTTPS PUT

### Authentication Required
Yes.

### Authorization
```
 * A user can update their own info with userId of 'current'
 * Super Admin can update any user's info.
```

### Returns
```
200  Success
401  Unauthorized
500  Internal Server Error
```

### JSON Input
```
{
  "firstName"               : "<first_name>",           // User's first name.
  "lastName"                : "<last_name>",            // User's last name.
  "emailAddress"            : "<email_address>",        // User's email address. Can only be updated if user does not
                                                        // already have a confirmed email address. If email address is
                                                        // being modified, it cannot be used by another user.
  "phoneNumber"             : "<phone_number>",         // User's phone number. Can only be updated if user does not 
                                                        // already have a confirmed phone number. Carrier ID must also
                                                        // be specified or User entity must already have a non-null 
                                                        // Carrier ID. If phone number is being changed, the new phone 
                                                        // number cannot be used by another user.
  "password"                : "<password>",             // User's password. Must be as least 6 chars long.
  "mobileCarrierId"         : "<mobile_carrier_id>",    // User's mobile carrier ID. Phone number must also be 
                                                        // specified or user entity must already have a non-null
                                                        // phone number.
  "sendEmailNotifications"  : <boolean>,           // Used to turn email notifications on and off. If true, email
                                                   // notifications turned on; if false, email notifications are
                                                   // turned off.
  "sendSmsNotifications"    : <boolean>,           // Used to turn SMS notifications on and off. If true, SMS
                                                   // notifications turned on; if false, SMS notifications are turned
                                                   // off.
}
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API request fails
}
```

### apiStatus Values
```
100  SUCCESS
208  EMAIL_ADDRESS_CAN_NO_LONGER_BE_MODIFIED
209  PHONE_NUMBER_CAN_NO_LONGER_BE_MODIFIED
218  USER_NOT_AUTHORIZED
303  USER_ID_REQUIRED
405  EMAIL_ADDRESS_ALREADY_USED
412  PASSWORD_TOO_SHORT
413  PHONE_NUMBER_ALREADY_USED
501  NO_PHONE_NUMBER_TO_ASSOCIATE_WITH_CARRIER_ID
502  NO_CARRIER_ID_TO_ASSOCIATE_WITH_PHONE_NUMBER
600  USER_NOT_FOUND
```

### TODO  Free up "locked" email addresses
```
User A requests a confirmation code for an email address but fat fingers it and enters the wrong address.
That email address is effectively locked out since the system will not allow anyone to use that email address
for a new registration or to modify their email address (if their email has yet to be confirmed).  Need a CRON
job that frees up this locked email address after a certain amount of time.
```

