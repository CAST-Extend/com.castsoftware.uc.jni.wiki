Welcome to the com.castsoftware.uc.jni wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
   - [Use Cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Java versions compatibility](#javacompatibility)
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
   - [Sample views in CAST Imaging](#imaging)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction
This extension adds support for **JNI** protocol. 

<a name="situation"></a>
# In what situation should you install this extension?
When your Java application uses JNI to call C functions.

<a name="aipcompatibility"></a>
# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 to 8.3.50, and will be also in future versions.
It relies on Extension SDK.

<a name="javacompatibility"></a>
# Java versions compatibility

This extension is compatible with all versions of JDK supported by JEE Analyzer.

<a name="supporteddbms"></a>
# Supported DBMS servers (for Quality Rules)  

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of a JEE analysis.

<a name="operation"></a>
# Operation instructions
<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Run a normal JEE analysis.   

<a name="analysis"></a>
## Analysis processing
  

<a name="checks"></a>
## Checks to be performed upon analysis
 
You can check how many links have been created, from the 3 log messages in ApplicationExtensions log:   
	logging.info("Links created: %s" % str(self.NbActionLinks))   


<a name="expect"></a>
# What results can you expect?
Custom links will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects

none

<a name="links"></a>
## List of links created by the extension   
| link type       | Caller type      | Callee type     | Detection pattern (as of v1.0.0)                                | 
| ----------------|:-----------------|:----------------|:----------------------------------------------------------------|
| callLink        | C function or C++ method    | Java method                  |                                         |
| callLink        | Java method                 | C function or C++ method     |                                         |

<a name="graphical"></a>
## Sample graphical view in Enlighten

TODO: insert a graphical view here

<a name="imaging"></a>
## Sample views in CAST Imaging

TODO: insert a view

<a name="knownIssues"></a>
# Known issues

- none issue known  

<a name="limitations"></a>
# Limitations and potential enhancements

- none   

<a name="rn"></a>
# Release Notes
## Version 1.0.0
First version published   

