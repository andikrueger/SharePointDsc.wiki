# Minimal Path to Awesome

This page will help you to set up your SharePointDSC test and development environment. 

## Install Dependencies
This project has a few minimal dependencies that mus be installed on your developer workstation in order to build and contribute to the project.

- [PowerShell](#PowerShell)
- [Node.js & NPM](#Node.js--npm)
 - [Global NPM Packages](#Global-NPM-Packages)

### PowerShell 
The minimum PowerShell version required is 4.0, which ships in Windows 8.1 or Windows Server 2012R2 (or higher versions). The preferred version is PowerShell 5.0 or higher, which ships with Windows 10 or Windows Server 2016. This is discussed on the SharePointDsc wiki, but generally PowerShell 5 will run the SharePoint DSC resources faster and with improved verbose level logging.

### Node.js & NPM
Node.js is used to run [gulp based tests](https://github.com/PowerShell/SharePointDsc/wiki/Running%20Gulp%20based%20tests). Install th latest stable version of Node.js or the long-term support (LTS) version on your machine.
The installation of Node.js includes NPM, the package manager.

### Global NPM Packages
Running tests is based on gulp. Gulp has to be installed globally:
`npm install -global gulp`

## Clone the repository


## clone the PowerShell DSC Tests repository
https://github.com/PowerShell/DscResource.Tests

## Install all NPM Packages

`npm install`

