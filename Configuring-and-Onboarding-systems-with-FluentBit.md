# Configuring and Onboarding systems with FluentBit  
## For an existing application
We need to install fluent bit agent using DockerFile. If it is an existing application it is difficult to update the DockerFile in the repository as we have some flows to merge to the stable branch ( Feature->WIP Branch->Release branch->Master).So we are changing the DockerFile using Jenkins Jobs
### Steps
* Clone the https://github.com/binaryfountain/devops-scripts repository
* Create a new branch from master
* Navigate to dev\fluentbit folder and you can see the config folders for each service
* Create a folder for new service and copy the contents of any existing service
* Now you have a new folder with following files
1. fluentbit.txt - Fluent bit installation lines
2. fluentstart.txt - FLuent bit commands for starting agents
3. Parsers.conf - Parser for Multiline exceptions/logs.
4. td-agent-bit.conf - Agent for application logs
5. td-agent-bit-access.log - Agent for system/access logs if any
* Change the log path in td-agent-bit.conf. We need to get the correct log path either from developers or docker container
```

[INPUT]
    Name tail
    tag tomcat
    path /var/log/konnect-api/konnect-api.log
    .............


```


