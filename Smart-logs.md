In many ways, rSkybox is a Siri like agent that works with you to help you get your job done.  The goal is to provide an "intelligent" agent in each device/server being monitored, yet keep it simple and fast for a developer to integrate rSkybox into their code base. This is achieved using Smart Logs.

### Smart Logs
Smart logs fully anticipate what the member needs to know to resolve an issue. Here are the types of logs rSkybox supports:

* **traditional** logs (levels: exception, error, info and debug)
* **threshold** logs.  Threshold logs have a built-in threshold and only report issue if threshold exceeding. Example: server latency is an excellent candidate for threshold logs.
* **watch** logs. Watch logs report the first occurrence of an issue to the rSkybox server, but then monitor additional logs locally in the client. There are many types of errors you may want to know if it is happening, but you probably won't take any action unless the error happens repeatedly.
* **i_am_good** logs.  This is a companion log to three types of logs above and is completely optional. It must have exactly the same log ID. This type of log allows the rSkybox server to poll clients when a error happens and basically ask 'is this issue happening for you'.  If the 'i_am_good' log had been called recently, then the client could report the issue has not happened. So whatever is broken on some other client is working on this client.