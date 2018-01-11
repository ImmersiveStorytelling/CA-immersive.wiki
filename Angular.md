Here we will explain the flow of the front end and to where it is implemented.

Mainly the app has the next flow;

1. Sign in / Sign up
2. List of projects of user
     * delete project
     * create new project
3. List of the measurement of each project when clicking on project in the list
     * measurement id
     * contributors
     * add/delete contributors (not implemented)
4. List of data of each measurement when clicking on measurement in the list.  
For each measurement unit:
     * time
     * data
          * value
          * unit

For development purpose, we created a fake db which is stored in the repo. To use the [database](https://github.com/ImmersiveStorytelling/CA-immersive/tree/master/Web/testdb), open git bash where it is stored. Type following commands:
* npm install -g json-server (only on init)
* json-server --watch db.json -p 4000
   