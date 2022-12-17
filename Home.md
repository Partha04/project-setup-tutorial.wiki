To create a Docker file for a Maven project that can cache the .m2 dependency, you can use the following steps:

    Create a new file called Dockerfile in the root directory of your Maven project.
    In the Dockerfile, specify the base image that you want to use for your Docker image. For example, you could use the openjdk:8-jdk-alpine image as the base image for your Docker image.

FROM openjdk:8-jdk-alpine

    Next, copy the pom.xml file and the src directory from your Maven project into the Docker image. This will allow Maven to build the project inside the Docker container.

COPY pom.xml /app/pom.xml
COPY src /app/src

    Set the working directory to /app and run the mvn clean install command to build the project. This will also download any dependencies specified in the pom.xml file and store them in the .m2 directory.

WORKDIR /app
RUN mvn clean install

    Create a volume for the .m2 directory so that it can be shared between the host machine and the Docker container. This will allow the .m2 dependency cache to be persisted across multiple runs of the Docker container.

VOLUME /root/.m2

    Finally, specify the command to run when the Docker container is started. For example, you might want to run the mvn exec:java command to start the main class of your Maven project.

CMD ["mvn", "exec:java"]

Your Dockerfile should now look something like this:

FROM openjdk:8-jdk-alpine
COPY pom.xml /app/pom.xml
COPY src /app/src
WORKDIR /app
RUN mvn clean install
VOLUME /root/.m2
CMD ["mvn", "exec:java"]

You can then build your Docker image using the docker build command, and run your Maven project inside a Docker container using the docker run command.

For example, to build the Docker image, you can use the following command:

docker build -t my-maven-project .

To run the Docker container, you can use the following command:

docker run -it --rm my-maven-project

This will start a new Docker container based on the my-maven-project image, and run the mvn exec:java command inside the container to start the main class of your Maven project. The --rm flag will automatically remove the container when it exits.