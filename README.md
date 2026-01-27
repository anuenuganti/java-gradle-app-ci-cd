
##CI Work flow

The project demos the following workflow for Java Gradle application:
1. If a change is pushed to the main branch or a pull request to the main branch, it triggers the build and generates the jar file, builds the docker image and pushes to Docker hub repo with standard tag ':latest' and 'build-#'
2. If you push a tag, it triggers the workflow that builds and generates the jar file, builds and pushes the docker image to the docker hub repo with semantic versioning: Ex: 1.2.3

##### build the project

    ./gradlew build

##### build Docker image called java-app. Execute from root

    docker build -t java-app .
    
##### push image to repo 

    docker tag java-app demo-app:java-1.0
    
