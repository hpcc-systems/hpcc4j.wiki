HPCC4J users should review this list of common _issues and solutions_ before engaging the development team.
If a specific issue isn't addressed in this list, feel free to report issues for the development team via [our Jira system](https://track.hpccsystems.com/browse/JAPI-457?filter=21701&jql=status%20not%20in%20(closed%2C%20Resolved)%20AND%20project%20%3D%20JAPI) (Make sure to specify the project name: "JAPI" when creating new Jira issue).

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
  <summary><b>Next Q/A</b></summary>

* Answer 1
* Answer 2
</details>
