### Description
Create an incident. Note: no known use case where an application would create an incident directly. Instead, an application should create a log, crash or feedback. rSkybox will create the new incident as appropriate. Eventually, we may find a use case where this API will be called directly.

```
An Incident is identified by three keys: name, local endpoint and remote endpoint. An incident is a grouping or 
"bucket" of events where each event matches all three keys.  A rskybox application member can operate on an 
incident by viewing it (and its associated events), disabling it or closing it.

rSkybox also allows an application member to view incidents just by name. When viewed this way, the different 
buckets (often used to identify an development environment) in which this incident currently exists is somehow 
made available to the member for viewing.
```

### Resource URI
```
/rest/v1/applications/<applicationId>/incidents
```

### Method
HTTPS POST

### Authentication Required
Yes

### Authorization
No restrictions.

### Returns
```
201  URI of this new resource is in the response message, in the "Location" header field
401  Authorization Error
500  Internal Server Error
```

### JSON Input
```
{
  "summary"        : "<summary_message>",    // Optional. Summary of the context -- OS version, etc.
  "tags"           : ["tag1", "tag2", ...]   // Required: well known tag. Well known tags: [crash, log, feedback]. 
                                             // User specified tags also supported. Only one well known tag can
                                             // can be specified.
  "name"           : "<name>",               // Required. Name associated with well known tag event. For example, if
                                             // well known tag is 'log', then this field must specify the 'logName'.
  "message"        : "<message>",            // message
                                             // as a string.
  "date"           : "<created_date>",       // Optional.  If provided, use ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
                                             // If not provided, server will set createdDate to time this API request
                                             // is received.
}
```


### JSON Returned
```
{
  "apiStatus"      : "<status message of request>",  // contains success indication or error message if API
                                                     // request fails
  "incident"       : {
      "id"              : "<incident_id>",       // incident ID
      "number"         : "<number>",             // incident number unique for the application
      "status"         : "<status>",             // Possible values: [open, closed]
      "severity"       : "<severity_level>",     // Possible values: 1 - 10 with 10 being the highest. User interface
                                                 // can assign names and or colors to these levels.
      "name"           : "<name>",               // unique name/label assigned to the log by the client application code
      "lastUpdatedDate": "<last_updated_date>",  // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
      "createdDate"    : "<created_date>"         // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
      "tags"           : ["tag1", "tag2", ...]   // at least one of the tags will be well known [crash, log, feedback]
      "eventCount"     : "<event_count>",        // total count of the 'well known tag' events (e.g. log count, crash count)
      "message"        : "<message>",
   }
}
```

### apiStatus Values
```
100  SUCCESS
305  APPLICATION_ID_REQUIRED
320  NAME_IS_REQUIRED
321  WELL_KNOWN_TAG_REQUIRED
421  INVALID_CREATED_DATE_PARAMETER
423  INVALID_TAGS_PARAMETER
605  APPLICATION_NOT_FOUND
```