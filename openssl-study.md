```
  138  openssl version
  139  cat /etc/issue
  140  git clone https://github.com/openssl/openssl.git
  147  man ciphers
  148  openssl enc base64
  153  vim mk-ca-bundle.pl
  154  chmod +x mk-ca-bundle.pl 
  155  ./mk-ca-bundle.pl 
  157  vim certdata.txt 
  159  openssl genrsa -aes128 -out fd.key 2048
  160  cat fd.key 
  161  openssl rsa -text -in fd.key 
  162  openssl rsa -in fd.key -pubout -out fd-public.key
  163  vim fd-public.key 
  164  openssl rsa -in fd.key -out fd-public.key2
  165  vim fd-public.key2 
  166  diff fd-public.key fd-public.key2 
  168  rm fd-public.key2 
  169  openssl dsaparam -genkey 2048
  170  openssl dsaparam -genkey 2048|openssl dsa -out dsa.key -aes128
  171  vim dsa.key 
  172  openssl ecparam -genkey -name secp256r1
  175  openssl ecparam -genkey -name secp256r1 | openssl ec -out ec.key -aes128
  176  vim ec.key 
  177  openssl version
  178  openssl req -new -key fd.key -out fd.csr
  179  openssl text -in fd.csr -noout
  180  openssl req -text -in fd.csr -noout
  182  vim ww.feistyduck.com.txt
  183  openssl x509 -req -days 365 -in fd.csr -signkey fd.key -out fd.crt
  184  vim fd.crt 
  185  mkdir tt
  186  openssl req -new -x509 -days 365 -key fd.key -out tt/fd.crt2
  187  openssl req -new -x509 -days 365 -key fd.key -out tt/fd.crt2 -subj "/C=CN/ST=BJ/L=BJ/O=CHANJET/OU=RD/CN=ROCK/emailAddress=rock@chanjet.com"
  188  diff fd.crt tt/fd.crt2 
  189  vim fd.ext
  190  openssl  x509 -req -days 365 -in fd.csr -signkey fd.key -out fd.ext.crt -extfile fd.ext 
  191  vim fd.ext.crt 
  192  openssl x509 -text -in fd.ext.crt -noout
  193  openssl x509 -text -in fd.crt -noout
  194  openssl x509 -text -in fd.ext.crt -noout
  196  openssl x509 -text -in ca-bundle.crt -noout
  201  openssl x509 -in /etc/ssl/certs/ca-certificates.crt -text -noout
  202  openssl x509 -text -in ca-bundle.crt -noout
  217  touch fd-chain.crt
  218  openssl pkcs12 -export -name "My Certificate" -out fd.pl2 -inkey fd.key -in fd.crt -certfile fd-chain.crt
  219  openssl pkcs12 -export -name "My Certificate" -out fd.pl2 -inkey fd.key -in fd.crt -certfile fd,ext.crt
  222  openssl ciphers
  229  openssl ciphers -v 'ALL'
  230  openssl ciphers -v 'ALL:COMPLEMENTOFALL'
  233  curl --sslv3 https://zmap.io/
  234  curl --sslv3 https://www.baidu.com/
  235  git clone https://github.com/drwetter/testssl.sh --depth 1
  236  openssl s_client -connect www.baidu.com:443 -ssl3
  237  openssl s_client -connect www.baidu.com:443 
  239  curl  https://www.baidu.com/
  247  openssl ciphers -ssl3
  248  apt-get install openssl
  249  openssl speed r4 aes rsa ecdh
  253  openssl speed rc4 aes rsa  sha
  274  vim root-ca.conf 
  278  mkdir root-ca
  279  cd root-ca
  280  mkdir certs db private
  281  chmod 700 private/
  282  touch db/index
  283  openssl rand -hex 16
  286  openssl rand -hex 16 > db/serial
  289  mv ../root-ca.conf .
  290  openssl req -new -config root-ca.conf -out root-ca.csr -keyout private/root-ca.key
  292  vim private/root-ca.key 
  293  openssl req -new -config root-ca.conf -out root-ca.csr -keyout private/root-ca.key
  294  vim private/root-ca.key 
  295  openssl ca -selfsign -config root-ca.conf -out root-ca.crt -extentions ca_ext
  299  openssl ca -selfsign -config root-ca.conf -in root-ca.csr  -out root-ca.crt -extensions ca_ext
  300  vim db/index
  301  vim db/serial
  304  openssl ca -gencrl -config root-ca.conf -out root-ca.crl
  305  echo 1001 > db/crlnumber
  306  openssl ca -gencrl -config root-ca.conf -out root-ca.crl
  307  vim root-ca.crl
  311  openssl ca -config root-ca.conf -in sub-ca.csr -out sub-ca.crt -extensions sub_ca_ext
  312  vim certs/2A69DAA0A65471E3BA75E593CF6DE003.pem 
  313  openssl req -new -newkey rsa:2048 -subj "/C=GB/O=Example/CN=OCSP Root Responder" -out root-ocsp.csr
  319  vim db/crlnumber.old 
  320  vim db/crlnumber
  321  vim db/serial
  322  mv ../sub-ca.conf .
  323  openssl req -config sub-ca.conf out sub-ca.csr -keyout private/sub-ca.key
  324  openssl req -new -config sub-ca.conf out sub-ca.csr -keyout private/sub-ca.key
  325  openssl req -new -config sub-ca.conf -out sub-ca.csr -keyout private/sub-ca.key
  326  openssl ca -config root-ca.conf -in sub-ca.csr -out sub-ca.crt -extensions sub_ca_ext
  334  openssl s_client -connect  www.baidu.com:443
  338  openssl s_client -connect  www.baidu.com:443  -CAfile /etc/ssl/certs/ca-certificates.crt 
  341  openssl s_client -connect  jira.rd.chanjet.com
  344  openssl s_client -connect  jira.rd.chanjet.com:443
  345  openssl s_client -connect  aliyun.com:443
  346  openssl s_client -connect  www.feistyduck.com:443
  348  openssl s_client -connect  www.feistyduck.com:443
  349  openssl s_client -connect  www.feistyduck.com:443 -no_ssl2
  350  echo | openssl s_client -connect  www.feistyduck.com:443 2>&1 |sed --quiet '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p'
  351  echo | openssl s_client -connect  www.feistyduck.com:443 2>&1 |sed --quiet '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > www.feistyduct.com.crt
  352  vim www.feistyduct.com.crt 
  353  openssl s_client -connect  www.feistyduck.com:443 -tls1_2
  354  openssl s_client -connect  www.feistyduck.com:443 -CAfile /etc/ssl/certs/ca-certificates.crt 
  355  openssl s_client -connect  www.feistyduck.com:443 -tls1_2 -CAfile /etc/ssl/certs/ca-certificates.crt
  356  echo | openssl s_client -connect  www.feistyduck.com:443 -reconnect -no_ssl2 2>/dev/null |grep 'New\|Reuse'
  357  openssl s_client -connect  www.feistyduck.com:443 -showcerts
  358  vim fd.crt
  359  openssl x509 -in fd.crt -noout -text
  361  openssl x509 -in fd.crt -noout -ocsp_uri
```


```

#!/bin/bash

# From https://github.com/thojansen/client-certificates/blob/master/ssl/setup.sh
# create rootCA certificate
openssl genrsa -out rootCA.key 2048
openssl req -x509 -new -nodes -key rootCA.key -days 1024 -out rootCA.crt -subj "/C=DE/ST=Germany/L=Walldorf/O=SAP SE/OU=Tools/CN=rootCA"

# create server key and certificate
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr -subj "/C=DE/ST=Germany/L=Walldorf/O=SAP SE/OU=Tools/CN=localhost"
openssl x509 -req -in server.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial -out server.crt -days 500

# create client key and certificate
openssl genrsa -out client.key 2048
openssl req -new -key client.key -out client.csr -subj "/C=DE/ST=Germany/L=Walldorf/O=SAP SE/OU=Tools/CN=client"
openssl x509 -req -in client.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial -out client.crt -days 500

# generate client.p12 file which can be easily imported to OS.
openssl pkcs12 -export -inkey client.key -in client.crt -name client -out client.p12

# generate a non-encrypt pem file with key and crt files, from p12 files
#openssl pkcs12 -in client.p12 -out client.pem -nodes -clcerts
```


```
#http://docs.alfresco.com/community5.0/tasks/setup-ca-modauthcas.html
#Set up Certificate Authority and issue Server and Client Certificates
#The topic describes the instructions on how to set up a Certificate Authority (CA) and issue Server and Client Certificates on machine 1.
#Open the /etc/pki/tls/openssl.cnf file in a text editor. Edit the [req_distinguished_name]
# section so that it has defaults appropriate for your organization. For example:
countryName_default = GB
stateOrProvinceName_default = Berkshire
localityName_default = Maidenhead
0.organizationName_default = Alfresco Software Inc. 

#Create the self-signed certificate for Alfresco CA. Use the exact paths listed here, as they are already referenced in openssl.cnf. For CA certificate, use any name that best describes your CA, for example Alfresco Demo.
mkdir /etc/pki/CA/{certs,crl,newcerts,private}
touch /etc/pki/CA/index.txt
echo 01 > /etc/pki/CA/serial
cd /etc/pki/CA/
umask 077
openssl genrsa -out private/cakey.pem -des3 2048
openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem -subj '/CN=Alfresco Demo'

#The following certificates are issued by CA:
/etc/pki/CA/private/cakey.pem - CA key
/etc/pki/CA/cacert.pem - CA certificate

#Ensure that certificates issued by Alfresco CA are trusted by the Apache HTTP server. We need to create a symbolic link to the certificate using a computed hash to add it to the chain of trust.cp cacert.pem /etc/pki/tls/certs/
cd /etc/pki/tls/certs/
ln -s cacert.pem `openssl x509 -hash -noout -in cacert.pem`.0

#Replace the HTTP server's test certificate with the certificate issued by Alfresco CA. The advantages of it being issued by the same CA are that fewer certificates need to be added to Alfresco Share's #truststore later. When prompted for a certificate subject (CN), you must specify the external DNS name of machine 1. The use of -nodes
# option avoids the need to enter the key password every time Apache is started.
cd /etc/pki/tls/certs
openssl req -nodes -new -out localhost.csr -keyout ../private/localhost.key
openssl x509 -req -days 365 -in localhost.csr -CA /etc/pki/CA/cacert.pem -CAkey /etc/pki/CA/private/cakey.pem -set_serial 01 -out localhost.crt
rm localhost.csr

#Create Client Certificates that will be used in Alfresco Share to access repository. The Client Certificate securely identifies the Alfresco Share application to the Alfresco repository. You need to #protect the private key with a password. Also, export the key and its certificate chain to a password protected PKCS12 keystore alfresco-system.p12
# in the Tomcat classspath so that it can be used by the Share application. Use the same password for both the key and the keystore. For the subject name, use alfresco-system.
openssl genrsa -des3 -out ../private/alfresco-system.key 1024
openssl req -new -key ../private/alfresco-system.key -out alfresco-system.csr -subj '/CN=alfresco-system'

#Sign the client certificate with our CA certificate:
openssl x509 -req -days 365 -in alfresco-system.csr -CA /etc/pki/CA/cacert.pem -CAkey/etc/pki/CA/private/cakey.pem -set_serial 02 -out alfresco-system.crt  

#Package the client private and public keys in a P12:
openssl pkcs12 -export -out alfresco-system.p12 -in alfresco-system.crt -inkey ../private/alfresco-system.key -certfile /etc/pki/CA/cacert.pem    

#Finally, copy alfresco-system.p12 to machine 2, the Alfresco server, into the /opt/alfresco/tomcat/shared/classes/alfresco/web-extension/ folder.
```

```
# export k8s apiserver key:  
openssl pkcs12 -export -clcerts -inkey /etc/kubernetes/pki/apiserver-kubelet-client.key -in /etc/kubernetes/pki/apiserver-kubelet-client.crt  -out apiserver-kubelet-client.p12 -name "apiserver-kubelet-client"
openssl pkcs12 -export -clcerts -inkey /etc/kubernetes/pki/dashboard/dashboard.key  -in /etc/kubernetes/pki/dashboard/dashboard.crt  -out dashboard.p12 -name "dashboard"

```



***

* https://linux.cn/article-8856-1.html
* http://www.cnblogs.com/yjmyzz/p/openssl-tutorial.html
* http://www.moserware.com/2009/06/first-few-milliseconds-of-https.html
* http://www.tldp.org/HOWTO/SSL-Certificates-HOWTO/x64.html
* http://xstarcd.github.io/wiki/sysadmin/openssl_genrsa_req_sign.html
* http://www.ruanyifeng.com/blog/2013/06/rsa_algorithm_part_one.html
* http://www.ruanyifeng.com/blog/2013/07/rsa_algorithm_part_two.html
*  https://mritd.me/2016/07/02/%E4%BA%92%E8%81%94%E7%BD%91%E5%8A%A0%E5%AF%86%E5%8F%8AOpenSSL%E4%BB%8B%E7%BB%8D%E5%92%8C%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8/