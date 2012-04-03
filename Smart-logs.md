In many ways, rSkybox is a Siri like agent that works with you to help you get your job done.  The goal is to provide an "intelligent" agent in each device/server being monitored, yet keep it simple and fast for a developer to integrate rSkybox into their code base. This is achieved using Smart Logs.

### Smart Logs
Here are the types of logs rSkybox supports:

* **traditional** logs (levels: exception, error, info and debug)
* **threshold** logs.  Threshold logs have a built-in threshold and only report issue if threshold exceeding. Example: server latency is an excellent candidate for threshold logs.
* **watch ** logs. Watch logs report the first occurrence of an issue to the rSkybox server, but then monitor additional logs locally in the client. There are many types of errors you may want to know if it is happening, but you probably won't take any action unless the error happens repeatedly.