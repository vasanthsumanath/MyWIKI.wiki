1) Create Sub directory ssl.

`mkdir ssl; cd ssl`

2) Create our Certificate Authority by using openssl command

`openssl req -new -newkey rsa:4096 -days 365 -x509 -subj "/CN=Kafka-Security-CA:" -keyout ca-key -out ca-cert -nodes`

ca-key will hold the private key and ca-cert will hold the public key.

3) Creating KeyStore at the server side
`export SRVPASS=serversecret`
`keytool -genkey -keystore kafka.server.keystore.jks -validity 365 -storepass $SRVPASS -keypass $SRVPASS -dname "CN=ec2-52-77-68-20.ap-southeast-1.compute.amazonaws.com" -storetype pkcs12`

4) How to list the keystore

`keytool -list -v -keystore kafka.server.keystore.jks`

5) Digitally signing the certificate with CA, is a 2 step process

Create the public key certificate

`keytool -keystore kafka.server.keystore.jks -certreq -file cert-file -storepass $SRVPASS -keypass $SRVPASS`

Now digitally sign the cert-file with the CA.

`openssl x509 -req -CA ca-cert -CAkey ca-key -in cert-file -out cert-signed -days 365 -CAcreateserial -passin pass:$SRVPASS`

6) To view the signed certificate in verbose mode

`keytool -printcert -v -file cert-signed`

