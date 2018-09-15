## Disadvantages of Monolith
- Traditional Monolithic design patterns are not appropriate for the cloud
Eg: Saving data in files on disk, passing session state across the application servers
- Should wait for all fixes in the rest of the app, to push a single fix
- Because everything is coupled so tightly, individual services cannot be scaled
- Too many developers in one code base
- It becomes challenging for developers to understand how everything works together
- Long term commitment to tech stack

## Microservice
- Microservices are loosely coupled Service-Oriented Architechture (SOA) with bounded contexts
- A microservice has a single responsibilty
- Microservices use a bounded context
- orchestration vs choreography (No central orchestrator in middle (like ESB), services can discover each other and talk to each other (choreography design))
- polyglot apps can be developed
- polyglot persistance
- Device specific gateways
- use cloud friendly architecture (http, REST, amqp)
- change cycles are decoupled. Enabling frequent deploys.
- Allow effient scaling (scale out only the services that are being used most)

## challenges with microservices
- significant operations overhead - This has been mitigated with PCF, using Build packs
- Health Management - Mitigated in PCF by using High Availability (HA)
- Monitoring - Mitigated using cf logs, log draing using splunk, paper trail
- scaling -  Mitigated using cf scale and autoscaling
- dynamic routing -  Mitigated using automatic routing and scaling
- Substantial Devops skills required to run microservices

## How does a move to microservices change your team culture
- devops culture
- organize business capabilty teams (every team using their own set of microservices makes supporting much easier)






