# jsNodePlotter app 

## Project overview

The aim of the project was to develop web based application, capable of displaying real-time refreshing charts of incoming data. The application was written in AngularJS technology, backend is hosted on NodeJS, the whole system was contenerized using Docker and hosted in Azure.

## Technology stack

1. Web interface - AngularJS 
2. Backend - Node JS (written using ECMA2016 standard, transpiled to 2015 (for VSCode debugging) (deprecated already, refreshing TODO)
3. NoSql MongoDB - data storage. 
4. Docker - contenerization of the app with its dependencies. 

## Interesting aspects of the application

1. Docker:
 - Dockerization of NodeJS application with dependencies
 - Docker-Compose used for initialization of separate containers with application, database and testing application
 - Networking between containers (server-client relation between two applications run in separate containers)
2. Mongo CRUD handling using clear JS
3. Plotting (using plotly for multi-Y axis live data presentation)
4. Socket communication between JS applications (socket.io). 
 