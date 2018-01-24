Here we explain the workings and deployment of the asp.net core backend. 

# Running the application

to run the backend on your local machine you must run following commands:

`cd /path/to/CA-immersive/Web`

`vagrant up`

`vagrant provision`

This command sequence will start a vagrant virtual machine with 3 docker containers and an nginx webserver installed.
The 3 docker containers consist of:
* a postgres container to hold the database
* a phppgadmin container to manage the database
* a asp.net container to contain the application

to test the app 2 scenarios are possible: 
* running vagrant provision and surfing to localhost:8080 ==> reaching the application trough nginx as in production
* cd into the immersive-API directory and executing dotnet run ==> for fast testing and development 

It should be noted that when using the last option the application still uses the database inside the vagrant machine.
This is possible as the vagrant machine exposes it's database on port 5432.
The vagrant machine also exposes phpgadmin to localhost 3000 to have an easy way to manage the database

***

# Database

As a database we use postgres note that any SQL database would do as long it is compatible with asp.net core. 
To interact with this database we use entity framework core. The structure of the database is thus completely described in code.  
The database is build as seen in following image: 
 ![database-scheme](https://github.com/ImmersiveStorytelling/CA-immersive/blob/master/web-documentation/database-schema.png)

***

# ASP.NET core web-API

The current program is a todo list. 
currently following REST api-endpoints are available:
* `/api/users` GET POST 
* `/api/projects` GET POST
* `/api/auth` POST ==> this endpoint is not finished and never tested

For the authentication endpoint and the users endpoint a Passwordhasher service has been created this does what the name implies and can also generate random salt. In the current usercontroller there is an example of it's usage.

The basics to login have been created but further development is needed. The idea being that the users can create a token to access certain parts of the api from a application they developed themselves. Also when a user logs in a cookie should make sure he stays logged in. 

Following endpoints should be created for further development of the api:
* `/api/units` GET POST PUSH DEL
* `/api/measurements` GET POST PUSH DEL
* `/api/measurementValues` GET POST  

These endpoints should be implemented following the REST methodology. 

To interact with the database a repository interface has been created. Also a repository class has been partially created. In this class everything that needs to be implemented throws a notImplementedExeption. 

Last but not least it should be noted that all endpoints should start with /api/. This is because hosting happens with an instance of nginx working as a reverse proxy that only forwards calls to /api/ to the backend. 
