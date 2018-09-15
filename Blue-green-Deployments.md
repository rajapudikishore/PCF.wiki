## Blue-green Deployments
zero down-time while upgrading can be accomplished with blue green deployments

## 12-factor
- Run admin/management tasks as one-off processes Eg: Migrating data

## unacceptable Blue green strategies 
- Databases - Do make changes idempotent Eg: copy data to a new field (don't delete it)
- Non destructive database changes allowed Eg: Don't drop a column
- Do have backward compatible changes Eg: nullable fields

## Blue green deployment demo
- cf routes (prints all existing routes)
- cf map-route (will map a route to a service)
- cf unmap-route (will unmap a route)

## when releasing a new version of an application, adding a new non-nullable field to a database table is an accepatable Blue green strategy?
False.

## How would a roll back situation be handled using a blue green deployment?
unmap the route for next version of application

## what are the design implications does running 2 versions of same application have on your application?
- changes should be backward compatible
- changes should be Non destructive 


 