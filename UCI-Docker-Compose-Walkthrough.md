## Steps for setting up UCI on Local Machine

1. Install Github
a. Enter 'git' 
Or download desktop version - https://desktop.github.com/

2. Clone git code
a. Enter the command - git clone https://github.com/Samagra-Development/UCI.git

3. Create a .env file will the following credentials in 'src' folder

*For all OS to be added*
a. Enter 'printenv' in terminal to check current environment variable set
b. Enter 'cd src'
c. Enter 'touch .env'
d. Enter 'open -a "Sublime Text" .env'
e. Copy the following in .env file and save

PSQL_DB_URL=postgres://postgresql:yoursupersecret@comms:5432/comms
PSQL_DB_URL_DEV=postgres://postgresql:yoursupersecret@localhost:55001/comms
HASURA_GRAPHQL_DATABASE_URL=postgres://postgresql:yoursupersecret@comms:5432/comms
HASURA_GRAPHQL_ENABLE_CONSOLE=true
HASURA_GRAPHQL_ENABLED_LOG_TYPES=startup,http-log,webhook-log,websocket-log,query-log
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

4. Running Docker Compose

a. Download docker application
Installing docker compose on MAC - https://docs.docker.com/compose/install/
Download link - https://hub.docker.com/editions/community/docker-ce-desktop-mac/

b. Enter the following command - docker-compose up -d

*Syntax explaination for 'docker-compose up -d' required*
*Common issues and troubleshooting steps to be added*
	- Buildkit error 
	"failed to solve with frontend dockerfile.v0: failed to read dockerfile: open /var/lib/docker/tmp/buildkit-mount121273771/Dockerfile: no such file or directory
	ERROR: Service 'federation-service' failed to build" - Run command 'DOCKER_BUILDKIT=0 docker-compose up -d'
	
	- Dockerfile path error 
	"unable to prepare context: unable to evaluate symlinks in Dockerfile path: lstat /Users/aayushkedia/UCI/src/Dockerfile: no such file or directory" - Move 'Dockerfile' inside 'src' folder
		- mv Dockerfile src/Dockerfile
		- Rerun 'DOCKER_BUILDKIT=0 docker-compose up -d'

	- Copy failed error 
	"Step 5/8 : COPY src /opt/program-service/
	COPY failed: file not found in build context or excluded by .dockerignore: stat src: file does not exist"
		- Enter command - 'open -a "Sublime Text" src/Dockerfile'
		- Change line number 5; Replace 'src' with '.'
		- Change line number 5 and 6; Replace 'program-service' with 'uci'

		Result - 
		COPY . /opt/uci/
		WORKDIR /opt/uci/

		- Save 'Dockerfile'
		- Rerun 'DOCKER_BUILDKIT=0 docker-compose up -d'








