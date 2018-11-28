## Connecting to message broker using MQQT.fx

**Prerequisites:**
* Install MQTT.fx: [https://mqttfx.jensd.de/](https://mqttfx.jensd.de/)

**Adding connection:**
1. In MQTT.fx click on 'cog' icon
2. In Edit Connections Dialog click on '+' icon (bottom left corner)
3. Add the following details:
* Profile type: MQTT Broker
* Broker address: ec2-52-91-20-33.compute-1.amazonaws.com
* Broker port: 1883
4. Click on 'Apply' to add connection details

**Connecting to Broker using MQTT.fx**
1. Select previously configured connection name from dropdown
2. Click on 'Connect'
3. Status icon (right-hand side in the toolbar) should change colour to green if the connection is successful. If you cannot connect to the broker, please contact the administrator for AWS account. Please make sure the network you are on is not preventing you from the connection for example a corporate network.

**Messages Publishing and Subscribing**
1. Click on 'Subscribe' tab to and enter the message topic and click subscribe
2. Click on 'Publish' tab and add the same topic name and click 'Publish' button
3. The message should be visible in the 'Subscribe' tab and be visible in the 'Log' section













