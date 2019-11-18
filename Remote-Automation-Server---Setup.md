# Remote automation server for QA Team
* We are using one server(automation-server.us-west-2b.bf.dev) in bf-dev  account for remote execution of automation scripts.
* We are using selenium grid mechanism and using containers for selenium hub and node
![](selenium.PNG)

## Packages installed
* Docker 
## Steps
* Create docker network        
 `docker network create grid`   
* Launch selenium hub    
`docker run -d -p 4444:4444 --net grid --name selenium-hub --restart always selenium/hub:3.141.59-xenon`
* Launch selenium node with chrome driver    
`docker run -d --net grid -e HUB_HOST=selenium-hub -e NODE_MAX_INSTANCES=5 -v /dev/shm:/dev/shm --restart always selenium/node-chrome:3.141.59-xenon  ` 
* Launch selenium node with firefox driver    
`docker run -d --net grid -e HUB_HOST=selenium-hub -e NODE_MAX_INSTANCES=5 -v /dev/shm:/dev/shm --restart always selenium/node-firefox:3.141.59-xenon  `

## URLs
* Grid Url: http://automation-server.dev.binaryfountain.com/grid/console
* HUB Url : http://automation-server.dev.binaryfountain.com/wd/hub 
## Sample code(Java)
### Using Chrome driver
``` DesiredCapabilities cap=new DesiredCapabilities();
cap.setBrowserName("chrome");
cap.setPlatform(Platform.LINUX);
ChromeOptions options = new ChromeOptions();
options.merge(cap);
options.setHeadless(true);
options.addArguments("--no-sandbox");
options.addArguments("--disable-dev-shm-usage");
String huburl ="http://automation-server.dev.binaryfountain.com/wd/hub";
driver=new RemoteWebDriver(new URL(huburl), options);    
```
### Using firefox driver
```
DesiredCapabilities cap=new DesiredCapabilities();
cap.setBrowserName("firefox");
cap.setPlatform(Platform.LINUX);
cap.setCapability("headless", true);
cap.setCapability("marionette", true);
String huburl = "http://automation-server.dev.binaryfountain.com/wd/hub";			
driver = new RemoteWebDriver(new URL(huburl), cap);
```