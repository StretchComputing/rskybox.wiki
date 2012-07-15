### Description
Create a stream.

### Resource URI
```
/rest/v1/streams
```

### Method
HTTPS POST

### Authentication Required
Yes.

### Authorization
Must be a member of the application.

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
500  Internal Server Error
```

### JSON Input
```
{
  "endUserEmailAddress"     : "<email_address>",      // Email address of end user.
}
```

### JSON Returned
```
{
  "apiStatus"  : "<status message of request>",  // contains success indication or error message if API request fails
  "id"         : "<stream_id>",                  // web safe ID of new stream
}
```

### apiStatus Values
```
100  SUCCESS
XXX  End User not found
```