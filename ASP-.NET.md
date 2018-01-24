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
***

# Database

As a database we use postgres note that any SQL database would do as long it is compatible with asp.net core. 
To interact with this database we use entity framework core. The structure of the database is thus completely described in code.   