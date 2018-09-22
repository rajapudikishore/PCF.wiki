## Build packs
- bin/detect - Determines whether the build pack can stage the application
- bin/compile - builds the droplet
- bin/release - provides information on how to run the application

## Detection Criteria: normally it checks whether the file exists
- ruby - Gemfile exists
- Node - Package.json exists
- Python - setup.py exists

## bin/detect
- cf push - cell iterates over all admin and system build packs calling: bin/detect scripts until one returns exit code 0
- cf push -b <build pack url|name> - bin/detect is not called, instead the specified build pack is used

## bin/compile - provides any of the following if needed
- Runtime - Java VM, Ruby Interpreter, Javascript interpreter
- App Server - Tomcat, Nginx, WEBrick
- Support libraries - Ruby gems, NPM packages

## bin/release - Output a YAML document in the following form
![](https://github.com/rajapudikishore/PCF/blob/master/images/25.JPG)
only the web:value is used to get the start command for the app

## demo
- cf buildpacks - lists all build packs
- push a custom build pack - cf push (app-name) -p *.jar -b (build-pack-url)

## set environment variables to alter build pack

You can set a version of a java using following command. Similarly, you can set a Tomcat version etc.

cf set-env (app-name) JBP_CONFIG_OPEN_JDK_JRE "{ jre: { version : 1.8.0_45 }}"

## FAQ
- which script is responsible for building droplet - compile script
- How do build packs help you manage security issues - instead of patching systems manually, simply upload the patch build packs and then restage your application
- when you change a build pack, is cf restart sufficient - No. we have to restage the application for the latest droplet to be built with this updated build script
