This page will help you to set up your SharePointDSC test and development environment. 
* [Install Dependencies](#Install-Dependencies)
* [Clone the repository](#Clone-the-repository)
* [Download DscResource.Tests](#Download-DscResource.Tests)
* [Install all NPM Packages](#Install-all-NPM-Packages)
* [Run Tests](#Run-Tests)

## Install Dependencies
This project has a few minimal dependencies that mus be installed on your developer workstation in order to build and contribute to the project.

* [PowerShell](#PowerShell)
* [Pester](#Pester)
* [Node.js & NPM](#Node.js--npm)
  * [Global NPM Packages](#Global-NPM-Packages)

### PowerShell 
The minimum PowerShell version required is 4.0, which ships in Windows 8.1 or Windows Server 2012R2 (or higher versions). The preferred version is PowerShell 5.0 or higher, which ships with Windows 10 or Windows Server 2016. This is discussed on the SharePointDsc wiki, but generally PowerShell 5 will run the SharePoint DSC resources faster and with improved verbose level logging.

### Pester
Pester is used to run the tests. Download and install [Pester](https://github.com/pester/Pester).

### Node.js & NPM
Node.js is used to run [gulp based tests](https://github.com/PowerShell/SharePointDsc/wiki/Running%20Gulp%20based%20tests). Install th latest stable version of Node.js or the long-term support (LTS) version on your machine.
The installation of Node.js includes NPM, the package manager.

### Global NPM Packages
Running tests is based on gulp. Gulp has to be installed globally:
`npm install -global gulp`

## Clone the repository
git clone https://github.com/PowerShell/SharePointDsc.git sharepointdsc

## Download DscResource.Tests
Download the latest release of [DscResource.Tests](https://github.com/PowerShell/DscResource.Tests) and extract it to the following folder in your local repository: \Modules\SharePointDsc\DscResource.Tests

## Install all NPM Packages
Once you have the codebase, you need to install the NPM packages. Run the following command:
`npm install`

## Run Tests
There are two kind of tests in SharePointDSC.
1. [Unit Tests](#Unit-Tests)
2. [Integration tests with a SharePoint Farm](#Integration-tests-with-a-SharePoint-Farm)

### Unit Tests
The unit tests can be run started with the following commands:
`Invoke-Pester`

Invoke-Pester will also trigger the actual test which require a SharePoint environment in place.

### Integration tests with a SharePoint Farm
In case you want to run the integration tests that require a SharePoint farm there are the following prerequisites:
* Domain named 'dsc.lab' with Domain Netbios Name 'dsc'
* Service Accounts: See [GlobalVariables.psd1](https://github.com/PowerShell/SharePointDsc/blob/dev/Tests/Integration/GlobalVariables.psd1)
* A local SQL Server Instance
* SharePoint Binaries extracted to "C:\Binaries\SharePoint"
