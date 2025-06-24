Users are encouraged to disclose suspected bugs and are asked to adhere to the following guidelines in order to effectively and accurately triage and resolve issues.

* Confirm that the targeted HPCC Systems Cluster version is supported.
    * Rowservice clients, using file reading / writing support see: ([Redbook entry on Rowservice Versions](https://hpccsystems.atlassian.net/wiki/spaces/hpcc/pages/173867031/HPCC+Systems+9.10.x+Releases#Rowservice-issue))
* Confirm the issue is indeed a bug before reaching out to the developers or opening a bug ticket.
    * Test connectivity from source environment to target HPCC Platform
    * Test functionality directly on ECLWatch to ensure it is not a server/data/configuration issue
    * Please review the ([HPCC Java Projects common issues](https://nam11.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fhpcc-systems%2Fhpcc4j%2Fwiki%2FCommon-Issues-and-Solutions&data=05%7C01%7CRodrigo.Pastrana%40lexisnexisrisk.com%7C935fd37647b14ee1528808db24cd6a03%7C9274ee3f94254109a27f9fb15c10675d%7C0%7C0%7C638144236889731197%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=jE8VEqxjMffMa2DaqgFVqPdlMqhU%2FwfaJNVsEUEY5pc%3D&reserved=0)) wiki entry
    * Review existing (open/closed) Jiras to avoid duplicates and to find accepted solutions
* Confirm the issue is directly related to HPCC logic
    * Reproduce issue with as little 3rd party logic as possible
    * WsClient users can use the ([WsClient ConnectionTestester utility](https://raw.githubusercontent.com/hpcc-systems/hpcc4j/refs/heads/candidate-9.8.x/wsclient/src/main/java/org/hpccsystems/ws/client/utils/ConnectionTester.java))
        * Sample CLI usage: `javaw.exe  -cp wsclient-9.8.93-0-SNAPSHOT-jar-with-dependencies.jar org.hpccsystems.ws.client.utils.ConnectionTester -configFile "C:\GIT\HPCC4J\wsclient\src\main\resources\conntest.config"`
        * Sample config file: `{`
    `"eclWatchHostName": "localhost"`
    `"eclWatchPort": 8010`
    `"eclWatchProtocol": "http`
    `"eclWatchUser": "myuser"`
    `"eclWatchPass": ""`
    `"connIntervalSecs": 3600`
    `"verbose": true   `
`}`
    * DFSClient users can use the ([DfsClient FileUtility](https://github.com/hpcc-systems/hpcc4j/blob/master/dfsclient/src/main/java/org/hpccsystems/dfs/client/FileUtility.java)) to reproduce file stream issues.
        * Sample usage: ([FileUtility JUnit tests](https://github.com/hpcc-systems/hpcc4j/blob/76c68b7665cdf0c8be3119295d78e63e5e76d44c/dfsclient/src/test/java/org/hpccsystems/dfs/client/FileUtilityTest.java))
    * DFSClient users encountering read failures on specific file parts can use the FileUtility to test reading of specific file parts.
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
        * For file stream issues, DAFILESRV logs should also be included (might need to request from ops team)
