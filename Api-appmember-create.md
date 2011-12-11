<link href="wiki/styles.css" rel="stylesheet"></link>
### Description
Create a new application member. Email verification will be sent to specified email address.

### Resource URI
```
/rest/v1/applications/<applicationId>/appMembers
```
### Method
HTTPS POST

### Authentication Required
Yes

### Authorization
```
* User must be owner of the application to create a manager.
* User must be a manager of the application to create a member.
```

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
401  Unauthorized
500  Internal Server Error
```

### JSON Input
```
{
"emailAddress" : "<email_address>", // Required. Email Address of member being added to application.
"role"         : "<role>",          // Required. Member's role in application. Options: [manager, member]. An owner
                                    // cannot be created.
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
210  USER_NOT_AUTHORIZED_TO_CREATE_MEMBER
211  USER_NOT_AUTHORIZED_TO_CREATE_MEMBER_WITH_SPECIFIED_ROLE
305  APPLICATION_ID_REQUIRED
313  EMAIL_ADDRESS_IS_REQUIRED
314  ROLE_IS_REQUIRED
407  USER_ALREADY_MEMBER
605  APPLICATION_NOT_FOUND
```
