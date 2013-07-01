### Description
Get a list of incidents sorted in 'date' descending order.

```
An Incident is identified by three keys: name, local endpoint and remote endpoint. An incident is a grouping or 
"bucket" of events where each event matches all three keys.  A rskybox application member can operate on an 
incident by viewing it (and its associated events), disabling it or closing it.

rSkybox also allows an application member to view incidents just by name. When viewed this way, the different 
buckets (often used to identify a development environment) in which this incident currently exists is somehow 
made available to the member for viewing.
```
### Resource URI
```
/rest/v1/applications/<applicationId>/incidents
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
  Default: 'open'
  Possible values: [open, closed, all]

tag:
  Optional
  Default: no default
  Possible values: [crash, log, feedback]

pageSize:
  Optional
  Default: 25
  Possible values: 0 < pageSize <= 1000

cursor:
  Should not be specified for first page, and must be specified for all the following pages. If not present,
    then assumes this is the request for the 'first' page. NOTE: when doing pagination with the cursor, the
    the 'status' and 'tag' fields must remain the same during the series of calls. 'pageSize' can be modified
    for each page retrieved.
  Default: NA
  Possible values: must match exactly the cursor returned by the server in the previous call to this API

Example: /rest/v1/incidents?status=closed&tag=log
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
  "cursor"            : "<cursor_value>",    // opaque cursor value. Used in next API call to do
                                             // pagination.       
  "incidents" : [ {
    "id"             : "<incident_id>",      // unique ID of incident
    "number"         : "<number>",           // incident number unique for the application
    "status"         : "<status>",           // Possible values: [open, closed]
    "severity"       : "<severity_level>",   // Possible values: 1 - 10 with 10 being the highest. User interface
                                             // can assign names and or colors to these levels.
    "name"           : "<name>",             // unique name/label assigned to the log by the client application code
    "lastUpdatedDate": "<last_updated_date>",// ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
    "createdDate"    : "<created_date>",     // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
    "tags"           : ["tag1", "tag2", ...] // at least one of the tags will be well known [crash, log, feedback]
    "eventCount"     : "<event_count>",      // total count of the 'well known tag' events (e.g. log count, crash count)
    "summary"        : "<summary_message>",
    "message"        : "<message>",
    "appId"          : "<application_id>",   // will always be the same as the application_id specified in URL
    "mode"           : "<mode>"              // remote control mode. Possible values: [active, inactive]
    "endpoints"  : [ {                       // endpoint pairs combos of by events that are contained in this incident --
                                             // (i.e. the different incident "buckets" that match this "name")
                                             // Must contain at least one endpoint pair.
      "localEndPoint"  : "<local_endpoint>", // Name of the local end point.
      "remoteEndPoint" : "<remote_endpoint>",// Name of the remote end point.
     }, ... ]                                    
  }, ...]
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
201  INVALID_STATUS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
425  INVALID_PAGE_SIZE_PARAMETER
605  APPLICATION_NOT_FOUND
```