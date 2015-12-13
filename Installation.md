**Note:** This has only been tested with Grafana 2.5.0 and 2.6.0-beta1. I cannot guarantee it will work with older versions.

**Step 1:** Download the current release from the master branch.

**Step 2:** Copy/move the _PRTG_ directory into your Grafana _public/app/plugins/datasource_ directory.

**Step 3:** Restart the Grafana server.

**Step 4:** Select the **Datasource** page and click the "**Add new**" button.

**Step 5:** Provide information - choose a simple name, e.g., "PRTG" and provide the API URL and credentials.

![Config](https://neuralfraud.github.io/grafana-config-1.png)

**Step 6:** Click the "**Test Connection**" button to verify your datasource connection.

![config - test datasource example.](https://neuralfraud.github.io/grafana-config-2.png)

**Step 7:** Go make dashboards!