**First build docker image of application with "prod" spring profile active:**
* ./gradlew clean build docker -Pspring.profiles.active=prod

**Run docker:**
* docker-compose -f ./src/infra/production.yml up

