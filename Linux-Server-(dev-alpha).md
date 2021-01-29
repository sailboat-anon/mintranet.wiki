# Alpha will be Linux, GA will be OpenBSD!

## CA
docker pull itsthenetwork/alpine-libressl

sudo docker run -it --name=libressl --rm -v $PWD:/tmp itsthenetwork/alpine-libressl md5 /tmp/test.txt

