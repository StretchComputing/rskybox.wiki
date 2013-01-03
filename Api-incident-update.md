### Description
Update specified incident.

### Resource URI
```
/rest/v1/applications/<applicationId>/incidents/<incidentId>
```

### Method
HTTPS PUT

### Authentication Required
Yes

### Authorization
Must be a member of the application.

### Returns
```
200  Success
401  Authorization Error
500  Internal Server Error
```

### JSON Input
```
{
  "status"        : "<status>",    // Status of client log. Options: [open, closed]
  "severity"      : "<severity>",  // Severity Options: [1 - 10]
  "tags"          : "<tags>",      // Replaces the exiting tag list. Exactly one of the tags must be a 
                                   // well defined tags: [crash, log, feedback].
  "issueTracking" : "<action>",    // Execute action on associated issue tracking service. Action
                                   // options supported ['create']. Silently ignored if issue already exists.
}
```

### JSON Returned
```
{
  "apiStatus" : "<status message of request>",  // contains success indication or error message if API
                                                // request fails
  "incident"  : {
      "id"              : "<incident_id>",       // incident ID
      "number"         : "<number>",             // incident number unique for the application
      "status"         : "<status>",             // Possible values: [open, closed]
      "severity"       : "<severity_level>",     // Possible values: 1 - 10 with 10 being the highest. User interface
                                                 // can assign names and or colors to these levels.
      "name"           : "<name>",               // unique name/label assigned to the log by the client application code
      "lastUpdatedDate": "<last_updated_date>",  // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
      "createdDate"    : "<created_date>"        // ISO 8601 format YYYY-MM-DDThh:mm:ss.fffZ
      "tags"           : ["tag1", "tag2", ...]   // at least one of the tags will be well known [crash, log, feedback]
      "eventCount"     : "<event_count>",        // total count of the 'well known tag' events (e.g. log count, crash count)
      "message"        : "<message>",
      "remoteControlMode" : "<remote_control_mode>", // Possible values: [active, inactive]
      "issueTrackingLink" : "<url_of_link>",         // only specified if issue previously created in
                                                     // in issue tracking service.
   }
}
```

### apiStatus Values
```
100  SUCCESS
203  USER_NOT_AUTHORIZED_FOR_APPLICATION
221  ISSUE_TRACKING_ALREADY_CREATED
222  ISSUE_TRACKING_NOT_SUPPORTED_FOR_THIS_APPLICATION
305  APPLICATION_ID_REQUIRED
319  INCIDENT_ID_REQUIRED
400  INVALID_STATUS_PARAMETER
422  INVALID_SEVERITY_PARAMETER
423  INVALID_TAGS_PARAMETER
605  APPLICATION_NOT_FOUND
609  INCIDENT_NOT_FOUND
```