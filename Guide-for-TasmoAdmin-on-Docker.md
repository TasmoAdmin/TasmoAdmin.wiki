A Docker image for TasmoAdmin. [TasmoAdmin](https://github.com/reloxx13/TasmoAdmin) is an administrative Website for Devices flashed with [Sonoff-Tasmota](https://github.com/arendst/Sonoff-Tasmota).

This image is based on Linux Alpine with Nginx and PHP7 installed.

## Quickstart 

Portainer is OPTIONAL, if you dont want it, ignore the portainer lines.   
Tested on: Rasbian(2018-06-27 stretch), Openhasbian(openhabianpi-raspbian-201804031720),
```
#install docker

curl -sSL https://get.docker.com | sh

#create dirs for Docker Volumes(data)
mkdir /home/pi/Docker/Portainer/data -p
mkdir /home/pi/Docker/TasmoAdmin/data -p


#install Portainer
sudo docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v /home/pi/Docker/Portainer/data:/data --name=Portainer --restart=always portainer/portainer

#install tasmoadmin
sudo docker run -d -p 5555:80 -v /home/pi/Docker/TasmoAdmin/data:/data --name=TasmoAdmin --restart=always ghcr.io/tasmoadmin/tasmoadmin:latest

#install tasmoadmin BETA if you want
sudo docker run -d -p 5556:80 -v /home/pi/Docker/TasmoAdmin/data:/data --name=TasmoAdmin-BETA --restart=always ghcr.io/tasmoadmin/tasmoadmin:latest:beta

#check if containers r running
sudo docker ps
```




## Supported Architectures
* arm32v6    (i.e. Raspberry PI 1, 2, 3 and Zero)
* amd64  (i.e. Synology DSM)

_note:_ docker will detect which architecture you have and downloads the correct image for it.

## Running TasmoAdmin
It's highly recommended to use the volume option to persist/store your TasmoAdmin config outside the container.

Syntax:
```
docker run -it -v <directory_host>:<directory_container> -p <host_port>:<container_port> --name <container_name> ghcr.io/tasmoadmin/tasmoadmin:latest
```

Example:
```
docker run -it -v /host/data:/data -p 80:80 --name tasmoadmin ghcr.io/tasmoadmin/tasmoadmin:latest
```

In the above example the url is http://<your_host_ip> which opens TasmoAdmin.

Example with autostart and automatically restart 
```
sudo docker run -d --restart unless-stopped -v /home/hass/.homeassistant/docker:/data -p 8124:80 --name tasmoadmin ghcr.io/tasmoadmin/tasmoadmin:latest
```
Above example starts the docker image on port 8124.The path has to be adapted to your installation

Description:
```
docker run                  - run this container... and build locally if necessary first.
      -it                   - attach a terminal session so we can see what is going on.
      -v /host/data:/data   - /host/data is a host directory which is linked to the /data directory inside the container.
      -p 9999:80            - connect local port 9999 to the exposed internal port 80.
      --name tasmoadmin     - give this container a friendly local name.
      ghcr.io/tasmoadmin/tasmoadmin:latest  - the image to base it on
```

## Install TasmoAdmin on a Synology NAS running Docker

* Login to DSM
* Go To Docker -> Image
* Click Add -> Add from Url
* Copy / Paste this url : **https://gcr.io/tasmoadmin/tasmoadmin:latest/**
* Leave all other fields blank
* Click Add
* Choose Tag: latest and Click Select

