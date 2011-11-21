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
201  URI of this new resource is in the response message, in the &amp;quot;Location&amp;quot; header field
500  Internal Server Error
```

### JSON Input
```
{
&amp;quot;emailAddress&amp;quot; : &amp;quot;&amp;lt;email_address&amp;gt;&amp;quot;, // Optional. Summary of the crash.
&amp;quot;role&amp;quot;         : &amp;quot;&amp;lt;role&amp;gt;&amp;quot;,          // Optional. User name of user running the application when the crash occurred.
}
```

### JSON Returned
```
{
&amp;quot;apiStatus&amp;quot; : &amp;quot;&amp;lt;status message of request&amp;gt;&amp;quot;  // Contains success indication or error message if API request fails.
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
