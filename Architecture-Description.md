## Description

The architecture of the system will be separated into 4 tiers as shown in the diagram below.

### Production Architecture

![Production Architecture](https://github.com/merekorlowski/taskwipe/blob/master/resources/images/architecture/production_architecture.png)

***

**_The top tier_** is the client application which for the purpose of this project will be a web application designed using the React JavaScript framework, HTML5 and CSS3. This front end application will be hosted using a Node (Express) Web server. This tier is the only one end users will be able to directly interact with through the user interface.

***

**_The second tier_** is a Java RESTful Web service that will manage all requests initiated by an end user or through the top tier or requests made by the application "controller". Depending on the request, a web service method will either: 
1. **GET:** Retrieve data from the database by calling the Data Access Object (DAO) server, manipulate the data and send it back to the client as a JSON (JavaScript Object Notation).
2. **POST:** Send data to the DAO server. 
3. **PUT:** Send an update to the DAO server. 
4. **DELETE:** Send a delete request to the DAO server. 


***

**_The third tier_** is a Data Access Object (DAO) that will handle retrieving data from the database and sending it back to the RESTfull Web service. This server will not however manipulate the way the data is structure.


***

**_The fourth tier_** is the Database. The database is a PostgreSQL database and will store all data relevant to the system.


***

Note the second, third and fourth tiers will exist in the uOttawa Environment and will ultimately be managed by the IT department of the faculty. Placing the second and third  tier in a uOttawa environment ensures that the existing security standards are followed and access can only be made by an authorized client.

### Temporary Development Architecture

![Temporary Development Architecture](https://github.com/merekorlowski/taskwipe/blob/master/resources/images/architecture/temporary_development_architecture.png)

***

**_The top tier_** is the client application which for the purpose of this project will be a web application designed using the React JavaScript framework, HTML5 and CSS3. This front end application will be hosted using a Node (Express) Web server. This tier is the only one end users will be able to directly interact with through the user interface.

***

**_The second tier_** is an Express RESTful Web service that will manage all requests initiated by an end user or through the top tier or requests made by the application "controller". Depending on the request, a web service method will either: 
1. **GET:** Retrieve data from the database, manipulate the data and send it back to the client as a JSON (JavaScript Object Notation).
2. **POST:** Save a new element in the database. 
3. **PUT:** Update an element in the database. 
4. **DELETE:** Delete an element from the database. 


***

**_The third tier_** is the Database. The database is a PostgreSQL database and will store all data relevant to the system.

***