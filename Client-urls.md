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

(The 'id' parameter where it is used to specify the applicationId is likely to change to 'appId' for consistency.)

```
Settings:  #settings

Applications:  '' or /

Application:  #application?id=<applicationId>

Logs:  #logs?id=<applicationId>
    status=<archived | active>

Log: #log#?id=<logId>&appId=<applicationId>


```