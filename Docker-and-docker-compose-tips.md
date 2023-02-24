# Docker and docker-compose tips

## Navigate inside a live container
`docker exec -it container_name /bin/bash`

## Purging containers, images and volumes
### Purging all unused containers, images and volumes
`docker system prune`
### Purging unused images
`docker image prune`
### Purging unused images
`docker volume prune`
### Purging all images
`docker rmi $(docker images -q)`
### Purging all volumes
`docker volume rm $(docker volume ls -q --filter dangling=true)`