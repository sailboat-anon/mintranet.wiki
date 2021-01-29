# Alpha will be Linux, GA will be OpenBSD!

## DNS
docker pull store/internetsystemsconsortium/bind9:9.11

[Install](https://hub.docker.com/_/bind9/plans/3af94cc6-b9c6-43c2-8658-e617ef977949?tab=instructions)

## CA
docker pull itsthenetwork/alpine-libressl

sudo docker run -it --name=libressl --rm -v $PWD:/tmp itsthenetwork/alpine-libressl md5 /tmp/test.txt

