## 12-factor app
- Treat logs as event streams

# Loggregator

- Executor captures stdout and stderr as streams and forwards to Metron (which also lives on the cell as a process) and forwards them to Loggregator.
- Loggrgator is made up of few pieces, one of them is Doppler
- Doppler is responsible for forwarding those logs to different log drains
- Additinally, doppler forwards the logs to Traffic controller, which is responsible for cf logs and Firehose
- Firehose is a web socket end point that exposes app logs, container metrics and ER (Elastic Runtime) component metrics. (Does not include ER component logs)
- Firehose can be connected to different nozzles. There are many different nozzles like visualization tools like Datadog nozzle.

![](https://github.com/rajapudikishore/PCF/blob/master/images/21.JPG)
![](https://github.com/rajapudikishore/PCF/blob/master/images/22.JPG)
![](https://github.com/rajapudikishore/PCF/blob/master/images/23.JPG)

