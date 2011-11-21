&lt;link href=&quot;wiki/styles.css&quot; rel=&quot;stylesheet&quot;&gt;&lt;/link&gt;
### Description
Create a new application member. Email verification will be sent to specified email address.

### Resource URI
/rest/v1/applications/{applicationId}/appMembers

### Method
HTTPS POST

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
201  URI of this new resource is in the response message, in the &quot;Location&quot; header field
500  Internal Server Error
```

### JSON Input
```
{
&quot;emailAddress&quot; : &quot;&lt;email_address&gt;&quot;, // Optional. Summary of the crash.
&quot;role&quot;         : &quot;&lt;role&gt;&quot;,          // Optional. User name of user running the application when the crash occurred.
}
```

### JSON Returned
```
{
&quot;apiStatus&quot; : &quot;&lt;status message of request&gt;&quot;  // Contains success indication or error message if API request fails.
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
