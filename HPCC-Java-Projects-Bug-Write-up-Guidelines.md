# HPCC Java Projects Bug Write-up Guidelines

Users are encouraged to disclose suspected bugs and are asked to adhere to the following guidelines in order to effectively and accurately triage and resolve issues.

* Confirm the issue is indeed a bug before reaching out to the developers or opening a bug ticket. 
    * Please review the ([HPCC Java Projects common issues](https://nam11.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fhpcc-systems%2Fhpcc4j%2Fwiki%2FCommon-Issues-and-Solutions&data=05%7C01%7CRodrigo.Pastrana%40lexisnexisrisk.com%7C935fd37647b14ee1528808db24cd6a03%7C9274ee3f94254109a27f9fb15c10675d%7C0%7C0%7C638144236889731197%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=jE8VEqxjMffMa2DaqgFVqPdlMqhU%2FwfaJNVsEUEY5pc%3D&reserved=0)) wiki entry
    * Review existing (open/closed) Jiras to avoid duplicates and to find accepted solutions
* Confirm the issue is directly related to HPCC logic
    * Reproduce issue with as little 3rd party logic as possible
    * DFSClient users can use the DfsClient ([FileUtility](https://nam11.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fhpcc-systems%2Fhpcc4j%2Fblob%2Fmaster%2Fdfsclient%2Fsrc%2Fmain%2Fjava%2Forg%2Fhpccsystems%2Fdfs%2Fclient%2FFileUtility.java&data=05%7C01%7CRodrigo.Pastrana%40lexisnexisrisk.com%7C935fd37647b14ee1528808db24cd6a03%7C9274ee3f94254109a27f9fb15c10675d%7C0%7C0%7C638144236889731197%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=yDiZjPjB1CR3BcdrnRjnsdeoss65SuyL3KnTYtMDmy8%3D&reserved=0)) to reproduce file stream issues.
* If the issue is confirmed to be an HPCC bug create a Jira with all information needed to reproduce the issue
    * Provide clear and descriptive title and summary of the issue
    * Include Java JRE/JDE provider/version
    * Include HPCC Java library build version
    * Include target HPCC build version
    * Provide all relevant environment details
    * Provide detailed reproduction steps 
    * Include expected results and actual results
    * Provide all supporting logs  
        * Java library reports logs to hpcc4j logger
        * ESP logs are very informative and should be included (might need to request from ops team)
        * For file stream issues, DAFILESRV logs should also be included(sp) (might need to request from ops team)
