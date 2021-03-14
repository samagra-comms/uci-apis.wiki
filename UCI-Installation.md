### Connection diagram
![Connections](https://github.com/Samagra-Development/comms-manager/blob/1ad0c1c8ac9eff6921d3e04d3fb50438dd9f981b/docs/conn.png)

### Step 1: Create a .env file will the following credentials.

```sh
PSQL_DB_URL=postgres://postgresql:yoursupersecret@comms:5432/comms
PSQL_DB_URL_DEV=postgres://postgresql:yoursupersecret@localhost:55001/comms
HASURA_GRAPHQL_DATABASE_URL=postgres://postgresql:yoursupersecret@comms:5432/comms
HASURA_GRAPHQL_ENABLE_CONSOLE=true
HASURA_GRAPHQL_ENABLED_LOG_TYPES=startup, http-log, webhook-log, websocket-log, query-log
HASURA_GRAPHQL_ADMIN_SECRET=4GeEB2JCU5rBdLvQ4Abeq
POSTGRES_PASSWORD=yoursupersecret
POSTGRES_USER=postgresql
POSTGRES_DB=comms
DATABASE_DEBUG=true
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASS=foobared
KAFKA_HOST=127.0.0.1:9092
KAFKA_USER=admin
KAFKA_PASS=cttsamagra
KAFKA_PORT=9092
```

### Step 2: Setting up the server

`docker-compose up -d` should setup the development environment for comms-manager.
It will show Kafka connections error. Ignore them right now. We will set them up in the next step.

### Step 3: Setting up Comms Core

Getting the docker-compose file
`wget https://raw.githubusercontent.com/samagra-comms/deploy/master/docker-compose.yml?token=ABYSAOCWHQQHSEMGGYRIXSDAJ2MBU`

`docker-compose up -d`
It will setup the comms core components and databases.

### Step 4: Creating a Sample Conversation.
Since this would require to call APIs on the local server, it would be easier through the [postman collection](https://www.getpostman.com/collections/437e7d1fc9f04ea2ce3e). 

- A) 