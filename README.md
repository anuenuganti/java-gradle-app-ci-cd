
##CI Work flow

The project demos the following Github Action workflow for Java Gradle application and Below are the steps with the details:
1. Trigger on Push to Master,Pull request to Master and on Pushing Tags

```
on:
  push:
    branches:
      - master
    tags:
      - 'v*'
  pull_request:
    branches:
      - master
```
2. Setup Ubuntu env, checkout code, setup Java env, grant execute pemissions to gradlew and build- These steps executed on the agents/VMs spinned up by Github
```
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Set up JDK 1.8
      uses: actions/setup-java@v3
      with:
        java-version: '8'
        distribution: 'temurin'

    - name: Grant execute permission for gradlew
      run: chmod +x gradlew

    - name: Build with Gradle
      run: ./gradlew build
```
3. Build one Docker image that is compatible with amd64 and arm64 architectures and push it to Dockerhub repo using the credentials passed in via secrets.
```
 - name: Log in to Docker Hub
      uses: docker/login-action@v3
      with:
        username: ${{ secrets.DOCKER_USER }}
        password: ${{ secrets.DOCKER_PWD }}

    - name: Set up QEMU
      uses: docker/setup-qemu-action@v3

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Build and Push Docker Image (CI or Release)
      uses: docker/build-push-action@v5
      with:
        context: .
        push: true
        platforms: linux/amd64,linux/arm64
```
4. The tags keyword in the workflow define the output tag. If a tag is pushed, it uses semantic version: ex:1.2.3
If it is a normal push to master or pull request to master, two docker images are generated and pushed to dockerhub with tags: 'latest' and 'build-#'
If a tag is pushed with a version number(ex:1.2.3), it generates the docker image with semantic version (ex:1.2.3)
```
        tags: |
          ${{ startsWith(github.ref, 'refs/tags/v') && format('anusrini/java-gradle-app:{0}', github.ref_name) || '' }}
          ${{ !startsWith(github.ref, 'refs/tags/v') && 'anusrini/java-gradle-app:latest' || '' }}
          ${{ !startsWith(github.ref, 'refs/tags/v') && format('anusrini/java-gradle-app:build-{0}', github.run_number) || '' }}
```
Additional information for testing:
```
#Steps to create tag and push tag to remote git repo after making local changes
git add .
git commit -m "Release v1.2.3"
git tag -a v1.2.3 -m "Release version v1.2.3"     OR use->   git tag v1.2.3
git push origin main
git push origin v1.2.3
```

    
