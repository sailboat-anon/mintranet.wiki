# Alpha will be Linux, GA will be OpenBSD!

## Cluster (Home LAN)

### DNS
* docker pull store/internetsystemsconsortium/bind9:9.11
* [Install](https://hub.docker.com/_/bind9/plans/3af94cc6-b9c6-43c2-8658-e617ef977949?tab=instructions)
* Run:
```
sudo docker build /home/pi/mintranet/dns
```

### CA
* docker pull itsthenetwork/alpine-libressl
* sudo docker run -it --name=libressl --rm -v $PWD:/tmp itsthenetwork/alpine-libressl md5 /tmp/test.txt

### Logging / Metrics / Notification
* ELK stack - [elk](https://github.com/deviantony/docker-elk/tree/tls)

### API Gateway
* nginx - [nginx](https://hub.docker.com/r/arm32v7/nginx/)

### Storage
* NFS - [alpine nfs](https://hub.docker.com/r/itsthenetwork/nfs-server-alpine/)
* encryption (rest) - [luks2](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup)

## Edge Server (in your pocket)

### Specs - Can be anything, will just run API UI
Raspberry Pi 4 - Debian stable

### Services
* UI - [Node](https://hub.docker.com/_/node)
* database - [redis](https://hub.docker.com/_/redis)
* https - [nginx](https://hub.docker.com/r/arm32v7/nginx/)
* encryption (temp) - [veracrypt](https://hub.docker.com/r/dcflachs/veracrypt-gui)

