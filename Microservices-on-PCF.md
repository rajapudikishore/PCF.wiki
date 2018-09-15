## Disadvantages of Monolith
- Traditional Monolithic design patterns are not appropriate for the cloud
Eg: Saving data in files, passing sessions across the application
- Should wait for all fixes in the rest of the app, to push a single fix
- Because everything is coupled so tightly, individual services cannot be scaled
- Too many developers in one code base
- It becomes challenging for developers to understand how everything works together
- Long term commitment to tech stack

## Microservice
- Microservices are loosely coupled Service-Oriented Architechture (SOA) with bounded contexts
- A microservice has a single responsibilty
- Microservices use a bounded context
- orchestration vs choreography
- polyglot apps can be developed
- Device specific gateways
- use cloud friendly architecture (http, REST, amqp)
- change cycles are decoupled. Enabling frequent deploys.
- Allow effient scaling (scale out only the services that are being used most)






