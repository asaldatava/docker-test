# docker-test
This simple project to for docker exercises. 

## How to build docker image from Dockerfile

```
docker build -t flask-test-app .
```

## Run container in detached mode with assigned name

```
docker run -itd  -p 5000:5000 --name flaskapp  flask-test-app
```

## Inspect container

```declarative
docker container inspect flaskapp
```

## See container logs

```declarative
docker logs flaskapp
```
## Enter inside container 

```declarative
docker container exec -it flaskapp sh
```

## Stop and remove all the containers

```declarative
docker container rm $(docker ps -aq) --force
```
## Remove image

```declarative
docker image rmi  <image_name>
```
## Build image and run container from docker compose

```declarative
docker-compose up -d
```
## Add user to app 

```declarative
curl -X POST http://localhost:5000/users \
-H "Content-Type: application/json" \
-d '{"name": "Alice", "email": "alice@example.com"}'

```

## Add monitoring using cAdvisor. 

To monitor with cAdvisor add the following piece of code to docker-compose.yaml, to services section:

```declarative
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - 8080:8080
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:rw
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    depends_on:
      - redis
  redis:
    image: redis:latest
    container_name: redis
    ports:
      - 6379:6379
```

In broswer nawigate to localhost:8080. 

## Add monitoring using sematext

To monitor application and host with sematext, add sematext agent to docker-compose.yaml into services section:

```declarative
  st-agent:
    image: sematext/agent:latest-4
    privileged: true
    environment:
      - INFRA_TOKEN=bf2560b1-2c05-44f8-bdbd-9a8d1cbf7c6f
      - REGION=EU
    cap_add:
      - SYS_ADMIN
    restart: always
    volumes:
      - /:/hostfs:ro,rslave
      - /etc/passwd:/etc/passwd:ro
      - /etc/group:/etc/group:ro
      - /var/run/:/var/run
      - /sys/kernel/debug:/sys/kernel/debug
      - /sys:/host/sys:ro
      - /dev:/hostfs/dev:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
```
In browser navigate to https://apps.sematext.com. Add Monitoring App. After that you get a infra_token
that should be used in sematext agent.