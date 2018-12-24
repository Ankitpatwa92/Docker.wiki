###  Docker version command
`docker --version`

###  Build Docker image
` docker build -t my_image  .`

### list out docker images
`docker images`

### Run docker image
`docker run  -d -p 8080:8080 my_image`

### List out docker running processes
`docker ps`

### Enter into docker file system
`docker exec -t -i CONTAINER_ID  bash`

### How to stop docker process
`docker stop CONTAINER_ID `

### Copy file from docker filesystem to host file system
`docker cp <containerId>:/file/path/within/container /host/path/target`

### Delete docker image
`docker rmi -f  image_id`

### View docker logs
`docker logs processid`

### Pass env varible to docker container
`docker run -e var_name1="xxx" -e var_name2="35" -t my_image:2.0.0`

