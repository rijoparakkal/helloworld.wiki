# Configuring and Onboarding systems with FluentBit  
## For an existing application
We need to install fluent bit agent using DockerFile. If it is an existing application it is difficult to update the DockerFile in the repository as we have some flows to merge to the stable branch ( Feature->WIP Branch->Release branch->Master).So we are changing the DockerFile using Jenkins Jobs
### Steps
* Clone the https://github.com/binaryfountain/devops-scripts repository
* Create a new branch from master
* Navigate to **dev\fluentbit** folder and you can see the config folders for each service
* Create a folder for service if it is not there and copy the contents of any existing service
* Now you have a new folder with following files
1. fluentbit.txt - Fluent bit installation lines
2. fluentstart.txt - Fluent bit commands for starting agents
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
* Add the above files in branch and merge to master
* We have a automated Jenkins job to upload all the contents of dev folder in devops-scripts to s3 bucket (https://ci.binaryfountain.com/job/copy_scripts_to_s3/)
* Update the Jenkins job of the service as follows
* Navigate to configure, for ex https://ci.binaryfountain.com/view/Docker/job/env1/job/env1-analytics-api/configure
* Add the following contents in the build shell. for ex https://ci.binaryfountain.com/view/Docker/job/env1/job/env1-analytics-api/configure
```
##fluentbit######################
aws s3 cp s3://bf-dev-scripts/fluentbit/analytics-api/td-agent-bit.conf . --profile ecs-dev
aws s3 cp s3://bf-dev-scripts/fluentbit/analytics-api/td-agent-bit-access.conf . --profile ecs-dev
aws s3 cp s3://bf-dev-scripts/fluentbit/analytics-api/parsers.conf . --profile ecs-dev
aws s3 cp s3://bf-dev-scripts/fluentbit/analytics-api/fluentbit.txt . --profile ecs-dev
aws s3 cp s3://bf-dev-scripts/fluentbit/analytics-api/fluentstart.txt . --profile ecs-dev
sed -i "s/@DOCKER_ENV@/$DOCKER_ENV/g" td-agent-bit.conf
sed -i "s/@DOCKER_ENV@/$DOCKER_ENV/g" td-agent-bit-access.conf
sed -i '/ValidationSecureServerCA.crt/r fluentbit.txt' Dockerfile
sed -i '/filebeat start/r fluentstart.txt' start_bf.sh
```
* Update the service name in s3 path accordingly 
* Check and verify that the DockerFile and start_bf.sh is updated correctly after the build
* Check and verify that the logs are coming fine in Kibana (https://kibana.dev.binaryfountain.com/)


## For a new applications
For new applications, we are using Amazon Linux 2 AMI and we have already integrated the fluent bit installation in the image. So we just need to add the configuration files using Jenkins Job
### Steps
* Clone the https://github.com/binaryfountain/devops-scripts repository
* Create a new branch from master
* Navigate to **dev\fluentbit** folder and you can see the config folders for each service
* Create a folder for new service
* Copy the following three files from any existing folder
1. Parsers.conf - Parser for Multiline exceptions/logs.
2. td-agent-bit.conf - Agent for application logs
3. td-agent-bit-access.log - Agent for system/access logs if any
* Change the log path in td-agent-bit.conf. We need to get the correct log path either from developers or docker container
```
[INPUT]
    Name tail
    tag tomcat
    path /var/log/konnect-api/konnect-api.log
    .............
```
* Add the above files in branch and merge to master
* Clone the application repository, for eg. https://github.com/binaryfountain/mozart-web
* Update Docker file for copying the fluent bit agent config files . for eg. https://github.com/binaryfountain/mozart-web/blob/master/.docker/Dockerfile
```
#FluentBit
COPY td-agent-bit.conf /etc/td-agent-bit/
COPY parsers.conf /etc/td-agent-bit/
```
* Update the start_bf.sh script for starting the application . For ex. https://github.com/binaryfountain/mozart-web/blob/master/.docker/start_bf.sh

```
/opt/td-agent-bit/bin/td-agent-bit -c /etc/td-agent-bit/td-agent-bit.conf

```
* Push to stable branch 
* Update Jenkins job of service to copy the fluent bit configuration files from s3 bucket , For eg. https://ci.binaryfountain.com/job/env1/job/env1-mozart-java-retrofit/configure
```
##fluentbit######################

aws s3 cp s3://bf-dev-scripts/fluentbit/mozart-web/td-agent-bit-$SERVER_MODE.conf . --profile ecs-dev
aws s3 cp s3://bf-dev-scripts/fluentbit/mozart-web/parsers.conf . --profile ecs-dev

sed -i "s/@DOCKER_ENV@/$DOCKER_ENV/g" td-agent-bit-$SERVER_MODE.conf
mv td-agent-bit-$SERVER_MODE.conf td-agent-bit.conf

```
* Check and verify that the logs are coming fine in Kibana (https://kibana.dev.binaryfountain.com/)
