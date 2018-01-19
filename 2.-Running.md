### I) First time running:
1. pull latest app image: `docker pull sovas/reactive-mongo-northwind`
2. pull latest db image: `docker pull mongo`
3. create docker network: `docker network create -d bridge northwind_nw`
4. start db container: `docker run --name mongo -p 27017:27017 --network=northwind_nw -d mongo`
5. start app container: `docker run --name app -p 8080:8080 --network=northwind_nw -d sovas/reactive-mongo-northwind`

### II) Running with already defined network & created containers
1. `docker start mongo`
2. `docker start app`

If you're using virtualBox and want to have access to containers from host machine don't forget to enable [port forwarding](https://www.howtogeek.com/122641/how-to-forward-ports-to-a-virtual-machine-and-use-it-as-a-server/) on 8080 & 27017.