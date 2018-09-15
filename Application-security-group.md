## security groups 
- security groups are virtual firewalls that control egress/outbound traffic for applications
- using security groups you can whitelist what the app should have access to when staging

## space security groups
- These are security-groups that apply to applications running on a particular space

## security group rules file 
is a json file with an array of objects where you define
- protocal
- destination 
- ports
![](https://github.com/rajapudikishore/PCF/blob/master/images/20.JPG)

## commands
- cf security-groups (lists all security  groups)
- cf security-group all_open (opens all_open security group to view)

- cf staging-security-groups (shows what security-group will be applied during staging our app)
- cf running-security-groups (shows what security-group will be applied during running our app)
- cf unbind-running-security-group all_open (unbinds the running-security-group but will only apply after restarting app)

## create and bind security group
- cf create-security-group name File-location
- cf bind-security-group security-group-name organization-name space-name

## what is the relationship between running security groups and space security groups?
- Its a union of both those groups. If you whitelist a IP in either of these security group your application would be able to take advantage of that







