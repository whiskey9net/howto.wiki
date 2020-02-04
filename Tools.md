#### iperf
```
apt-get install iperf

iperf -s                         # on server
iperf -c 10.100.0.4 -i1 -t 10    # on client
```
***
#### OpenVPN
```
### Generate new certs

--- server ----

cp vars.example vars

nano vars
. . .
set_var EASYRSA_REQ_COUNTRY    "US"
set_var EASYRSA_REQ_PROVINCE   "NewYork"
set_var EASYRSA_REQ_CITY       "New York City"
set_var EASYRSA_REQ_ORG        "DigitalOcean"
set_var EASYRSA_REQ_EMAIL      "admin@example.com"
set_var EASYRSA_REQ_OU         "Community"
. . .

./easyrsa init-pki
./easyrsa build-ca nopass

./easyrsa gen-req server nopass
./easyrsa sign-req server server

./easyrsa gen-dh
openvpn --genkey --secret ta.key

--- client ----

./easyrsa gen-req client1 nopass
./easyrsa sign-req client client1
```