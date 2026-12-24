# Docker Static Website
Practice project from completed Docker training: build an image and run a static website in an Nginx container.

## Run
```bash
docker build -t zubair-static-website .
docker run -d -p 8080:80 --name static-website zubair-static-website
```
Open http://localhost:8080

Skills: Dockerfile, image build, container run/ports/logs, Nginx.
