docekr ps
docker images
docekr pull image-name:<tag/version>
docker create image 


docker run -d nginx
docekr run -d -p 8080:80 nginx port farworing

docekr exec -it containr_id sh

docker inspect my_container

Docker instructions 

**FROM** : 
=======
first instruction in docker file  --> base OS
build docker image
docker build -t  url/image:version .  (. means docker file in current dir)
docker build -t build from:v1 .  (local file)
docker tag 
docker  push 


RUN: 
=====
RUN is used to install packages, configure image etc.
We can have mutiple RUN instructions 

CMD:
=====
CMD is used to create container from the image
eg: CMD ["nginx", "-g", "daemon off;"]  exec mode
CMD will not run at image creation/build time
CMD will run at time of starting a container 

RUN vs CMD
==============
RUN executes at the time of image creation 
CMD execute at the time of start container
a dockerfile can have multiple RUNs instructions
a dockerfile can have only one CMD instruction 
if we have multiple CMD instructions last instruction overrides 

LABEL
=======
label is used to filter the docker images from the list of images