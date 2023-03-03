# Using HPCC4j with a Local Kubernetes Cluster

The following guide is based on the HPCC Helm documentation that can found here:
https://github.com/hpcc-systems/HPCC-Platform/tree/master/helm/examples/certmanager

## Certificate Manager Setup
--------------------------------------------------------------------------------------------------------
During installation the HPCC Systems helm charts utilizes a cetificate manager to generate certificates for the cluster. These certificates are required to create secure connections to the cluster and must be configured in order to utilize HPCC4j. The following steps will setup a local certificate manager within kubernetes:

**Install JetStack Cert Manager**
```bash
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager --version v1.1.0
```

**Add Root Certificate Authority**
Create a certificate request similar to the following example:
```
 [req]
 default_bits           = 2048
 default_keyfile        = ca.key
 distinguished_name     = dn
 prompt                 = no
 x509_extensions        = x509_ca

 [dn]
 C                      = YOUR_COUNTRY
 ST                     = YOUR_STATE
 L                      = YOUR_CITY
 O                      = YOUR_ORGANIZATION
 OU                     = YOUR_ORGANIZATION_UNIT
 CN                     = Internal Cluster CA
 emailAddress           = YOUR_SUPPORT_EMAIL

 [x509_ca]
 basicConstraints=CA:true,pathlen:1
```

Create the root certificate via OpenSSL and added it to a Kubernetes secret.
```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout ca.key -sha256 -days 1825 -out ca.crt -config ca-req.cfg
kubectl create secret tls hpcc-local-issuer-key-pair --cert=ca.crt --key=ca.key
```

## Configuring HPCC Systems Certificates
--------------------------------------------------------------------------------------------------------
Now that we have created a certificate authority we need to configure HPCC to utilize the certificate manager / root certficate and enable the rowservice. We can change this configuration by creating and applying a values.yaml file to override the default settings within the HPCC helm charts.

**values.yaml:**
```yaml
certificates:
  enabled: true
dafilesrv:
  - name: rowservice
    disabled: false
    application: stream
    service:
      servicePort: 7600
      visibility: global
```

**Applying Helm Configuration Changes**

Installing an HPCC cluster with configuration changes:
```bash
helm install myhpcc hpcc/ --set global.image.version=latest -f values.yaml
```

These configuration changes can also be made after the HPCC cluster has been installed via helm upgrade:
```bash
helm upgrade -f values.yaml myhpcc hpcc/hpcc
```

## Trusting Generated Certificates
--------------------------------------------------------------------------------------------------------
The certificates that were created during the previous steps come from an unknown certficiate authority (The local certificate authority we created), and are therefore not trusted by default. Since the certficates aren't trusted any attempt to connect to the cluster will fail with an error message indicating that the certificates aren't trusted and/or that building the PKIX path failed.

**Example error message:**
```
ERROR RowServiceOutputStream Exception occured while attempting to connect to row service (localhost:7600):
  PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException:
    unable to find valid certification path to requested target

java.lang.Exception: Exception occured while attempting to connect to row service (localhost:7600):
  PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException:
    unable to find valid certification path to requested target
```

**Adding Certficates to the Java Trust Store**
We can fix this issue by adding the certificates to the local trust store; Either the root certificate or the individual service certificates can be added to the trust store.

**Trusting Root Certificate**
```
sudo keytool -import -trustcacerts -cacerts -storepass changeit -noprompt -alias hpcc-local-issuer -file ca.crt
```

**Trusting Service Certificates**

In order to trust the individual service certificates we will first need to extract them from their kubernetes secrets:
```bash
kubectl get secret eclwatch-public-eclwatch-tls -o 'go-template={{ index .data "tls.crt" }}' | base64 -d > eclwatch-public-eclwatch-tls.crt
kubectl get secret dafilesrv-public-rowservice-tls -o 'go-template={{ index .data "tls.crt" }}' | base64 -d > dafilesrv-public-rowservice-tls.crt
```

Adding the extracted service certificates to our local trust store:
```bash
sudo keytool -import -trustcacerts -cacerts -storepass changeit -noprompt -alias eclwatch-public-eclwatch-tls -file eclwatch-public-eclwatch-tls.crt
sudo keytool -import -trustcacerts -cacerts -storepass changeit -noprompt -alias dafilesrv-public-rowservice-tls -file dafilesrv-public-rowservice-tls.crt
```

## Resolving Certificate Domain Name
--------------------------------------------------------------------------------------------------------
Certificates are attached to a particular domain name when created; by default the HPCC Helm charts will generate the certificates using the **eclwatch.default** domain name. However, your domain name server will not know that the eclwatch.default domain should point to your local IP address; So we will need to add an entry to your local host file so that eclwatch.default resolves correctly.

```bash
sudo -- sh -c -e "echo '127.0.0.1 eclwatch.default' >> /etc/hosts";
```

## Testing
--------------------------------------------------------------------------------------------------------
Your local cluster should now be available at https://eclwatch.default:8010, however you will still likely need to tell your browser to trust the SSL certificates because the above steps only created trust for Java applications.

The file utility within DFSClient can be used to test the certificate configuration; If you encounter a PKIX error when running the file utility command then you need to revisit the above steps.

```bash
java -cp dfsclient-jar-with-dependencies.jar org.hpccsystems.dfs.client.FileUtility -read existing::hpcc::file_to_read -url https://eclwatch.default:8010
```