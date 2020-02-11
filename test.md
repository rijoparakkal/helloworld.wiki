# Logic Monitor checks for RIO dashboard and localmanager

Here we are exploring the Logic Monitor check to attempt to log into the applications and alarm if they are unable to.
### Technologies using
 - Python
 - Selenium
 - Google Chrome headless browser
 - Logic Monitor
 ## Steps for the implementation
 ### **Python/Selenium script for performing following operations**
 - Open the URL
```
driver = webdriver.Chrome(executable_path='/usr/bin/chromedriver', options=options, service_args=['--verbose', '--log-path=/tmp/chromedriver.log'])
driver.get("https://localmanager.rioseo.com")
```
 - Type the username and password and click to login
```
username = driver.find_element_by_id("inputEmail")
password = driver.find_element_by_id("inputPassword")
username.send_keys("****")
password.send_keys("****")
login_attempt = driver.find_element_by_id("loginSubmitButton")
driver.execute_script("arguments[0].click();", login_attempt)
```
 - Select the client in next page
```
try:
    myElem = WebDriverWait(driver, delay_for_load).until(EC.presence_of_element_located((By.ID, 'loginWrap')))
    #print ("Domain page loaded")
    domain_select = driver.find_element_by_id("loginSubmitButton")
    driver.execute_script("arguments[0].click();", domain_select)
except TimeoutException:
    print ("Loading took too much time!")
```
 - Wait for next page to load completely and check for a DOM element in locations page
 -  If the element is present in the page then return some string otherwise throw the exception.
```
try:
    myElem = WebDriverWait(driver, delay_for_load).until(EC.presence_of_element_located((By.ID, 'summary-body')))
    print ("present")
except TimeoutException:
    print ("Loading took too much time!")
```
### **Copy the scripts to server**
- Currently we are using one server in bf-dev account as the executor    
> Server Name : Logic Monitor - Transactions check    
> IP: 172.31.225.152 
- Scripts are in following location    
> /home/ec2-user/automation
### Create the data source in Logic Monitor
- Click on settings -> DataSources -> Add
- Select the collector as Script
- Upload the shell script for running python/selenium script (python3 /home/ec2-user/automation/localmanager.py)
- Fill the script name
- Add Datapoint
- Select `Content the script writes to the standard output`
- Select `Interpret output with` and choose `look for presence of a string`
- In Regex, type the output string which we added in python script
- Enable the alert by adding the treshold value to zero, that means if string is present then it will return 1 and if string is not there means it will return 0.

