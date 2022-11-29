This page presents two ways to build the application.

## Option 1: Docker Compose

The preferred way to run the application is to use Docker Compose. This option lets you quickly and seamlessly start the application using a single command.

**Requirements**: Git, Docker, and Docker Compose must be installed on your machine.

Carry out the following steps to run the application:
1. Open the folder of choice and run: `git clone https://github.com/amosproj/amos2022ws04-specitem-database.git`.
2. Change the directory to the project's root: `cd amos2022ws04-specitem-database`.
3. Run the following command: `docker-compose up`.
4. You can now visit `localhost:3000` and start interacting with the app.

## Option 2: Manual build

**Requirements**: Git, Maven, npm, and postgres should be installed on your machine.

If, for some reason, you prefer building the project manually, you can do as follows:
1. Open the psql console (`psql postgres`). Create the `specitems` database and the user for interacting with it:
```
CREATE DATABASE specitems;
CREATE ROLE dbuser WITH LOGIN PASSWORD 'user123';
```
2. Create the folder for the project, open it and run: `git clone https://github.com/amosproj/amos2022ws04-specitem-database.git`. 
3. To run the backend execute these commands (test is optional):
```
cd amos2022ws04-specitem-database/code
mvn test
mvn package
java -jar target/specitem-database-0.0.1-SNAPSHOT.jar 
```
You should see a message that the backend listens on `:8080`.
4. To run the frontend, go back to the root of the project, then change to the frontend folder: `cd frontend/specitem` and run: `npm install && npm start`
5. You can now visit `localhost:3000` and start interacting with the app.
