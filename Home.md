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

**Get-MerakiNetworks**
* **Description**: Retrieve All networks in the Organization

**Get-MerakiNetwork**

* **Description**: Retrieve a specific network
* **Parameters**:
* * **NetworkID**: The ID of the network to retrieve