<link href="wiki/styles.css" rel="stylesheet"></link>
### Description
Create a new application.

### Resource URI
```
/rest/v1/applications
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
"name"     : "<name>",     // Required. A unique application name.
"version"  : "<version>",  // Optional. Current version of the application.
}
```

### JSON Returned
```
{
"apiStatus"     : "<status message of request>",  // Contains success indication or error message if API request fails.
"applicationId" : "<application_id>",             // Unique application ID.  Used by the application to make REST calls.
}
```

### apiStatus Values
```
100  SUCCESS
306  APPLICATION_NAME_REQUIRED
406  APPLICATION_NAME_ALREADY_USED
```

### TODOD
```
1. Support Billing
```
