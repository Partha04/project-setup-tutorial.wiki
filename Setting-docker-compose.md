Final version of docker compose file

```
version: "3"
services:
  psqldb:
    image: postgres:14.1-alpine
    container_name: psql_db
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=1234
    ports:
      - '5432:5432'
    volumes:
      - db-data:/var/lib/pgsql
    networks:
      - backend
  userservice:
    image: userservice:v1
    container_name: userservice
    build:
      context: ./userservice
      dockerfile: Dockerfile
    depends_on:
      - psqldb
    restart: always
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://psql_db:5432/postgres
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: 1234
      EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka:8761/eureka
    networks:
      - backend
    volumes:
      - root:/.m2
  productservice:
    image: productservice:v1
    container_name: productservice
    build:
      context: ./product-service
      dockerfile: Dockerfile
    depends_on:
      - mongodb
    restart: always
    environment:
      SPRING_DATA_MONGODB_URI: mongodb://root:root123@mongodb/productDb?authSource=admin
      SPRING_DATA_MONGODB_AUTHENTICATION-DATABASE: admin
      EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka:8761/eureka
    networks:
      - backend
    volumes:
      - root:/.m2
  gateway:
    image: gateway:v1
    container_name: gateway
    build:
      context: ./gateway
      dockerfile: Dockerfile
    ports:
      - '8080:8080'
    environment:
      EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka:8761/eureka
      USERSERVICE_URL: http://userservice:8081
      PRODUCTSERVICE_URL: http://productservice:8085
    restart: always
    networks:
      - backend
    volumes:
      - root:/.m2
  eureka:
    image: eureka:v1
    container_name: eureka
    build:
      context: ./eureka
      dockerfile: Dockerfile
    ports:
      - '8761:8761'
    restart: always
    networks:
      - backend
    volumes:
      - root:/.m2
  mongodb:
    image: mongo:4.4.2
    container_name: mongodb
    environment:
      - MONGO_INITDB_ROOT_USERNAME=root
      - MONGO_INITDB_ROOT_PASSWORD=root123
    restart: always
    ports:
      - "27017:27017"
    networks:
      backend:
networks:
  backend:
volumes:
  db-data:
  root:


```