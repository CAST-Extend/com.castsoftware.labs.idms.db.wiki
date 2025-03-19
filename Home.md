Welcome to the com.castsoftware.labs.idms.db wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an Technology Extension for CA IDMS DB Language.

Extension is Compatible with AIP Console.


<a name="situation"></a>
# In what situation should you install this extension?
If your application contains CA IDMS DB source code and you want to view these object types and their links with other objects, then you should install this extension.

Use Cases of Extension:
- Function Point Counting

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.
It relies on UA and end_application to create links between Cobol and IDMS artifacts.  
Furthermore, it has been tested with:    
- CAST AIP 8.3.23 

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions
Package the CA IDMS DB Source file with .idmsdb file extension. How to generate IDMS DB DDL? using Punch instruction. Contact application DBA for more details.

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions

The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories.

following is the sample jcl to extact DDL for an IDMS Schema(Untested code):

Sample JCL:  https://github.com/CAST-Extend/com.castsoftware.labs.idms.db/blob/master/Sample_jcl_Punch.txt


Sample IDMS DB DDL file:  https://github.com/CAST-Extend/com.castsoftware.labs.idms.db/blob/master/schmprdt.idmsdb
***


The source code for IDMS DB need to be delivered with the following file extensions:

|Source Code Type   | Required Extension |  Mandatory/Optional | Comments   |
| ------------- | ----------------- |  ------------------ | -------------   |
| IDMS DB       | *.idmsdb          | Mandatory           | 1 DB per file   |

<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio using a User Defined UA Job by Selecting IDMS DB from the technology list.

<a name="checks"></a>
## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten

1. Read the UA log
See messages prefixed by [com.castsoftware.labs.idms.db]

2. Read the ApplicationExtensions log and ensure there are no errors. check the "Number of Links Created :" message.


<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
##  List of custom objects

The following objects will be displayed in CAST Enlighten.

|Object Type   | Description |  
| ------------- | ----------------- | 
| idmsdb schema| idms db schema| 
| idmsdb set| idms db set| 
| idmsdb record| idms db record| 
| idmsdb area| idms db area| 
| idmsdb sub schema| idms db sub schema| 


This translates to the following in CAST Enlighten: 

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| accessLink      | idmsdb_set      | idmsdb_area     |
| callLink        | idmsdb_set      | idmsdb_record   |
| accessLink      | Cobol           | idmsdb_record   | BIND DML Verb
| callLink        | Cobol           | idmsdb_record   | COnnect DML Verb
| useDeleteLink   | Cobol           | idmsdb_record   | DisCOnnect,Erase DML Verb
|accessLink       | Cobol           | idmsdb_schema   | Extract DML Verb
|accessReadLink   | Cobol           | idmsdb_record   | FIND,OBTAIN DML Verb
|accessReadLink   | Cobol           | idmsdb_area     | Read DML Verb
|accessWriteLink  | Cobol           | idmsdb_area     | Store, Write DML Verb


<a name="graphical"></a>
## Sample graphical view in Enlighten
![Language Links](https://github.com/CAST-Extend/com.castsoftware.labs.idms.db/blob/master/Flow.JPG)


<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.

## Version 1.0.1 Release Notes
* Remove unwanted files from the folder.

## Version 1.0.2 Release Notes
* Updated GUID calculation logic.

## Version 1.0.3 Release Notes
* Fixed performance issue.

## Version 1.0.5 Release Notes
* Create a copybook from IDMS DB file and Link it to IDMS DB Record.

## Version 1.0.6 Release Notes
* Fixed a bug for file processing.

## Version 1.0.7 Release Notes
* Fixed a bug with bookmark and changed accessLink from area to record to referlink in order to differentiate the link types.

## Version 1.0.8 Release Notes
* Fixed a bug of missing link between Cobol object and IDMS Object.

## Version 1.0.9 Release Notes
* Fixed a bug of missing link between Cobol object and IDMS Object.

## Version 1.0.10 Release Notes
* Fixed performance bug.
## Version 1.0.11 Release Notes
* Upgraded Extension SDK API to 1.6.10 

## Version 1.0.12 Release Notes
* Added linux compatability