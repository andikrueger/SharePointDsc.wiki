Getting started with SharePointDSC contribution needs a proper development environment. The code base of the SharePointDSC holds unit and integration tests. These tests do have requirements, like 
- The the SharePoint binaries are present
- A certain Active Directory Domain Name and some user accounts
- A SQL Server Instance

The preferred setup should consist of two servers:
1. A server running Active Directory and DNS
2. A server joined to the domain and offering a SQL Server Instance

Please download the following DSC configuration for the Active Directory Server and the to be SharePoint development system. The SQL Server binaries are required to install the SQL Server standard instance.