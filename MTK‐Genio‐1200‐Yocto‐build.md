# Switch to docker environment
* List all images
>
	docker images

* List all container
>
	docker ps -aq

* List all container is using
>
	docker ps -s



------------------------------------------------------------
------------------------------------------------------------
# CREATE DOCKER IMAGE: vecow/mtk-yocto-build-bsp:1.0
* Create image via docker file
>
	cd Docker-MTK-Yocto
	sudo docker build -t vecow/mtk-yocto-build-bsp:1.0 -f Dockerfile_v1.0 .

	ps. if the docker file is copy from another docker file, please modify it.
	    If not, the image id will same as another image id.
    
	docker images
	REPOSITORY                  TAG       IMAGE ID       CREATED         SIZE
	vecow/mtk-yocto-build-bsp   1.0       4f03cf08bbdd   2 minutes ago   902MB

* Add docker in user group
>
	sudo usermod -aG docker $USER
	newgrp docker

# CREATE DOCKER CONTANER
* Create container

	cd to folder you want
	export GID=$(id -g)

	docker run --name mtk-g1200 -ti --rm --memory 4096MB --privileged=true --net=host --user $UID:$GID -v /etc/group:/etc/group:ro -v /etc/passwd:/etc/passwd:ro -v /etc/shadow:/etc/shadow:ro -v $HOME:$HOME -v $PWD:$PWD -v /lib/modules:/lib/modules -v /dev:/dev -v /etc/localtime:/etc/localtime:ro -w $PWD 4f03cf08bbdd /bin/bash

* Re-Entry after exit or stop container
>
	docker start d71356bcfd43
	docker exec -it d71356bcfd43 /bin/bash

* Stop container
>
	docker container stop d71356bcfd43

* Remove container
>
	docker container rm d71356bcfd43

* Update container using memory size
>
	docker update --memory 4096M --memory-swap 4096M mtk-g1200



------------------------------------------------------------
------------------------------------------------------------
# MTK aiot tools
>
	In /home/okd-build/.local/bin
