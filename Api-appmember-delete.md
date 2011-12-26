<link href="wiki/styles.css" rel="stylesheet"></link>
### Description
Delete an application member.

### Resource URI
```
/rest/v1/applications/<applicationId>/appMembers/<appMemberId>
```
### Method
HTTPS DELETE

### Authentication Required
Yes

### Authorization
```
* The app owner of the applications can never be deleted.
* User must be owner of the application to delete a manager.
* User must be a manager of the application to delete a member.
```

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
401  Unauthorized
500  Internal Server Error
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
216  USER_NOT_AUTHORIZED_TO_DELETE_MEMBER
217  USER_NOT_AUTHORIZED_TO_DELETE_MEMBER_WITH_SPECIFIED_ROLE
219  APP_OWNER_CANNOT_BE_DELETED
305  APPLICATION_ID_REQUIRED
307  APP_MEMBER_ID_REQUIRED
605  APPLICATION_NOT_FOUND
606  APP_MEMBER_NOT_FOUND
```
