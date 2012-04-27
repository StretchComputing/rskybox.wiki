### Description
Get a list of feedback sorted in 'date' descending order.

### Resource URI
```
/rest/v1/applications/<applicationId>/feedback
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Parameters
```
status:
  Optional
  Default: 'new'
  Possible values: [new, archived, all]

incidentId:
  Optional
  Description: if specified, returned list is filtered using the specified incident ID
  Default: no default. If not specified, then no incident filtering is done.
  Possible values: incident ID of 'owning' incident

Example: https://mobile-pulse.appspot.com/rest/feedback?status=archived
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
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
  "feedback" : [ {
    "id"          : "<feedback_id>",
    "number"      : "<number>",                 // feedback number unique for the application
    "date"        : "<recorded_date>",
    "userName"    : "<user_name>",
    "instanceUrl" : "<instance_url>",
    "status"      : "<status>",
    "appId"       : "<application_id>",        // will always be the same as the application_id specified in URL
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
// status options: [new, archived]
// date: returns ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
400  INVALID_STATUS_PARAMETER
605  APPLICATION_NOT_FOUND
```