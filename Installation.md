
## Online Service

[http://epnoi.org/api](http://epnoi.org/api)

This is the best way to benefit from all the improvements acquired by means of multiple and heterogeneous corpus added to the system by other users. Because it includes some machine learning functions, the greater the corpus database is, more accurate the results will be.

## Local Instance

However, if you would prefer it, there is a binary distribution of the system that can be run in your computer. To facilitate the access and the installation of **epnoi**, it has been packaged as a [docker](https://www.docker.com/) container and uploaded to [docker-hub](https://hub.docker.com/u/oegupm/dashboard/). So, all you have to do is type:
```
docker run epnoi/system
```

Behind this command, the **epnoi** suite will be downloaded (only the first time) and will be running in a few minutes. It combines a pool of docker hosts, using the docker *swarm* functionality, to run a cluster of [services](https://github.com/epnoi/epnoi/wiki/Services) and [modules](https://github.com/epnoi/epnoi/wiki/Modules) without user interaction.  

In fact, a first container will deploy the [modules](https://github.com/epnoi/epnoi/wiki/Modules) and the  [internal-services](https://github.com/epnoi/epnoi/wiki/Services) along with the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus). Every [storage-service](https://github.com/epnoi/epnoi/wiki/Storage) will be also deployed in a different container and finally, a container with all shared data, will be also deployed. All these components will be dynamically configured and enabled to be used by any other element.

![swarm](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-swarm.png)
