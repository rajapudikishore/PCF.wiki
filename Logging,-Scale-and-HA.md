**Fundamental changes impacting app design and delivery**
- Distributed systems
- Ephemeral Infrastructure
- Immutable Infrastucture

**Modern methodology for delivering cloud based apps - 12 Factor app**

- Processes
- Concurrency (Scale Out)
- Disposability (fast startup and graceful shutdown)
- Logs(treat logs as event streams)

# Elastic Runtime architecture

**Subsytems:**
- Diego
- Loggregator
- Cloud Controller API
- Router

## Diego
- Diego is a self-healing container management system that attempts to keep the correct number of instances running in Diego Cells to avoid network failures and crashes. Diego schedules and runs Tasks and Long-Running Processes (LRP).
- Schedules tasks (Staging an app) and Long Running Processes (LRPs) (Eg:Webapp)
- Tasks and LRPs run within a container and the container is immutable
![](https://github.com/rajapudikishore/PCF/blob/master/images/1.jpg)
- Containers run within cells
![](https://github.com/rajapudikishore/PCF/blob/master/images/2.jpg)
- Containers are managed by Garden
![](https://github.com/rajapudikishore/PCF/blob/master/images/3.jpg)
- Rep is a process that runs in a cell as well. Rep represents the cell in BBS/auctions
- An auction is held to bid an execution of a task or LRP
- Executor is a subprocess of the Rep which manages  container allocations
![](https://github.com/rajapudikishore/PCF/blob/master/images/4.jpg)

## Loggregator
- Metron - Forwards logs to Loggregator system
![](https://github.com/rajapudikishore/PCF/blob/master/images/5.jpg)
- BBS (Bulletin Board System) is the API to access Diego database for tasks and LRPs.
![](https://github.com/rajapudikishore/PCF/blob/master/images/6.jpg)
- Brain is responsible for holding Auctions.
![](https://github.com/rajapudikishore/PCF/blob/master/images/7.jpg)
- Loggregator: Handles client requests for logs
![](https://github.com/rajapudikishore/PCF/blob/master/images/8.jpg)
- Firehose: A websocket endpoint that exposes app logs, container metrics and ER (Elastic runtime) component metrics
- Nozzles : Consume the firehose output
![](https://github.com/rajapudikishore/PCF/blob/master/images/9.jpg)

## Cloud Controller API
- Cloud controller exposes an API for using and managing Elastic Runtime (ER)
- Cloud controller persists Org/Space/App data in Cloud Controller DB
- Cloud Controller persists app packages and droplets to BLOB store
- CC Bridge translates app specific messages into the generic language of tasks and LRPs
![](https://github.com/rajapudikishore/PCF/blob/master/images/10.jpg)

## Router
- The router routes traffic to appropriate component
![](https://github.com/rajapudikishore/PCF/blob/master/images/11.jpg)
![](https://github.com/rajapudikishore/PCF/blob/master/images/12.jpg)
![](https://github.com/rajapudikishore/PCF/blob/master/images/13.jpg)
![](https://github.com/rajapudikishore/PCF/blob/master/images/14.jpg)

## High Availability
**1. Availability Zones** 
- Application instances are evenly distributed across availability zones

**2. BOSH**
- Elastic runtime processes are monitored and automatically restarted
![](https://github.com/rajapudikishore/PCF/blob/master/images/15.jpg)
![](https://github.com/rajapudikishore/PCF/blob/master/images/16.jpg)
**3. Failed VMs**
- Failed VMs will be recreated automatically
- In case Router VM crashes,  Resurrector determines a missing VM and requests BOSH Director to provision a new Router VM
![](https://github.com/rajapudikishore/PCF/blob/master/images/17.jpg)

**4. Self healing application instances**
- Once running, failed application instances will be recreated automatically
- Converger checks whether Desired state = Actual state and if not equal, holds an auction and creates new instances
![](https://github.com/rajapudikishore/PCF/blob/master/images/18.jpg)

## commands
- Tail logs: cf logs myapp | grep “API\|CELL”
- Scale memory: cf scale myapp -m 1G (application will restart - there will  be downtime)
- Scale instances: cf scale myapp -i 3 (there will not be any downtime and new instances will be load balanced automatically)
- Application events log: cf events myapp 

## FAQ

- Fundamental changes impacting app design and delivery - distributed systems, affirmal infrastructure, immutable infrastructure 
- Modern methodology for delivering cloud based apps - 12 Factor app - processes, concurrency, disposability, Logs
- How are logs handled - Event streams
- Garden is an interface with many implementations - True (Linux, Windows and more on the way)
- Which component of elastic runtime exposes an api for users to manage applications - cloud controller
- What are 4 levels of HA that keep your applications running - 
- Availability zones (separate racks and zones)
- BOSH managed process like cloud controllers or routers
- Failed VMs (Will be restarted by resuructor)
- self healing application instances (Handled by Brain within Diego)
- What are some of the origin codes that we have seen in the log - cf logs, stg staging, cell for running application
- Where should you write application logs (to Standard Out and standard Err)
- Difference b/w Scaling out (Horizontally - more instances) vs Scaling up (Vertically - memory)?
- How can you tell if your application has been crashing - cf events









