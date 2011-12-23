### Description
Get a list of users.

### Resource URI
```
/rest/v1/users
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a super Admin.

### Returns
```
200  Success
401  Unauthorized
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
  "users" : [ {
    "id"                      : "<user_id>",
    "firstName"               : "<first_name>",
    "lastName"                : "<lastName>",
    "emailAddress"            : "<email_address>",
    "phoneNumber"             : "<phone_number>",
    "mobileCarrierName"       : "<mobile_carrier_name>",
    "sendEmailNotifications"  : <boolean>,
    "sendEmailNotifications"  : <boolean>
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
218  USER_NOT_AUTHORIZED
```

