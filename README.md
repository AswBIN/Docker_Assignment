# Docker_Assignment
Step 1 :<br/>
Create an EC2 instace (AMI - Amazon Linux) and allow Port 8080 in Security Group Inbound Rules

Step 2 :<br/>
Connect the EC2 instance with MobaXterm and upload the project file to the EC2 instance

Step 3 :<br/>
Install Maven :-<br/>
#sudo yum install maven -y

Step 4 :<br/>
Install Docker :-<br/>
#sudo yum install docker -y 

Step 5 :<br/>
Install Docker Compose :-<br/>
#sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/dockercompose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

Step 6 :<br/>
Install and configure MySql :-<br/>
#sudo dnf install https://dev.mysql.com/get/mysql84-community-release-el9-1.noarch.rpm -y <br/>
#sudo dnf install mysql-community-server -y <br/>
#sudo systemctl start mysqld <br/>
#sudo systemctl enable mysqld <br/>
#sudo systemctl status mysqld<br/>

Get the temporary MySQL root password :-<br/>
#sudo grep 'temporary password' /var/log/mysqld.log<br/>

Login :- <br/>
#mysql -u root -p <br/>

Then change the root password :-<br/>
 ALTER USER 'root'@'localhost' IDENTIFIED BY 'Test@1234';<br/>

Step 7 :-<br/>
Edit password on file :- <br/>
#cd springbootJdbcBatch31/src/main/resources/<br/>
#vim application.properties<br/>

Step 8 :-<br/>
Build the maven project :-<br/>
#cd springbootJdbcBatch31<br/>
#mvn clean package<br/>

Step 9 :-<br/>
Create the Dockerfile :-<br/>
```
FROM eclipse-temurin:17-jdk
MAINTAINER AswBIN
COPY target/springbootJdbcBatch31-0.0.1-SNAPSHOT.jar /springbootJdbcBatch31-0.0.1-SNAPSHOT.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","springbootJdbcBatch31-0.0.1-SNAPSHOT.jar"]
```

Step 10 :-
Build the image from Dockerfile :-
#docker build -t springb .


Step 11 :-

Create the docker-compose.yml file :-<br />
```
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
```

Step 12 :-<br/>
Start the application and database using docker-compose :-<br/>
#docker-compose up -d<br/>

Step 13 :-<br/>
Access the application :-<br/>
Open browser and goto URL :- http://\<public-ip>:8080
