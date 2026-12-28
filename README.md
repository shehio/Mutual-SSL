# Mutual-SSL
## Motivation: 
* Why do we need ssl/tls?  
Integrity, and confidentiality. In other words: What being said isn’t tampered (by a man in the middle) with, and to ensure that a party is really who he is claiming to be. 
 
* What’s the difference between ssl/tls and https?  
SSL(secure socket layer) or TLS (transport layer security) run on top of a reliable transport, in practice TCP, and sit below the application protocol. The name is misleading: TLS is not itself the transport layer, it layers over it, which is why it can wrap http or any other compatible protocol without those protocols knowing. https is http + ssl/tls. 
 
* What’s the difference between ssl and tls?  
TLS is the successor of SSL. 
 
* What’s the difference between one-way ssl and two-way (mutual) ssl?   
In one way ssl, only the authentication of the server is being verified, while in mutual ssl the authenticity of the two parties are. 
 
* What’s the difference between keystore and trust store?  
The key store saves your private keys, while the trust store saves the certificates from parties you trust. 
 
* What’s the difference between a public key, and a certificate?  
A certificate contains a public key. The certificate, in addition to the public key, contains additional information, such as issuer, what it's supposed to be used for, and any other type of metadata. Typically a certificate is itself signed with a private key that verifies its authenticity.

## Notes: 
By default, a key pair is generated and (encrypted by a passphrase), and then the public key is extracted from that file by the -pubout option for openssl.

## Assumptions: 
I am using a mac, having openssl installed.

### Setting up our keys:
Let’s work in an empty directory (say: ~/ssl_keys)  

* Create a self-signed certificate authority (a private key pair):
 
``` 
openssl req -newkey rsa:2048 -sha256 -nodes -keyform PEM -keyout CA.key -x509 -days 365 -outform PEM -out CA.crt 
```

Note: ``` -nodes ``` leaves CA.key unencrypted on disk. That is fine for a throwaway lab CA like this one, and it is why every command below can run without a passphrase prompt. Do not do it for a CA you actually rely on: drop ``` -nodes ``` there and the key is encrypted with a passphrase you are asked for at signing time.  

### options meaning:

* *req* : certificate generating command in openssl.  
* *nodes* : if this option is specified then if a private key is created it will not be encrypted.  
* *keyform* : the format of an **input** key passed with ``` -key ```. It has no effect here, because ``` -newkey ``` generates the key rather than reading one — pass ``` -keyform DER ``` to the command above and it still exits 0 and still writes a PEM key. Output format is controlled by ``` -outform ```.  
* *x509* : this option outputs a self signed certificate instead of a certificate request. This is typically used to generate a test certificate or a self signed root CA.  It has properties like:   **days** until expiration or **outform** either PEM or DER.  
* *sha256* : sign with SHA-256. Older openssl versions defaulted to SHA-1, which browsers no longer accept.  

```
Generating a 2048 bit RSA private key 
..........................................+++ 
.....................+++ 
writing new private key to 'CA.key' 
```  

``` 
You are about to be asked to enter information that will be incorporated 
into your certificate request. 
What you are about to enter is what is called a Distinguished Name or a DN. 
There are quite a few fields but you can leave some blank 
For some fields there will be a default value, 
If you enter '.', the field will be left blank. 
 
Country Name (2 letter code) [AU]:US 
State or Province Name (full name) [Some-State]:New York 
Locality Name (eg, city) []:New York 
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Evil 
Organizational Unit Name (eg, section) []: 
Common Name (e.g. server FQDN or YOUR name) []:shehio 
Email Address []:shehabyasser@gmail.com 
```  

* Generate a server key pair  

``` 
openssl genrsa -out server.key 2048 
```  

* Generate a request file (to be signed by the CA):  (I omitted the previous prompt repeating here.)  

``` 
openssl req -new -key server.key -out server.req 
```  

Note: modern browsers ignore the Common Name and require a subjectAltName extension matching the host. A request only *asks* for extensions; ``` openssl x509 -req ``` does not carry them into the certificate it signs. The subjectAltName has to be supplied again at signing time, which is what the extension file in the next step is for.  

* See what we’ve got now:  

``` 
ls  
CA.crt  CA.key  server.key  server.req 
```  

* Write down the extensions the signed certificate has to carry. Without this file the certificate comes out with no subjectAltName and no basicConstraints, and modern clients reject it:  

``` 
cat > server.ext <<'EOF'
basicConstraints = CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = DNS:your.host.name
EOF
```  

* Actually sign the server key by the CA (``` -extfile ``` is what puts the extensions above into the certificate):  

```
openssl x509 -req -sha256 -extfile server.ext -in server.req -CA CA.crt -CAkey CA.key -set_serial 0x3E8 -days 365 -outform PEM -out server.crt 
```  

Note: OpenSSL 3.x also has ``` -copy_extensions=copy ```, which copies the extensions out of the request instead. It is shorter, but LibreSSL — the ``` openssl ``` that ships with macOS — does not have the flag, and copying whatever the request asked for lets a request grant itself extensions the CA never intended (``` basicConstraints = CA:TRUE ``` among them). ``` -extfile ``` works on both and keeps the CA deciding what it issues.  

* Check that the extensions really made it in:  

``` 
openssl x509 -in server.crt -noout -text 
```  

* See what we’ve got now:  

``` 
ls
CA.crt  CA.key  server.crt  server.ext  server.key  server.req  
```  

* Do the same for the client as for the server, create the key:  

``` 
openssl genrsa -out client.key 2048 
```  

* Create the request file:  

``` 
openssl req -new -key client.key -out client.req 
```

* Write the client’s extension file. Same idea as the server’s, with ``` clientAuth ``` instead of ``` serverAuth ``` and no subjectAltName, since a client certificate is not matched against a hostname:  

``` 
cat > client.ext <<'EOF'
basicConstraints = CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
EOF
```  

* And sign the client request by the CA (note the different serial number, two certificates issued by the same CA must not share one):  

``` 
openssl x509 -req -sha256 -extfile client.ext -in client.req -CA CA.crt -CAkey CA.key -set_serial 0x3E9 -days 365 -outform PEM -out client.crt 
```

* See what we’ve got:  

``` 
ls 
CA.crt  CA.key  client.crt  client.ext  client.key  client.req  server.crt  server.ext  server.key  server.req 
```  

* Generate the p12 (or pkcs12) file (compact file containing the private key, the client certificate, and the CA certificate): 

``` 
openssl pkcs12 -export -inkey client.key -in client.crt -certfile CA.crt -out client.p12 
Enter Export Password: 
Verifying - Enter Export Password:
```  

Note: the export password is the only thing protecting the client's private key in this file, and the defaults are weak. On the macOS system LibreSSL 3.3.6 this guide assumes, the command above produces ``` pbeWithSHA1And40BitRC2-CBC ``` for the certificate bag and ``` pbeWithSHA1And3-KeyTripleDES-CBC ``` for the key, both at 2048 iterations. 40-bit RC2 is not meaningful protection.

Ask for something better explicitly. ``` -keypbe ``` and ``` -certpbe ``` are honoured by both toolchains:

``` 
openssl pkcs12 -export -inkey client.key -in client.crt -certfile CA.crt -out client.p12 \
  -keypbe AES-256-CBC -certpbe AES-256-CBC -macalg sha256 
```  

Note: use this file with Java or on Linux. The macOS keychain, and so chrome on a mac, can't read it (tested on macOS 26.7): the import fails with a MAC or wrong password error although the password is right. For the browser import further down on a mac, use the file from the plain command above, with a strong password.  

Two LibreSSL-specific traps. ``` -iter ``` is not supported at all — add it and the command exits ``` unknown option ``` and writes no file, so raise the iteration count only under an OpenSSL 3.x binary (``` $(brew --prefix openssl@3)/bin/openssl ... -iter 100000 ```). And ``` -aes256 ``` is *accepted and silently ignored* — it looks like it hardened the file and it did nothing. OpenSSL at least warns (``` output encryption option -aes256 ignored with -export ```).

The second trap matters more, because it makes a correctly hardened file look like a failure: LibreSSL's own ``` -info ``` cannot name PBES2 algorithms, and prints the bag type where the algorithm should be.

``` 
openssl pkcs12 -in client.p12 -info -nokeys           # LibreSSL — tells you nothing 
PKCS7 Encrypted data: Certificate bag 
Shrouded Keybag: Bag Attributes 
```  

Verify with OpenSSL 3.x instead. It reads the same file and names what LibreSSL actually wrote:

``` 
$(brew --prefix openssl@3)/bin/openssl pkcs12 -in client.p12 -info -nokeys 
MAC: sha256, Iteration 2048 
PKCS7 Encrypted data: PBES2, PBKDF2, AES-256-CBC, Iteration 2048, PRF hmacWithSHA1 
Shrouded Keybag: PBES2, PBKDF2, AES-256-CBC, Iteration 2048, PRF hmacWithSHA1 
```  

* See what we’ve got:  

``` 
ls 
CA.crt  CA.key  client.crt  client.ext  client.key  client.p12  client.req  server.crt  server.ext  server.key  server.req 
```  

## Spinning up an EC2 instance: 

* launch a free tier EC2 instance on AWS, choose ubuntu as the OS, and open at least ports: 22 for ssh, 80 for http, 443 for https from anywhere.  
* Don’t forget to tag your instance, for easier recognition.  
* Create a key pair or choose an existing key.  
* Log in (to user ubuntu and by the key you have/downloaded).  


```
ssh -i key.pem ubuntu@public_ip 
```
  
## Install and configure Apache2: 
* After logging in, elevate your privileges:  
``` 
sudo su 
```  
* Update your local repos  
``` 
apt-get update 
```  
* Install apache2 package for apache server on Ubuntu:  
```  
apt-get install -y apache2 
```  
* Now you can access your public ip from the browser and it will load apache’s default web page.  

## Configuring Apache for https (ssl):  

* Change the directory to apache’s home  
```
cd /etc/apache2/  
```  
* Create a symbolic link for the https virtual host (remember to use the absolute path, and not relative path or it will fail later on):  
``` 
ln -s /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-enabled/default-ssl.conf
```  
* And linking ssl modules as well   
``` 
ln -s /etc/apache2/mods-available/socache_shmcb.load /etc/apache2/mods-enabled/socache_shmcb.load 
ln -s /etc/apache2/mods-available/ssl.conf /etc/apache2/mods-enabled/ssl.conf 
ln -s /etc/apache2/mods-available/ssl.load /etc/apache2/mods-enabled/ssl.load 
```  
* Restart apache:  
``` 
service apache2 restart 
```  
Now you can access your public ip from the browser by HTTPS (though you’ll have the insecure page) and it will load apache’s default web page.   

## A moment here: 
We enabled apache to listen on port 443, by linking the default-ssl.conf file into the enabled sites. If we quickly go through it, we will find that it uses *ubuntu’s default self signed certificate* located in ``` /etc/ssl/certs ``` the default directory for certificates in ubuntu.  

``` 
SSLCertificateFile /etc/ssl/certs/ssl-cert-snakeoil.pem 
SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key 
```  
If you list the directory you’ll find a lot of certificates trusted by ubuntu by default, whilst if you list /etc/ssl/private you’ll only find the snakeoil key. Reasonably the directory, it only has one key, the dummy one generated by ubuntu for trivial testing (exactly what we are doing).  
If you foolishly deleted them, or you just want to get the unsafe screen again in your browser, you can regenerate them by executing the shell script:  
```
make-ssl-cert generate-default-snakeoil --force-overwrite  
```  

## Configuring Apache for mutual ssl: 
* Copy the server key pair (server.crt and server.key) and the CA **certificate** (CA.crt) to our ec2 instance.  
Note: We don’t need the requests any more, and CA.key does not go on this machine either. It is the root of trust for everything here — whoever holds it can issue a certificate that every client in this setup will trust — so it stays on the machine you sign from, which is not the box facing the internet. Apache never needs it: it proves its own identity with server.key, and it only needs CA.crt to verify the certificates clients present.  
I like to use the app cyberduck to transfer my keys around, otherwise use secure copy using your ec2 instance key.  
Note: I copied the keys into the home directory for ubuntu.  
 
* Change the keys, and the certs, for apache, by modifying these properties in ``` /etc/apache2/sites-enabled/default-ssl.conf ```. The server presents its own certificate and CA.crt is what the chain is built and verified against:  

``` 
SSLCertificateFile /home/ubuntu/server.crt 
SSLCertificateKeyFile /home/ubuntu/server.key 
SSLCACertificateFile /home/ubuntu/CA.crt 
```  

* And as always, restart the server:

```
service apache2 restart  
```  

We can trust the address from the web browser, if we add the CA.crt from the web browser (chrome may still refuse to trust it, e.g. if the certificate was signed with sha1 or lacks a matching subjectAltName: more on that in the reference)  

Then give it a visit from your browser, and shall be working again.  
 
### Enabling Mutual Authentication:  

*  Enable client authentication: 
``` 
SSLVerifyClient require 
SSLVerifyDepth  1 
SSLCACertificateFile /home/ubuntu/CA.crt 
```  
* And then restart the server  
```
service apache2 restart 
```  
This shan’t be reachable unless you import the p12 file to your browser, you can do so in chrome from settings and in your certificates, you can import client.p12 file. 

Note: on a mac, chrome imports the file into Keychain Access. If it refuses client.p12 with a wrong password or MAC error although the password is right, the file was made by OpenSSL 3.x, whose default encryption older macOS versions can't read. Create client.p12 again with ``` -legacy ``` added to the ``` openssl pkcs12 -export ``` command. Java 8 before update 301 needs the same.  
 
### How does this fit into Java?  
### One way ssl:   
 
Equivalently to trusting the CA certificate, in a web browser, we’ll have to add the CA certificate into the trust store:  
``` 
keytool -import -alias CA -file CA.crt -keystore truststore  
```  
### Mutual SSL: 
Equivalent to adding the p12 file to the certificates in the browser: import the cert to your keystore to be able to use it in java. 
```
keytool -importkeystore -destkeystore keystore.jks -srckeystore client.p12 -srcstoretype pkcs12 
```  

Two notes on that command. First, it is usually unnecessary: ``` client.p12 ``` is already a PKCS#12 keystore, and Java reads PKCS#12 directly — point your client at it with ``` -Djavax.net.ssl.keyStoreType=pkcs12 ``` and skip this step. Second, without ``` -deststoretype ``` the output type is whatever the JDK default is, which is not what the ``` .jks ``` name suggests: on the Java 8 this guide assumes you get a real JKS store, a proprietary format deprecated since JDK 9; on JDK 9+ you get a PKCS#12 store that is merely *named* ``` .jks ```. If you do want the conversion, say which one you mean:

``` 
keytool -importkeystore -destkeystore keystore.p12 -deststoretype pkcs12 -srckeystore client.p12 -srcstoretype pkcs12 
```  

If you are on a modern OpenSSL and an old JDK, that JDK may not read a PBES2/AES-256 ``` .p12 ``` at all; ``` -legacy ``` on the openssl side produces one it can.  
## Index: 
* In cryptography, X.509 is an important standard for a public key infrastructure (PKI) to manage digital certificates[1] and public-key encryption and a key part of the Transport Layer Security protocol used to secure web and email communication 
* A public key infrastructure (PKI) is a set of roles, policies, and procedures needed to create, manage, distribute, use, store, and revoke digital certificates[1] and manage public-key encryption. The purpose of a PKI is to facilitate the secure electronic transfer of information for a range of network activities such as e-commerce, internet banking and confidential email. 
* Difference between PEM and DER is that the first encodes in base64 (it's an encoding, not encryption), while the latter encodes in binary, the default format in openssl is PEM. 
* PKCS#12 or PFX format is a binary format for storing the server certificate, any intermediate certificates, and the private key into a single encryptable file.  
* The default trust store, for Java 8 on mac (JDK 9 and later dropped the ``` jre/ ``` segment — the path is ``` $JAVA_HOME/lib/security/cacerts ```): 

``` 
/Library/Java/JavaVirtualMachines/jdk1.8.0_74.jdk/Contents/Home/jre/lib/security/cacerts 
```   
note that:  
``` 
JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_74.jdk/Contents/Home
```  

## References: 
* [Certificates in ubuntu.](https://documentation.ubuntu.com/server/explanation/security/certificates/)  
* [How do I create a self-signed SSL certificate?](https://askubuntu.com/questions/49196/how-do-i-create-a-self-signed-ssl-certificate)  
* [Certificates and Public Keys.](https://learn.microsoft.com/en-us/windows/win32/seccrypto/certificates-and-public-keys)  
* [openssl Request.](https://docs.openssl.org/master/man1/openssl-req/)  
* [2 Way SSL with example.](https://prasenjitdas235.blogspot.com/2014/11/2-way-ssl-with-example.html?showComment=1471532549494#c769944397867855572)  
* [Importing the private-key/public-certificate pair in the Java KeyStore.](https://stackoverflow.com/questions/17695297/importing-the-private-key-public-certificate-pair-in-the-java-keystore)  
* [Why does Chrome on 1 computer say my certificate is invalid/insecure?](https://serverfault.com/questions/684736/why-does-chrome-on-1-computer-say-my-certificate-is-invalid-insecure)  

