### Description
Get a list of beta testers.

### Resource URI
https://mobilePulse.tr-sandbox.appspot.com/rest/betaTesters

### Method
HTTPS GET

### Authentication Required
No

### Authorization
Currently open to all users.

### Returns
```
200  Success
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
  "betaTesters" : [ {
    "id"          : "<beta_tester_id>",
    "userName"    : "<user_name>",
    "application" : "<application>",
    "version"     : "<version>",
    "instanceUrl" : "<instance_url>"
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
* 100   SUCCESS
```

