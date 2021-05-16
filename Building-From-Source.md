# How to build the project from source

## Binary
### Requirements
- [Git](https://git-scm.com/)
- [Go 1.16 or higher](https://golang.org/)
### Clone and Build
```shell script
$ git clone https://github.com/haveachin/infrared.git
$ cd infrared/cmd/infrared
$ go build .
```

## Docker
Build the Docker container from master.
```shell script
$ docker build --no-cache -t haveachin/infrared:latest https://github.com/haveachin/infrared.git
```
Delete the building container. This is just an intermediate container that was building the binary.
```shell script
$ docker image prune -f --filter label=stage=intermediate
```
Run the container that you just build. The container will have the name `infrared`, it will restart unless you stop it manually (in case of crashes or system restarts), the container has a volume that let's you manipulate all the config files, and it will map port `25565` for tcp traffic to the host systems `25565` port.
```shell script
$ docker run -d --name infrared --restart=unless-stopped -it -v /usr/local/infrared/configs/:/configs -p 25565:25565/tcp haveachin/infrared:latest
```

## Update
```shell script
$ docker build --no-cache -t haveachin/infrared:latest https://github.com/haveachin/infrared.git &&
  docker image prune -f --filter label=stage=intermediate &&
  docker stop infrared &&
  docker rm infrared &&
  docker run -d --name infrared --restart=unless-stopped -it -v /usr/local/infrared/configs/:/configs -p 25565:25565/tcp --expose 25565 haveachin/infrared:latest
```