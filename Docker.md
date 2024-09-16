Documented on 16-09-2024<br>

docker pull postgres:16.4-alpine3.20<br>

# To pull image from hub to local<br>
docker pull postgres:13.16-alpine3.20<br>
# To check the image downloaded<br>
docker images<br>

# To run image > container<br>
docker run -d --name tiju-postgres -e POSTGRES_PASSWORD=mysecretpassword -p 15432:5432 postgres:13.16-alpine3.20<br>
# To check container images<br>
docker ps<br>

# To execute inside container<br>
docker exec -it tiju-postgres bash<br>
> psql -U postgres<br>


Now you can connect localhost:15432<br>

#To stop docker container<br>
docker stop tiju-postgres<br>
# To remove docker container<br>
docker rm tiju-postgres<br>
# To remove postgres image from local<br>
docker rmi postgres:13.16-alpine3.20<br>