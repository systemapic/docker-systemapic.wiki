
#### Create data containers:

```bash
docker create -v /data --name data_store_globesar systemapic/ubuntu  
docker create -v /var/lib/postgresql --name postgis_store_globesar systemapic/ubuntu    
docker create -v /data --name redis_store_globesar systemapic/ubuntu  
docker create -v /data --name redis_stats_store_globesar systemapic/ubuntu    
docker create -v /data/db --name mongo_store_globesar systemapic/ubuntu  
```