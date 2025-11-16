application.yaml:
spring:
  datasource: # MYSQL Database Configurations
    url: jdbc:mysql://localhost:3306/mysql?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
    username: root
    password: kamal
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: update # or create, create-drop, none, validate
    show-sql: true # set to false in production
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect # Adjust based on your MySQL version

-----------------------------------------------------------------------------------------
## Run below commands on GitBahs:
$ docker run -p 3306:3306 --name mydb -d -e MYSQL_ROOT_PASSWORD=kamal mysql:8.0.44-debian   |
$ docker  exec   -it  mydb  bash |
$ mysql  -u  root  -p   |
Mysql> show databases;  |
mysql> use mysql  |

