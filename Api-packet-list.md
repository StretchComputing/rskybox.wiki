### Description
Get a list of packets sorted in 'date' descending order. Consumer end of a consumer-producer model. Packets are not persisted long term and are only available until retrieved via this API, and then they are deleted.

### Resource URI
```
/rest/v1/applications/<applicationId>/streams/<streamId>/packets
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Parameters
```
None
```

### Returns
```
200  Success
401  Authorization Error
500  Internal Server Error
```

### JSON Returned
```
{
  "apiStatus"         : "<status message of request>",  // contains success indication or error message if API
                                                        // request fails
  "packets" : [ {
    "body"            : "<body>",           // body of packet
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
// status options: [new, archived]
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
225  STREAM_CLOSED
305  APPLICATION_ID_REQUIRED
605  APPLICATION_NOT_FOUND
XXX  STREAM_NOT_FOUND
```