## Create app manifest command
cf create-app-manifest attendee-service -p ./manifest.yml

![](https://github.com/rajapudikishore/PCF/blob/master/images/19.JPG)

### Is the manifest uploaded with application bits?
No.It is not. It is parsed by CLI and the CLI sends multiple REST requests to cloud controller to upload your application.

### what are some of the cf commands that you can avoid by creating a manfifest
- cf bind (If you specify a service in Manifest, it will be bound automatically)
- cf env (Environmental variables specified in manifest will be picked up automatically)

