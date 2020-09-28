1) Create Sub directory ssl.

`mkdir ssl; cd ssl`

2) Create our Certificate Authority by using openssl command

`openssl req -new -newkey rsa:4096 -days 365 -x509 -subj "/CN=Kafka-Security-CA:" -keyout ca-key -out ca-cert -nodes`

ca-key will hold the private key and ca-cert will hold the public key.

`export SRVPASS=serversecret`