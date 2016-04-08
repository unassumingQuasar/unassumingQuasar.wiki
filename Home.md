Welcome to the unassumingQuasar wiki!

Dinner Party is a group project being done at Hack Reactor.

Our tech stack:
* React
* Redux
* Postgres
* Node/Express


To develop the front-end, first make sure to be in the client directory and:
```
npm install
```
Then, make sure to install webpack-dev-server:
```
npm install webpack-dev-server -g
```
Then, make sure to be in the client directory and run:
```
npm run start
```
This will run the webpack-dev-server and give start a local server that will reflect the changes you make


For the back end, set up postgreSQL with [this](https://www.codefellows.org/blog/three-battle-tested-ways-to-install-postgresql)

Then after following all of the instructions, run the command:
```
createdb dinnerParty
```
Then run postgreSQL with the command:
```
psql
```
To see all of the databases:
```
\l
```
To select the proper database:
```
\connect dinnerParty
```

To show all tables of database:
```
\dt
```

