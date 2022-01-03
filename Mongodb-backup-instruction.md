### Run inside same container
```
docker exec -i <CONTAINER> mongodump --db <DB> --gzip --archive > dump_$(date '+%d-%m-%Y_%H-%M-%S').gz
```
```
docker exec -i <CONTAINER> mongorestore --archive --gzip < dump.gz
```


### Run separate docker container once
* if mongodb runs inside a network, use the same network
* use mongodb container name as hostname
* with flag `--rm`, the container is destroyed after command is completed

```
docker run -i --network <NET> --rm mongo:4.4 mongodump --db <DB> --host <CONTAINER>:27017 --archive --gzip > dump_$(date '+%d-%m-%Y_%H-%M-%S').gz
```
* using URI schema
```
docker run -i --rm mongo:4.4 mongodump --uri "mongodb+srv://foo:bar@mongodb.net/db-name" --archive --gzip > dump_$(date '+%d-%m-%Y_%H-%M-%S').gz
```
```
docker run -i --network <NET> --rm mongo:4.4 mongorestore --host <CONTAINER>:27017 --archive --gzip < dump.gz
```

### transfer data using SSH
```
scp username@b:/path/origin/file /path/to/destination
```

based on 
* https://stackoverflow.com/questions/4880874/how-do-i-create-a-mongodb-dump-of-my-database
* https://blog.forma-pro.com/an-elegant-way-to-dump-mongodb-using-docker-c19de290d3fd