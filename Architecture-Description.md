## Description

The architecture of the system will be separated into three tiers as shown in the diagram below.

***

**_The top tier_** is the client application which for the purpose of this project will be a web application designed using the React JavaScript framework, HTML5 and CSS3. This tier is the only one end users will be able to directly interact with through the user interface.

***

**_The second tier_** is a RESTful web service that will manage all requests initiated by an end user or through the top tier or requests made by the app "controller" . Depending on the request , a web service method will either : 
1. Retrieve data using a SQL query from the Database and then return the result as a JSON(JavaScript Object Notation) to the top tier or
2. Update the database with data using a SQL query. Note: 'Update' as used here refers to first time creation or modification of already existing data
3. Delete data from the database.


***

_**The third tier**_ is the Database . The database is a POSTGRESQL database and will store all data relevant to the system.


***

Note the second and third tier will exist in the uOttawa Environment and ultimately managed by the IT department of the school. Placing the second and third  tier in a uOttawa environment ensures that the existing security standards are followed and access can only be made by an authorized client.


![](https://github.com/merekorlowski/engineering-outreach/blob/master/resources/images/architecture.png)
![](https://github.com/merekorlowski/engineering-outreach/blob/master/resources/images/deployment_diagram.png)