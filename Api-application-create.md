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
Yes

### Authorization
Currently open to all users.

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
401  Unauthorized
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
"token"         : "<token>",                      // Authentication token for the application to be used by application
                                                  // REST API calls.
}
```

### apiStatus Values
```
100  SUCCESS
306  APPLICATION_NAME_REQUIRED
406  APPLICATION_NAME_ALREADY_USED
```

### TODO
```
1. Support Billing
2. Any restrictions on the name - example, no spaces.
3. Currently 'match for existing name' is case sensitive
```
