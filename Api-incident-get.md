### Description
Get detailed information on the specified incident.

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
/rest/v1/applications/<applicationId>/incidents/<incidentId>
```

### Method
HTTPS GET

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Parameters
```
includeEvents:
  Optional
  Description: if true, the list of events associated with this incident are also returned
  Default: false
  Possible values: [true, false]

localEndPoint:
  Optional, but must be specified if remoteEndPoint is specified
  Description: incidents store events in buckets based on keys: name, local endpoint and remote endpoint. This field 
               partially identifies which incident bucket to return.
  Default: first incident bucket found (typically only left blank if it's assumed there is only a single bucket)
  Possible values: any string

remoteEndPoint:
  Optional, but must be specified if localEndPoint is specified
  Description: incidents store events in buckets based on keys: name, local endpoint and remote endpoint. This field 
               partially identifies which incident bucket to return.
  Default: first incident bucket found (typically only left blank if it's assumed there is only a single bucket)
  Possible values: any string

Example: /rest/v1/applications/<applicationId>/incidents/<incidentId>?includeEvents#true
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
  "apiStatus"       : "<status message of request>",  // contains success indication or error message if API
                                                      // request fails
  "id"              : "<incident_id>",                // exact same incident ID that was passed in via the
                                                      // URL
  "number"         : "<number>",             // incident number unique for the application
  "status"         : "<status>",             // Possible values: [open, closed]
  "severity"       : "<severity_level>",     // Possible values: 1 - 10 with 10 being the highest. User interface
                                             // can assign names and or colors to these levels.
  "name"           : "<name>",               // unique name/label assigned to the event by the client application code
  "localEndPoint"  : "<local_endpoint>",     // Name of the local end point which is same as the one requested
  "remoteEndPoint" : "<remote_endpoint>",    // Name of the remote end point which is same as the one requested

  "lastUpdatedDate": "<last_updated_date>",  // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
  "createdDate"    : "<created_date>",       // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
  "tags"           : ["tag1", "tag2", ...]   // at least one of the tags will be well known [crash, log, feedback]
  "eventCount"     : "<event_count>",        // total count of the 'well known tag' events (e.g. log count, crash count)
  "summary"        : "<summary_message>",
  "message"        : "<message>",
  "appId"          : "<application_id>",     // will always be the same as the application_id specified in URL
  "mode"           : "<mode>",               // remote control mode. Possible values: [active, inactive]
  "events" : {                               // only returned if includeEvents paramater is true
     "crashes"  :  [{crash1}, {crash2}, ...],     // see List Crashes API for details of crash fields returned
     "logs"     :  [{log1}, {log2}, ...],         // see List Logs API for details of log fields returned
     "feedback" :  [{feedback1}, {feedback2} ...] // see List Feedback API for details of feedback fields returned
   },
  "issueTrackingLink" : "<url_of_link>",   // only specified if issue previously created in in issue
                                           // tracking service.
}

// Fields only returned if they have been set. So if a field has never been set, neither the 'label' nor
// 'value' are returned in the JSON object.
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
305  APPLICATION_ID_REQUIRED
503  LOCAL_AND_REMOTE_ENDPOINTS_MUST_BE_SPECIFIED_TOGETHER
605  APPLICATION_NOT_FOUND
609  INCIDENT_NOT_FOUND
```