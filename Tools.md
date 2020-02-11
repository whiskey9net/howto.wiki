#### MySQL
```
mysqld --initialize --user=mysql
...
SET PASSWORD = PASSWORD('your_new_password');
```

#### Docker
```
### Dokerfile example

FROM ubuntu:18.04

SHELL ["/bin/bash", "-c"]

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get upgrade -y && apt-get install -y \
  vim \
  iproute2 \
  dnsutils \
  curl \
  wget \
  && rm -rf /var/lib/apt/lists/* 
```
```
### Docker compose.yml example

version: '3'
services:
  mysql:
    image: mysql:8
    hostname: 'mysql'
    environment:
      - MYSQL_ROOT_PASSWORD=mysqlpass
    volumes:
      - '/storage/mysql/data:/var/lib/mysql'

  app:
    build: /storage/builds/app-dashboard
    hostname: 'app'
    ports:
      - 80:80
```
```
### docker-compose

docker-compose -p app -f compose-app.yml up -d --build
```

***

#### Netplan
```
### Bridge example

network:
  version: 2
  renderer: networkd
  ethernets:
    ens1:
      dhcp4: no
      dhcp6: no

  bridges:
    br0:
      dhcp4: no
      dhcp4: no
      addresses: [10.0.0.1/24]
      gateway4: 10.0.0.254
      nameservers:
        addresses: [10.0.0.10]
      interfaces:
        - ens1
```
```
### Disable systemd-networkd-wait-online (stupid bug)

systemctl disable systemd-networkd-wait-online.service
systemctl mask systemd-networkd-wait-online.service
```

***

#### iPerf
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