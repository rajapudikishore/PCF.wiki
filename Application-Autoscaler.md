# Appplication Autoscaler
Horizontal scaling will be done based on CPU thresholds or scheduling

cf m (explore what is there in marketplace)
cf m -s app-autoscaler (see the plans offered by app-autoscaler)

## service plans
- Bronze - Less resource intensive. This plan monitors and scales applications every 5 minutes.
- Gold - The closest to real time. This plan monitors and scales applications every 30 seconds.

## create app autoscaler service
cf create-service app-autoscaler gold autoscaler

## bind autoscaler service
cf bind-service app-name autoscaler

## Types of Autoscaling
- CPU thresholds - increase or decrease instances based on CPU lows and highs (average CPU% of all instances will be used to autoscale)
- Scheduling - schedule increase or decrease instances based on fixed time

![](https://github.com/rajapudikishore/PCF/blob/master/images/24.JPG)

## How to handle autoscaling at the data tier
- There are several tools available like Pivotal Gemfire that can autoscale at the data level as well

 
