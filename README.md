# Docker_Assignment
Step 1 :
Create an EC2 instace (AMI - Amazon Linux) and allow Port 8080 in Security Group Inbound Rules

Step 2 :
Connect the EC2 instance with MobaXterm and upload the project file to the EC2 instance

Step 3 :
Install Maven :-
#sudo yum install maven -y

Step 4 :
Install Docker :-
#sudo yum install docker -y 

Step 5 :
Install Docker Compose :-
#sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/dockercompose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
Step 6 :
Install and configure MySql :-
# sudo dnf install https://dev.mysql.com/get/mysql84-community-release-el9-1.noarch.rpm -y 
# sudo dnf install mysql-community-server -y 
# sudo systemctl start mysqld 
# sudo systemctl enable mysqld 
# sudo systemctl status mysqld

Get the temporary MySQL root password :-
# sudo grep 'temporary password' /var/log/mysqld.log

Login :- 
# mysql -u root -p 

Then change the root password :-
 ALTER USER 'root'@'localhost' IDENTIFIED BY 'Test@1234';

Step 7 :-
Edit password on file :- 
# cd springbootJdbcBatch31/src/main/resources/
# vim application.properties

Step 8 :-
Build the maven project :-
# cd springbootJdbcBatch31
# mvn clean package

Step 9 :-
Create the Dockerfile :-
FROM eclipse-temurin:17-jdk
MAINTAINER AswBIN
COPY target/springbootJdbcBatch31-0.0.1-SNAPSHOT.jar /springbootJdbcBatch31-0.0.1-SNAPSHOT.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","springbootJdbcBatch31-0.0.1-SNAPSHOT.jar"]

Step 10 :-
Build the image from Dockerfile :-
# docker build -t springb .


 Step 11 :-
Create the docker-compose.yml file :-
version: "3"
services:
  application:
    image: springb
    ports:
      - "8080:8080"
    networks:
      - spring-net
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysqldb:3306/springdata
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: Test@1234
    depends_on:
      - mysqldb
    restart: always
  mysqldb:
    image: mysql:8.4.13
    networks:
      - spring-net
    environment:
      MYSQL_ROOT_PASSWORD: Test@1234
      MYSQL_DATABASE: springdata
    volumes:
      - /home/ec2-user/app:/var/lib/mysql
networks:
  spring-net:

Step 12 :-
Start the application and database using docker-compose :-
# docker-compose up -d

Step 13 :-
Access the application :-
Open browser and goto URL :- http://<public-ip>:8080
