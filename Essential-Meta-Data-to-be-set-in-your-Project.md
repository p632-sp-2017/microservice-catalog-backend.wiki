This project is meant for a Spring Boot application, since self register requires certain Meta Data for it to be able to register the service in the catalog. All the below flags should be entered in ```application.properties``` file


### Flags:

MongoDB uri:

    spring.data.mongodb.uri= __url__

If the Mongo DB is hosted on server, you need to specify the location where it is hosted for example (spring.data.mongodb.uri=mongodb://silo.soic.indiana.edu:45678/p632e) else by default, it will assume mongo service is running locally.

Server Port

    server.port = _portnumber_

In order to be able to construct a valid reachable URL, the jar also reads the ```server.port``` flag from the ```application.properties``` file. If not provided, it assumes the port to be ```8080```. In this case, you need to modify the front end application to run on some other port. In your project it is set to port 8081.


