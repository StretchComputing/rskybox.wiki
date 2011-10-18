### Description
Update specified user. If a modifiable field is not specified in the JSON Input, then its value is not modified. If a non-modifiable field is specified, it is silently ignored. 

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/users/{userId}

### Method
HTTPS PUT

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
201  URI of this new resource is in the response message, in the “Location” header field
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

