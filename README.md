
docker build -t tareabolio .
docker run -d -p 80:80 --name tareabolio tareabolio
docker ps
docker stop tareabolio
docker rm tareabolio
