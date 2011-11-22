<link href="wiki/styles.css" rel="stylesheet"></link>
### Description
Create a new application member. Email verification will be sent to specified email address.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/applications/<applicationId>/appMembers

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
"emailAddress" : "<email_address>", // Email Address of member being added to application.
"role"         : "<role>",          // Member's role in application. Possible values: ['owner', 'manager', 'fan']
}
```

### JSON Returned
```
{
"apiStatus" : "<status message of request>"  // Contains success indication or error message if API request fails.
}
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
407  USER_ALREADY_MEMBER
605  APPLICATION_NOT_FOUND
```
