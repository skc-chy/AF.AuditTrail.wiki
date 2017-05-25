## Introduction

AF.AuditTrail is an audit framework which can log every change set of Records. The framework maintain history of each records similarly like TFS or SVN.                                                 
### How to Get ?

1) Install AF.AuditTrail from nuget. 
2) Download database script from [here](https://github.com/skc-chy/AF.AuditTrail.Script) and run in target database to create tables & store procedure required for this component.

## Step by Step implementation guide of AF.AuditTrail

Open Visual studio and create a WebForm project. 

Go to nuget package manager console and install AF.AuditTrail. This component has dependency on nuget package AF.DataAccessor.


`install-package AF.AuditTrail`

Add below configuration section in `<configSections></configSections>`
 

`<section name="AFServerSection" requirePermission="false" type="Architecture.Foundation.DataAccessor.Configuration.Server.AFServerSection, Architecture.Foundation.DataAccessor"/>`

`<section name="AFDatabaseSection" requirePermission="false" type="Architecture.Foundation.DataAccessor.Configuration.Database.AFDatabaseSection, Architecture.Foundation.DataAccessor"/>`

`<section name="AFAuditSection" requirePermission="false" type="Architecture.Foundation.AuditTrail.Configuration.AFAuditSection, Architecture.Foundation.AuditTrail"/>`


Add below section in config file within `<Configuration></Configuration>` tag

`<AFServerSection>`                                                          
`<Elements>`                                                                        
`<add Order="1" ServerName="localhost"/>`                                                           
`</Elements>`                                                                      
`</AFServerSection>`                                                                      

`<AFDatabaseSection>`                                                            
`<Elements>`                                                                      
`<add Name="AF" InitialCatalog="Database" UserID="UserID" Password="Password"/>`                              
`</Elements>`                                                                           
`</AFDatabaseSection>`                                                             

`<AFAuditSection>`                                                                   
`<Elements>`                                                                     
`<add ConnectionStringName="AF" SchemaName="dbo"/>`                                                           
`</Elements>`                                                                             
`</AFAuditSection>`                                                                              


If you want to move framework related Store procedures and Tables into different Schema instead of default Schema dbo, then specify the Schema name inside **AFAuditSection** section.

Download Database Script from **Downloads** tab and run these script on target database to install required tables & store procedure for AF.AuditTrail.

Now the application is ready to use the Component.

I am using the same sample project which i was created for [AF.DataAccessor](https://github.com/skc-chy/AF.DataAccessor). The project has one table name *Employee* which storing employee data collected through UI.

### Decorate DTO class
Open class **AuditTrailEntity** and inherit interface **IAFAuditable**. This interface will add two method in the DTO class. 

**GetAuditPrimaryKey -** Return the primary key from this method. In case you have composite primary key, return list of keys.

**GetAuditParentKey -** This method is required when the DTO class is part of another class. For example, you have employee module and this module save data into three tables, Employee, EmployeeDetail & Address. Now you have a DTO class of Address which is part of employee record. in this class needs to send the primary key of employee record. lets say EmployeeID. In case it is independent DTO class, return empty from this method.

By default all properties of the DTO class would be considered for Auditing. If you want to exclude any property to being part of Audit; add attribute **AFAuditExclude** for that property.


`[AFAuditExclude]`                                                                           
`public string Phone { get; set; }`                                                                   

### Audit Insert/Update/Delete operations

Go to **AddEmployee** method in DAL class. This method calling store procedure to insert record. We will introduce the Audit framework here.

If the insert operation done successfully, then call Audit trail framework to log the operation.


`AFAudit.AuditTrail<AuditTrailEntity>(employeeData, new Guid("B40BCBDC-2B75-4E52-824B-093C5F1CD172"), AuditType.StringFormat, ActivityType.Insert, new Guid("702D796B-6C52-40F1-93EE-8BB004E32B2F"));`


**First parameter -** The first parameter is object of DTO class.                                               
**Second parameter-** The second parameter is Audit ID. We need to define unique Audit ID for each module.               
**Third parameter-** The third parameter is type of Audit, i.e StringFormat or XMLFormat. If it is StringFormat , then all property values will store into database in CSV format and if it is XMLFormat then whole DTO object would be serialized and stored in XML format.                                                                                 
**Note :** If XMLFormat selected, then **AFAuditExclude** attribute would be override and complete class would be stored into audit table.
**Fourth parameter-** The fourth parameter is Activity type. i.e Insert, Update or Delete operation.                           
**Fifth parameter-** The fifth parameter is user id, who is doing the operations. The user id needs to be Guid.        

It is Done!

For Update or Delete operations, You need to follow the same steps, the only change would be the *ActivityType*.

### Audit Report

The framework contain inbuilt functions to get Audit reports. 

To get all Audit log information

`var allAuditLog = AFAudit.GetAuditRecordList();`


To get module wise Audit log information

`var moduleWiseAuditLog = AFAudit.GetAuditRecordList(Guid auditModuleID);`


To get detail change set of each Audit log

`IDictionary<String,String> changeSet = AFAudit.GetAuditTrailDataByAuditID(Guid auditID);`


**If you have any comments or suggestions, Please write to : skc.chy@gmail.com with subject line : AF.AuditTrail**