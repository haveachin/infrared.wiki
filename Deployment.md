# How to deploy
There are multiple ways to deploy Infrared. We recommend using Docker or other container solutions but if you like running on bare metal then more power to you!

## Binaries
The binaries for different operating systems and architectures can be found on the [release page](https://github.com/haveachin/infrared/releases). When using binaries it is important that you make sure to download the correct binary for your system or it won't work.

## Docker
Infrared has an official [Docker Image](https://hub.docker.com/r/haveachin/infrared) that is hosted on Docker Hub. This image is automatically kept up to date with the master branch.

## Docker Compose
You could also deploy Infrared via Docker Compose. Here is an example `docker-compose.yml`:
```yml
version: "3"

services:
  infrared:
    image: "haveachin/infrared"
    container_name: "infrared"
    restart: "unless-stopped"
    stdin_open: true
    tty: true
    ports:
      # Add more ports that you want to use here
      - "25565:25565/tcp"
    volumes:
      - "/usr/local/infrared/configs:/configs"
    environment:
      INFRARED_CONFIG_PATH: "/configs"
      INFRARED_RECEIVE_PROXY_PROTOCOL: "false"
```