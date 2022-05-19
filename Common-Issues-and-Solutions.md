HPCC4J users should review this list of common _issues and solutions_ before engaging the development team.
If a specific issue isn't addressed in this list, feel free to report issues for the development team via [our Jira system](https://track.hpccsystems.com/browse/JAPI-457?jql=project%20%3D%20JAPI%20AND%20status%20in%20(Open%2C%20%22In%20Progress%22%2C%20Reopened%2C%20%22Merge%20Pending%22%2C%20New%2C%20Active%2C%20%22In%20Review%22%2C%20Discussing%2C%20%22Awaiting%20Information%22%2C%20Accepted%2C%20Scheduled%2C%20Unresourced%2C%20Investigating%2C%20%22Next%22)) (Make sure to specify the project name: "JAPI" when creating new Jira issue).

<details>
  <summary><b>DFSClient read fails: "Read failure for X copy locations"...</b></summary>

### DFSClient read fails: "Read failure for X copy locations"... "createRemoteActivity: unathorized"
* DFSClient actions are reliant on properly configured "ClusterGroup" Keys on the target HPCC Systems cluster.
* User should contact the HPCC cluster admin and ensure the Keys section is correctly configured
* Sample Keys configuration element: 
```
<Keys>
    <ClusterGroup keyPairName="mythor" name="mythor"/>
    <ClusterGroup keyPairName="mythor" name="myroxie"/>
    <ClusterGroup keyPairName="mythor" name="hthor__myeclagent"/>```
    <KeyPair name="mythor" privateKey="/home/hpcc/certificate/key.pem" publicKey="/home/hpcc/certificate/public.key.pem"/>
</Keys>
```
* Common issues include: Invalid keypairs, inconsistent keypairs across all nodes, invalid keypair paths, no keypair associated with target ClusterGroup

</details>
<details>
  <summary><b>Create access denied for scope</b></summary>

### 'Create access denied for scope' error received from ESP
* This situation usually arises when the caller does not have appropriate file scope access
* Contact the administrator responsible for the target HPCC cluster
* It is possible file permissions are not shared across environments. See conversation in below Jira: https://track.hpccsystems.com/browse/JAPI-456
</details>
<details>
  <summary><b>Next Q/A</b></summary>

* Answer 1
* Answer 2
</details>
