# What is WeCare?


WeCare,is a web application developed to find various hospitals across USA. WeCare makes it easy and convenient to get the information of various hospitals in any state and city of the USA. It is very important to find the best hospitals nearby as health is the primary concern for everyone. Thus, WeCare provides a platform to get the best of details of every hospital available across the country. 

## Product Description:

WeCare will provide the details of the hospitals to the customer. It includes information about the hospital's rating, address, hospital type, contact details and many more. WeCare will search hospitals on the basis of search options provided to search hospitals on the basis of particular choice.

### Features that will be delivered:

1. Applying various filters while searching (Hospital Name, City and State).

2. Plotting Hospital location on Google Map (using Angular Google Maps Component).

3. Providing details about the hospital.

4. Applying sorting by rating given between 1 to 5 stars.

5. Contact form is included to solve customer issues or take feedback for further improvements.

### Future Scope(features that will be included later)

1. Adding doctors detail along with the hospital details.

2. Allowing customers to book the appointment with any doctor in any hospital.

3. Bookmarking the hospitals.

4. Expanding dataset and covering more regions.

## About

WeCare is built on all the latest technologies that include:
1. MongoDB
2. Node.js
3. Express.js
4. Angular
5. React

### MongoDB
MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need. MongoDB is a free and open-source cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with schemas. MongoDB is developed by MongoDB Inc., and is published under a combination of the GNU Affero General Public License and the Apache License.

**Why NoSQL?**

NoSQL systems are distributed, non-relational databases designed for large-scale data storage and for massively-parallel, high-performance data processing across a large number of commodity servers. They arose out of a need for agility, performance, and scale, and can support a wide set of use cases, including exploratory and predictive analytics in real-time. They arose out of a need for agility, performance, and scale, and can support a wide set of use cases, including exploratory and predictive analytics in real-time. Built by top internet companies to keep pace with the data deluge, NoSQL data base scales horizontally, and is designed to scale to hundreds of millions and even billions of users doing updates as well as reads.

### Node.js
Node.js is an open-source, cross-platform JavaScript run-time environment that executes JavaScript code server-side. Historically, JavaScript was used primarily for client-side scripting, in which scripts written in JavaScript are embedded in a webpage's HTML and run client-side by a JavaScript engine in the user's web browser.

### Express.js
Express.js, or simply Express, is a web application framework for Node.js, released as free and open-source software under the MIT License. It is designed for building web applications and APIs.It has been called the de facto standard server framework for Node.js.

### Angular
Angular (commonly referred to as "Angular 2+" or "Angular v2 and above") is a TypeScript-based open-source front-end web application platform led by the Angular Team at Google and by a community of individuals and corporations. Angular is a complete rewrite from the same team that built AngularJS.

### React
In computing, React (also known as React.js or ReactJS) is a JavaScript library for building user interfaces. It is maintained by Facebook and a community of individual developers and companies.React can be used as a base in the development of single-page or mobile applications. Complex React applications usually require the use of additional libraries for state management, routing, and interaction with an API.

## Functionality

MongoDB queries are used to access list of required details from the Database.

Documents: 4813

Fields : 20

Node.js Query example. Documents are returned on the basis of city name provided. Hospital Name and description is returned by the following query.

```JavaScript
//*1.Search by city 


var mongojs=require('mongojs');
var db=mongojs('Project',['hospital']);
db.hos.find({
		City:"EUFAULA"
	    },
            function(err,res){
				console.log(res);
	                     }
           );
```
The Service APIs are called whenever an event is hit on the User Interface.
Express APIs are written in node.js with callback functions to avoid any blocking, and allows other code to be run in the meantime.
``` JavaScript
var express = require('express');
var app=express();
var bodyParser = require('body-parser');
app.use(bodyParser.json());
var mongojs=require('mongojs');
var db = mongojs('Project',['hospital']);
app.use(express.static(__dirname)); //to tell server that this is root folder
//Service call for list users

app.get('/hospital',function(req,res){
		db.hospital.find(function(err,docs){res.json(docs);
})
});
app.listen(3000);
console.log("Running on port 3000");
```
# Help
* [MongoDB](https://docs.mongodb.com/)
* [Node.js](https://nodejs.org/en/docs/)
* [Express.js](https://expressjs.com/en/guide/routing.html)
* [Angular ](https://angular.io/docs)