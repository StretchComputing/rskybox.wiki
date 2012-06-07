### Description
Create a new demo user. Used by the iOS rSkybox demo app.

### Resource URI
```
/rest/v1/users/demo
```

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
// no input currently
}
```

### JSON Returned
```
{
"apiStatus"  : "<status message of request>",  // contains success indication or error message if API request fails
"token"      : "<authentication_token>",       // token of demo user created via this API
"appId"      : "<application_id>",             // application ID of demo application created via this API
}
```

### apiStatus Values
```
100  SUCCESS
```
