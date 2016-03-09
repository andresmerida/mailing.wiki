## **Mailing with Spring Framework 4.2.5, Spring boot, Velocity template and Gmail SMTP server**
## Building a mailing with spring framework and velocity
This guide walks you a good way to send emails with spring framework and velocity (template). In our case we will create an user and send an email.
## What you'll build
You'll build a service that will accept HTTP GET AND POST request at:  
http://localhost:8080/users  Get, User's list.  
http://localhost:8080/users  Post,  you can send this user in json: {"name":"Andres", "email":"youremail@gmail.com", "password":"Password1!"} using postman or other http client to testing web services. 

## What you'll need
  - About 15 minutes    
  - A favorite IDE. I used Intellij IDEA        
  - Spring Framework 4 or later. I am using 4.2.5.RELEASE    
  - Maven 3.0+    
  - JDK 1.8 or later    
  - An email in gmail (we will send email from our account gmail)    

## Build with Maven 
**pom.xml**
    
`<?xml version="1.0" encoding="UTF-8"?>`
`<project xmlns="http://maven.apache.org/POM/4.0.0"`
         `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
         `xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">`
    `<modelVersion>4.0.0</modelVersion>`

    `<groupId>org.springmodules</groupId>`
    `<artifactId>mailing</artifactId>`
    `<version>1.0-SNAPSHOT</version>`

    `<properties>`
            `<java.version>1.8</java.version>`
    `</properties>`

    `<parent>`
        `<groupId>org.springframework.boot</groupId>`
        `<artifactId>spring-boot-starter-parent</artifactId>`
        `<version>1.3.2.RELEASE</version>`
    `</parent>`

    `<dependencies>`
        `<dependency>`
            `<groupId>org.springframework.boot</groupId>`
            `<artifactId>spring-boot-starter</artifactId>`
        `</dependency>`
        `<dependency>`
            `<groupId>org.springframework.boot</groupId>`
            `<artifactId>spring-boot-starter-web</artifactId>`
        `</dependency>`
        `<dependency>`
            `<groupId>org.springframework.boot</groupId>`
            `<artifactId>spring-boot-starter-data-jpa</artifactId>`
        `</dependency>`
        `<dependency>`
            `<groupId>org.springframework</groupId>`
            `<artifactId>spring-context-support</artifactId>`
        `</dependency> <!-- equivalent to gradle: compile 'org.springframework:spring-context-support' -->`

        `<!-- connection database in memory -->`
        `<dependency>`
            `<groupId>org.hsqldb</groupId>`
            `<artifactId>hsqldb</artifactId>`
        `</dependency>`

        `<!-- sending email -->`
        `<dependency>`
            `<groupId>javax.mail</groupId>`
            `<artifactId>javax.mail-api</artifactId>`
            `<version>1.5.5</version>`
        `</dependency>`
        `<dependency>`
            `<groupId>com.sun.mail</groupId>`
            `<artifactId>javax.mail</artifactId>`
            `<version>1.5.5</version>`
        `</dependency>`
        
        `<!-- volocity template -->`
        `<dependency>`
            `<groupId>org.apache.velocity</groupId>`
            `<artifactId>velocity</artifactId>`
        `</dependency>`
        `<dependency>`
            `<groupId>org.apache.velocity</groupId>`
            `<artifactId>velocity-tools</artifactId>`
        `</dependency>`
    `</dependencies>`

    `<build>`
        `<plugins>`
            `<plugin>`
                `<groupId>org.springframework.boot</groupId>`
                `<artifactId>spring-boot-maven-plugin</artifactId>`
            `</plugin>`
        `</plugins>`
    `</build>`
`</project>`    
