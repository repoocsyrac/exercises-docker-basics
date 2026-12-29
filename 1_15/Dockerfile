FROM ubuntu:24.04

RUN apt-get update && apt-get install -y git openjdk-21-jdk

WORKDIR /app
RUN git clone https://github.com/repoocsyrac/chess-nea.git .

RUN javac src/*.java

ENV DISPLAY=host.docker.internal:0.0
CMD ["java", "-cp", "src", "Chess"]