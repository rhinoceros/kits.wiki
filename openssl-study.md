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