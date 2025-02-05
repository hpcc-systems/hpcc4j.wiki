Generate signing keys if it doesn't already exist: /home/hpcc/certificate/[key.pem, public.key.pem]

sudo /opt/HPCCSystems/etc/init.d/setupPKI

Add Keys configuration section to HPCC environment.xml

Add the following under the root Environment node to /etc/HPCCSystems/environment.xml

<Keys>

   <ClusterGroup keyPairName="mythor" name="thorcluster_1"/>

   <ClusterGroup keyPairName="mythor" name="thorcluster_2"/>

   <KeyPair name="mythor" privateKey="/home/hpcc/certificate/key.pem" publicKey="/home/hpcc/certificate/public.key.pem"/>

</Keys>

In the above a ClusterGroup node must be added to the Keys section for each Thor cluster group in your HPCC Cluster

Sync HPCC environment.xml and signing keys across the cluster