### Description
Get detailed information on the specified user. 

```
Special Case: {userId} = 'current' : If the user currently logged into their rSkybox account and they
are authorized to use the application, user information is returned for the currently logged in user.
```

### Resource URI
```
/rest/v1/users/<userId>
/rest/v1/users/current
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
```
  * Any user can set UserId to 'current' and get their own info.
  * Super Admin can get any user's info.
```

### Returns
```
200  Success
401  Unauthorized
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"               : "<status message of request>",  // contains success indication or error message
                                                              // if API request fails
  "id"                      : "<user_id>",                    // exact same user ID that was passed in via
                                                              // the URL
  "firstName"               : "<first_name>",                 // User's first name 
  "lastName"                : "<last_name>",                  // User's last name
  "emailAddress"            : "<email_address>",              // User's email address that matches the Google
                                                              // account email address used to access this app
  "phoneNumber"             : "<phone_number>",               // User's phone number
  "mobileCarrierName"       : "<mobile_carrier_name>",        // Name of user's mobile carrier.
  "mobileCarrierId"         : "<mobile_carrier_id>",          // ID of user's mobile carrier.
  "sendEmailNotifications"  : <boolean>,                      // 'true' if email notifications are active;
                                                              // 'false' otherwise.
  "sendSmsNotifications"    : <boolean>,                      // 'true' if sms notifications are active:
                                                              // 'false' otherwise.
  "isEmailConfirmed"        " <boolean>,                      // 'true' if email address is confirmed:
                                                              // 'false' otherwise.
  "isSmsConfirmed"          " <boolean>,                      // 'true' if phone number is confirmed:
                                                              // 'false' otherwise.
  "isSuperAdmin"            : <boolean>,                      // 'true' if user is app engine admin; false otherwise.
                                                              // NOTE: only returned if {userId} = {current}
  "logoutUrl"               : "<logout_URL>",                 // Google logout URL that allows user to logout. On
                                                              // next call to app (if any) user will get redirected
                                                              // to log into their Google account.
                                                              // NOTE: only returned if {userId} = {current}
  "applications" : [ {                                        // Array of applications that user is registered for.
       "id"        : "<application_id>",                      // NOTE: only returned if {userId} = {current}
       "name"      : "<application_name>"
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
218  USER_NOT_AUTHORIZED
303  USER_ID_REQUIRED
600  USER_NOT_FOUND
```

