## Pre requisites:

docker is installed:
`docker --version`


## test Results:

### 1. Docker Compose output:
![alt text](Images/image-4.png)

### 2. all running docker containers:
![alt text](Images/image-5.png)

### 3. users Endpoint:
`curl http://localhost:3003/api/users`

![alt text](Images/image.png)

### 4. products Endpoint:
`curl http://localhost:3003/api/products`

![alt text](Images/image-1.png)

### 5. order Endpoint:
`curl http://localhost:3003/api/orders`

![alt text](Images/image-2.png)

### 6. API gateway:
![alt text](Images/image-3.png)


------------------------------------------------------------------------------

## to start all the services and netwrork using docker compose:
```
docker compose up -d
```

## verify the running containers for different micro services
```
docker ps
```

## to verify the docker network
```
docker network ls
```

## to stop all the mocroservices and the network usinf docker compose:
```
docker compose down
```

## for trouble shooting logs:
```
docker compose logs
docker compose logs gateway-service
```

