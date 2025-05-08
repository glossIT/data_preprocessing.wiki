## **Description**

Escriptorium Instance in a closed off Subnetwork; Only reachable at the workplace 

## **Workstation** 

* OS: Linux 
* RAM: 64 GB (upgradeable)
* CPU: Intel i7 14700 (20 Cores, 28 Threads)
* GPU (not yet - but possible)
* 1 TB SSD
* 8 TB HDD

## **Necessary Changes**

### 1. Needed bugfix for new installion --> docker-compose fix + conf.d nginx.conf fix.

Step 1: Download nginx.conf folder from [here](https://github.com/glossIT/data_preprocessing/tree/main/LanScriptorium_Necessities/conf.d) <br/>

Step 2: While Escriptorium/the containers are running > Locate nginx container files > replace conf.d with new conf.d folder
*  If Necessary up the upload amount (client_max_body_size) in nginx file to higher amount
*  Save nginx.conf file somewhere findable
*   `docker cp <path to nginx.conf> escriptorium-nginx-1:/etc/nginx/conf.d` to copy the nginx file in the right container place <br/>

Step 3: Change the docker-compose yaml file with the docker-compose file [here](https://github.com/glossIT/data_preprocessing/tree/main/LanScriptorium_Necessities/DockerFiles)
Step 4: docker compose restart or docker compose up -d; 

The webpage should now be visible.

**!!** For extra security: 
--> copy the nginx.conf file also in your nginx folder in escriptorium (escriptorium > nginx); and change the DockerFile in the Folder, so that it contains the following lines: 

`FROM nginx:1-26-1-alpine`
`RUN rm /etc/nginc/conf.d/default.conf`
`COPY nginx.conf /etc/nginx/conf.d/nginx.conf`


### 2. docker-compose.override.yaml

For container restarting options, as well as container healthchecks, there is a docker-compose.override.yaml [here](https://github.com/glossIT/data_preprocessing/tree/main/LanScriptorium_Necessities/DockerFiles)

## Data Restore

### PostgreSQL
- PostgreSQL Container must be running!
- best is to only start the postgres container--> `docker compose up -d db`
- Copy the backup folder of the dump into the container
`docker cp /disk/backup/escriptorium/postgres/escriptorium.dump.xz escriptorium-db-1:/tmp/`
- change to postgres container `docker exec -it escriptorium-db-1 bash`

```
cd /tmp && xz -d escriptorium.dump.xz
su postgres
dropdb escriptorium
createdb escriptorium
psql -d escriptorium -f /tmp/escriptorium.dump
``` 

## Escriptorium Media Folder 
- must be opened as root -->  `sudo`
- copy data from backup disk to container 
- `cp -r /disk/backup/escriptorium/media/escriptorium_media/_data /var/lib/docker/volumes/escriptorium_media`


## Restart everything
`docker compose down`
`docker compose up -d`