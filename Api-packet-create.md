### Description
Create a packet.

### Resource URI
```
/rest/v1/applications/<applicationId>/streams/<streamId>/packets
```

### Method
HTTPS POST

### Authentication Required
Yes

### Authorization
Must be a valid application.

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
401  Authorization Error
500  Internal Server Error
```

### JSON Input
```
{
  "body"           : "<body>",               // Required. Body of packet.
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
225  STREAM_CLOSED
305  APPLICATION_ID_REQUIRED
605  APPLICATION_NOT_FOUND
XXX  STREAM_NOT_FOUND
```