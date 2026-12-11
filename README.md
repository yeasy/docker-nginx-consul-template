nginx-consul-template
===

> This image is retired. The files and commands below are for historical reference only.
> For current alternatives, see the [service discovery migration notes](https://github.com/yeasy/docker-compose-files/tree/master/consul-discovery).

Docker images to have nginx and the consul template installed


# Historical tags and Dockerfiles
* [`v0.1` (v0.1/Dockerfile)](https://github.com/yeasy/docker-nginx-consul-template/blob/ecb36d054d48d137fb78acf23a590772feb99c24/Dockerfile)

* [`v0.10, latest` (latest/Dockerfile)](https://github.com/yeasy/docker-nginx-consul-template/blob/master/Dockerfile)

For more information about this image and its history, please see the relevant manifest file in the [`yeasy/docker-nginx-consul-template` GitHub repo](https://github.com/yeasy/docker-nginx-consul-template).

# What is docker-nginx-consul-template?
Docker image with nginx and a consul template to update its configuration file from `consul` dynamically. The image is built based on [docker-loadbalancer](https://github.com/bellycard/docker-loadbalancer).

# Original usage
Historical image: [yeasy/nginx-consul-template](https://hub.docker.com/r/yeasy/nginx-consul-template).


## In Dockerfile
```sh
FROM yeasy/nginx-consul-template:latest
```

## Local Run
```sh
$ docker run --rm -it yeasy/nginx-consul-template:latest bash
```

# Which image is based on?
The image is based on `nginx:1.7`.

# What has been changed?

## add consul-template
Add the consul-template as backend service to listen to `consul`.

## Update nginx startup
Use `runit` to handle all started services.
