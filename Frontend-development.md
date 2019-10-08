Frontend development do not need to install java, maven etc. 

Instead you will run the backend and the database in dockder.

`docker-compose -f src/main/docker/app-dockerhub.yml up`

This will start a mongo db, and the latest version of the code someone built and pushed to dockerhub.

The start the npm only with the the webpack dev setup

`npm start`

enjoy your hot deployed javescript changes on: http://localhost:9000

***

If you want to update the image on dockerhub, run the following

* `./mvnw package -DskipTests jib:dockerBuild`
* `docker tag XXXXXX9407165a162b abaxsoraszem/bluebook:latest`
* `docker push abaxsoraszem/bluebook`

