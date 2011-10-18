### Description
Update specified beta tester. Currently, only the 'version' field can be updated.

### Resource URI
https://mobile-pulse.appspot.com/rest/v1/betaTesters/{betaTesterId}

### Method
HTTPS PUT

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
  "version" : <version>  // Version of the application currently being used by the beta tester.
}
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
}
```

### apiStatus Values
```
100  SUCCESS
304  BETA_TESTER_ID_REQUIRED
604  BETA_TESTER_NOT_FOUND
```

