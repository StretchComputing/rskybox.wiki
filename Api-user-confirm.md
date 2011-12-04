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
  "firstName"               : "<first_name>",           // User's first name.
  "lastName"                : "<last_name>",            // User's last name.
  "emailAddress"            : "<email_address>",        // User's email address. Must be the same as the Google
                                                        // account used to access this app. Cannot be used by
                                                        // another user.
  "phoneNumber"             : "<phone_number>",         // User's phone number.
  "mobileCarrierId"         : "<mobile_carrier_id>",    // User's mobile carrier ID. 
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
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
}
```

### apiStatus Values
```
100  SUCCESS
303  USER_ID_REQUIRED
405  EMAIL_ADDRESS_ALREADY_USED
600  USER_NOT_FOUND
```
