The data transfer system will be responsible for transferring data between the weather station and the server. It will comprise of a HTTP client, HTTP server and a database interfacing system.

## HTTP Client
The client will issue a POST request along with binary data to the server.

## HTTP Server
The server will listen for incoming POST requests and parse binary data from the request. The data will be sent to the data interfacing system over a IPC socket.

## Database Interfacing System
This system will listen connect to the IPC socket and listen for incoming data. When the data is received, it will be decoded and inserted into the database table.

## Database Library
SQLAlchemy will be used as an ORM abstraction for the weewx database. This will make it possible to interface with the database at a much higher level.