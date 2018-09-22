## Service Broker API
- REST based API over http = service brokers can run anywhere

## Service Broker API Summary
- Catalog management - describes the plans offered by the service
- Provision - create a service instance
- Deprovision - delete a service service
- Bind - create a binding between an app and service instance
- Unbind - delete binding

## Binding 
- provide unique credentials per binding

![](https://github.com/rajapudikishore/PCF/blob/master/images/26.JPG)

## Create service broker
- cf create-service-broker

![](https://github.com/rajapudikishore/PCF/blob/master/images/27.JPG)

## FAQ
- where does a service broker have to be deployed - It can be deployed somewhere, where cloud controller can reach it via an https call
- why provide unique credential per binding? - Its recommended as a best practice, so that it does not affect other applications during unbinding
- can service broker support upgrade or downgrade of a service - only upgrade is supported
- The broker is required by the cloud controller to respond within how many seconds? -  60 seconds
- does provisioning have to be done synchronously? - No
- do all services need to be bindable - No
