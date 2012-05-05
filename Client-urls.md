## Listing of URLs for HTML5 Client

### Pre-login
```
Home/Signup:  /

Login:  /#login

Confirm:  /#confirm?
    emailAddress=<emailAddress>
    phoneNumber=<phoneNumber>
    preregistration=<true | false>
    memberConfirmation=true
```

### Main Client Application
All urls that follow are prefaced with "/html5".

```
Settings:  #settings

Applications:  '' or /

Application:  #application?appId=<applicationId>

Log Incidents:  #iLogs?appId=<applicationId>
    status=<archived | new>

Log Incident:  #iLog?id=<logIncidentId>&appId=<applicationId>

Crashes:  #iCrashes?appId=<applicationId>
    status=<archived | new>

Crash:  #iCrash?id=<crashIncidentId>&appId=<applicationId>

Feedback List:  #iFeedbackList?appId=<applicationId>
    status=<archived | new>

Feedback:  #iFeedback?id=<iFeedbackIncidentId>&appId=<applicationId>

Members:  #members?appId=<applicationId>

Member:  #member?id=<memberId>&appId=<applicationId>

New Member:  #newMember?appId=<applicationId>

End Users:  #endusers?appId=<applicationId>

End User:  #enduser?id=<enduserId>&appId=<applicationId>
```