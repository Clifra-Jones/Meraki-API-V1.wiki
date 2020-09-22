# Welcome to the Meraki-API-V1 wiki!

This module follows up on the Meraki-API V0 module adding new functionality incorporated in the new v1 API.

**Contributor Note**: This module is not separated into multiple files/folders reflecting the change in the API. Files are organized based on Organization, Networks Devices and Products. 

## Command Reference

### Organizational Functions

**Set-MerakiAPI**

* **Description**: Save configuration information in the user profile.
* **Parameters**:
* * **APIKey**: Meraki API Key 
* * **OrgID**: Organizational ID


**Get-MerakiOrganizations**

* **Description**: Retrieve the Organization information the user has access to.
* **Parameters**:
* * **APIKey**: Meraki API Key

* **Alias**: GMOrgs

**Get-MerakiOrganization**

* **Description**: Retrieve an organization.
* **Parameters**:
* * **OrgId**: Organization ID

* **Alias**: GMOrg

**Get-MerakiNetworks**
* **Description**: Retrieve All networks in the Organization

* **Alias**: GMNets

**Get-MerakiNetwork**

* **Description**: Retrieve a specific network
* **Parameters**:
* * **networkId**: The ID of the network to retrieve

* **Alias**: GMNets

**Get-MerakiOrganizationConfigTemplates**
* **Description**: Get configuration templates
* **Parameters**:
* * **OrgID**: Organization ID. If omitted will be read from config file.

* **Alias**: GMOrgTemplates

**Get-MerakiOrganizationDevices**
* **Description**: Get all devices in an organization
* **Parameters**:
* * **OrgID**: Organization ID, if omitted pulled from configuration file.

* **Alias**: GMOrgDevs

**Get-MerakiOrganizationAdmins**
* **Description**: Get Organization Administrators
* **Parameters**
* * **OrgID**: Organization Id. If omitted, then pulled from config file.

* **Alias**: GMOrgAdmins

**Get-MerakiOrganizationAdmins**
* **Description**: Get Organization Administrators
* **Parameters**
* * **OrgID**: Organization Id. If omitted, then pulled from config file.

**Get-MerakiOrganizationConfigurationChanges**
* **Description**: Get Change log entries.
* **Parameters**:
* * **OrgID**: Organization ID. If omitted then pulled from config file
* * **StartTime**: Start date to pull logs (cannot be > 365 days old)
* * **EndDate**: End date to pull logs. 
* * **TimeSpan**: Time span in days prior to today to pull logs. Cannot be > than 365 days prior to current date. If used, do not specify Start and End Dates.
* * **PerPage**; Number of records per page. 3 - 5000 The default is 5000 
* * **NetworkID**: Network ID to filter logs by.
* * **AdminID**: Admin ID to filter logs by.

**Examples**
Filter logs for last 10 days by Administrator.
>Get-MerakiOrganizationAdmins | Where-Object {$_.Name -eq "John Doe"} | Get-MerakiOrganizationConfigurationChanges -TimeSpan 10

Filter logs for changes to the Miami network that occurred between 6/1/2020 and 6/30/2020
>Get-MerakiNetworks | Where-Object {$_.Name -like "*Miami*"} | Get-MerakiOrganizationConfigurationChanges -StartTime "06/01/2020" -EndTime "06/30/2020"

* **Alias**: GMOrgCC

**Get-MerakiOrganizationThirdPartyVPNPeers**
* **Description**: Get third party VPN peers for the Organization
* **Parameters**:
* * **OrdID**: Organization ID
* * * If omitted it will be read from configuration file.

* **Alias**: GMOrg3pVP

**Get-MerakiOrganizationInventory**
* **Description**: Get inventory for the organization
* **Parameters**:
* * **OrgID**: Organization ID
* * * If omitted will be read from configuration file

* **Alias**: GMOrgInv

### Network Functions
**Get-MerakiNetwork**

* **Description**: Retrieve a specific network
* **Parameters**:
* * **NetworkID**: The ID of the network to retrieve

* **Alias**: GMNet

**Get-MerakiNetworkDevices**

* **Description**: Retrieve all devices in a network.
* **Parameters**:
* * **id**: Network ID
* * * Accepts Pipeline input

* **Alias**: GMNetDevs


* **Description**: Get Meraki network events
* **Parameters**:
* * **id**: Network ID
* * * Accepts pipeline input.
* * **ProductType**: Can be one of wireless, appliance, switch, systemManager, camera, cellularGateway, 
* * * Required
* * **includedEventTypes**: Array of event types to include.
* * **excludedEventTypes**: Array of event types to exclude.
* * **deviceMac**: MAC address of device to filter on
* * **deviceName**: Name of device to filter on.
* * **clientName**: Name of client to filter on.
* * **clientIP**: IP of client to filter on.
* * **clientMac**: MAC address of client to filter on.
* * **smDeviceName**: System Manager name to filter on.
* * **smDeviceMac**: System Manager MAC to filter on.
* * **perPage**: Number of event to retrieve per page. Can be 3-5000, 5000 is default.
* * **startingAfter**: Get events after this date time.
* * * If omitted, the call will retrieve the number of events specified by the pageSize parameter prior to the time specified in the endingBefore parameter.
* * **endingBefore**: Get events ending before this date time.
* * * If omitted, the call will retrieve the the number of events specified in the pageize parameter after the time specified in the startingAfter parameter.
* * * If both startingAfter and endingBefore are omitted the call will retrieve the number of events specified in the pageSize parameter prior to the current date, time.
* * **first**: Get the first result page.
* * **prev**: Get the previous result page.
* * **next**: Get the next result page.
* * **last**: Get the last result page.

* **Alias**: GMNetEvents

Note: You can get a list of event types in use for a network use the Get-MerakiNetworkEventTypes

**Examples**

Get content filtering network events for a network.
>Get-MerakiNetworks |{$_.Name -like "*Dallas*"} | Get-MerakiNetworkEvents -includedEventTypes 'cf_block' -ProductType appliance

Get network events for a specific client
Get-MerakiNetworkEvents -clientName 'DALJohnDoe'

**Paging**

The maximum number of events you can retrieve per call is 1000. There are many events and 1000 events may only span a time period of a few minutes. To retrieve more events you can use subsequent function calls with the paging parameters.

In the following command we retrieve the the content filtering events for the Dallas network for the month of June.
>Get-MerakiNetworks |{$_.Name -like "*Dallas*"} | Get-MerakiNetworkEvents -includedEventTypes 'cf_block' -ProductType appliance -startingAfter "06/01/2020" -endingBefore "06/30/2020" -pageSize 50

This call will retrieve the first 50 events that meet the time span specified. There are significantly more events that meet this criteria. To retrieve the next page of events reissue the call and append the -next paging parameter.

>Get-MerakiNetworks |{$_.Name -like "*Dallas*"} | Get-MerakiNetworkEvents -includedEventTypes 'cf_block' -ProductType appliance -startingAfter "06/01/2020" -endingBefore "06/30/2020" -pageSize 50 -next

If -endingBefore is not specified, -last will retrieve the page prior to the current date & time.

If -startingAfter is not specified, -first will not return a page.

If you issue a subsequent call without a paging parameter, paging is reset.


Examples:
Get devices in a specific network
>Get-MerakiNetworkDevices -id N-XXXXXXXXXXXXXXX

**Get-MerakiNetworkEventTypes**
* **Description**: Get event types in use for a network.
* **Parameters**:
* * **id**: Network ID.
* * * Accepts pipeline input.

* **Alias**: GMNetET

### Device Functions

**Get-MerakiDevice**

