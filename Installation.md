**Note:** This has only been tested with Grafana 4.4.1 and I cannot guarantee it will work with older versions. 

### PRE-REQUISITE PREPARATION
You will need to configure PRTG to add an Access-Control-Allow-Origin HTTP header. This can be done in two simple steps:

**Step -1:** Add a String value named "**AccessControlAllowOriginHTTPHeader**" to the registry key **HKLM\Software\Wow6432Node\Paessler\PRTG Network Monitor\Server\Webserver**.

![](https://neuralfraud.github.io/CORS.png)

**Step 0:** Restart the **PRTG Core Server** service.

### Install and Configure
**Step 1:** Download the current release from the master branch.

**Step 2:** Copy/move the _jasonlashua-prtg-datasource_ directory into your Grafana _data/plugins_ directory.

**Step 3:** Restart the Grafana server.

**Step 4:** Select the **Datasource** page and click the "**Add new**" button.

**Step 5:** Under *Edit Data Source*, Choose a simple name, e.g., "PRTG" and select "prtg" as the data source type. 

**Note:** The PRTG API is usually the url of the PRTG server with "/api" appended, e.g. http://myprtg.domain.com/api

**Step 5(b):** Under *HTTP Settings*, provide the API URL. Typically you should chose "proxy" as the access mode unless you specifically want the web browser to directly communicate with PRTG. 

**Step 5(c):** Skip the *Http Auth* section. 

***Step 5(d):** Under *PRTG API Configuration*, provide the username for the account you will be accessing the API as. For the passhash, you will find this in the PRTG account page for that user. Providing the password will not work. This is barely more secure than nothing - insofar that it is at least a deterrent to the typical unmotivated user.

![Config](https://neuralfraud.github.io/grafana-config-1.png)

**Step 6:** Click the "**Test Connection**" button to verify your datasource connection.

![config - test datasource example.](https://neuralfraud.github.io/grafana-config-2.png)

**Step 7:** Go make dashboards!