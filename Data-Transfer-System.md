The data transfer system will be responsible for transferring data between the weather station and the server. It will comprise of a HTTP client, HTTP server and a database interfacing system.

## [HTTP Client (dts-client)](//github.com/beasley-weather/dts-client)
The client will be responsible for querying the database local to the weather station at a fixed interval. The querying will be done using the weewx-orm library. During the query, the new data since previous query, will be extracted. The data will then be serialized and transferred to the central server over a POST HTTP request.

## [HTTP Server (dts-server)](//github.com/beasley-weather/dts-server)
The server will listen for incoming POST requests and parse binary data from the request. The data will be sent to the data interfacing system over a IPC socket.

## [Database Interfacing System (dts-agent)](//github.com/beasley-weather/dts-agent)
This system will listen connect to the IPC socket and listen for incoming data. When the data is received, it will be decoded and inserted into the database table.

## [Database Library](//github.com/beasley-weather/weewx-orm)
SQLAlchemy will be used as an ORM abstraction for the weewx database. This will make it possible to interface with the database at a much higher level than hand written SQL.