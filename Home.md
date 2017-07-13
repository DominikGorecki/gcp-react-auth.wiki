# The Goal
A completely **stateless** NodeJs/react application that has full support for user authentication: username and password and oAuth. 

## Solution details
This application is created to work on the Google Cloud Platform:
* DataStore - stores the server-side user data
* AppEngine - Serves the nodejs application

However, you can very easily host the same nodejs application on any VM/infrastructure that can serve nodejs. As well, DataStore can very easily be modified to work with Mongo or even a relational DB like MySQL or PostgreSQL. 