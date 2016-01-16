
#### Create data containers:

```bash

docker create -v /data --name store_data_dev systemapic/ubuntu  
docker create -v /var/lib/postgresql --name store_postgis_dev systemapic/ubuntu    
docker create -v /data --name store_redis_stats_dev systemapic/ubuntu  
docker create -v /data --name store_redis_layers_dev systemapic/ubuntu    
docker create -v /data/db --name store_mongo_dev systemapic/ubuntu  
```