**12 Factors - Configuration, Backing services**
- Config - Store Config in Environment 
- Backing Services - Treat backing services as attached resources

## Provision mysql to an app:
- Create service: cf create-service p-mysql 100mb-dev myapp-msql
- Bind it to the service: cf bind-service myapp myapp-service
 
- During the mysql binding VCAP_Services for mysql will be injected into the container
- Cf env myapp - Prints out all the environment variables of myapp
- Any PCF unmanaged services can also be provisioned (User provided service instances Eg: Oracle, DB2)
- Cf create-user-provided-service service-name -p uri (cf cups)
- Cf update-user-provided-service service-name (cf uups)

## Marketplace
Managed services advertise a catalog of plans from which instances can be provisioned.
Eg: mysql 100mb, redis dedicated or shared plans

## Service
manages service instance life cycle
- Create
- Bind
- Unbind
- delete

## VCAP_Services
All the configuration of the binded services will be available using an environmental variable called VCAP_SERVICES

## Types of Services instances
- Managed Services (advertised on Market place, which uses Service broker API and provisioned automatically by PCF Eg: Redis, mysql etc.)
- User Provided services (provided services by User and provisioned outside of PCF (not in Market place) Eg: Oracle, DB2, ERP etc.)

### After binding a service to an application, why is the application restarted?
To read the latest environment variables (VCAP_SERVICES)



