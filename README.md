# PSUSphere Docker

A containerized version of the PSUSphere Django project.

## Requirements
- Docker Desktop installed

## Run the app (from Docker Hub)

1. Download the for_client/docker-compose.yml file
2. Run this command:

docker-compose up -d

3. Open http://localhost:8000

## Create superuser (first time only)

docker-compose exec web python manage.py createsuperuser

## Docker Hub Image

https://hub.docker.com/r/poscam/django-app