# Usage

A repository administrator is required to create, change, or delete any settings for this plugin.

1. Click on Settings (gear icon) on the far left.
2. Click the TeamCity Triggers within the WORKFLOW section

![main settings for plugin](images/main.png)

3. Enter username, password, and the main URL for TeamCity
4. Make sure that it can connect by clicking Test Connection

![test connection](images/testConnection.png)

When the connection is successful you well get a message below the Connection Information
header, and the next section below will be come visible.

5. Select the drop down for the build configurations. When this is clicked, the plugin
sends a request to TeamCity to retrieve all build configurations.

![build selection](images/buildSelection.png)

6. Select the configuration you would like to be triggered, and click save.