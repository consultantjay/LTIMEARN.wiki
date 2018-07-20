# BookMyDoctor

BookMyDoctor will help the Pune City by providing facility to book their appointment with the doctor conveniently. People can search Doctors on the basis of Specializations, Qualifications and Area to fix their Appointment.

### Features that will be delivered:
1. Clean and Simple to navigate Patient friendly User Interface. 
1. Applying various filters while searching (Name, Specialization, Qualification and Area)
2. Plotting Clinic location on Google Map (using Angular Google Maps Component)
3. Booking an Appointment with the doctor.
4. Your Booking Details will be sent through SMS.

### Future Scope(features that will be included later)

1. Live meeting with the Doctor over video call.
2. Dashboard for doctors where they can maintain their profiles.
3. Dashboard for patient's activities.
4. Payment Gateway Integration.
5. Expanding dataset and covering more regions.


## About

BookMyDoctor is built on all the latest technologies which includes:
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

Documents: 936

Fields : 11

Node.js Query example. Documents are returned on the basis of Doctor's Name provided. All rest details will be returned by the following query.

```JavaScript
  1.Search by name.

      var mongojs = require('mongojs');
      var db = mongojs('final',['doctor']);
      db.doctor.find( {name:"DR GUPTA AJAY"},
                      {_id:0,name:1,qualification:1, specialization:1,area:1},
                        function(err,res){
                        console.log(res)
                        }
                      );
```
The Service APIs are called whenever an event is hit on the User Interface.
Express APIs are written in nodejs with callback functions to avoid any blocking, and allows other code to be run in the meantime.
Express APIs are routing and middle ware web framework.
``` JavaScript
var express = require('express');
var cors = require('cors');
var app = express();
var bodyParser = require('body-parser');
app.use(bodyParser.json());
app.use(cors());
var mongojs = require('mongojs');
var db = mongojs('final',['doctor']);
app.use(express.static(__dirname));
//service call for list users

    // Data By Name
    app.get('/searchByName/:name',function(req,res){
    db.doctor.find({"name":req.params.name},function(err,docs){res.json(docs);})
    });

    // Data By Area
    app.get('/searchByArea/:area',function(req,res){
    console.log(req.params.area);
    db.doctor.find({"area":req.params.area},function(err,docs){res.json(docs);})
    });

    //Data By Qualification
    app.get('/searchByQual/:qualification',function(req,res){
    console.log(req.params.qualification);
    db.doctor.find({"qualification":req.params.qualification},function(err,docs){res.json(docs);})
    });

app.listen(3001);
console.log("server Running on port 3001");

```
# Help
* [MongoDB](https://docs.mongodb.com/)
* [Node.js](https://nodejs.org/en/docs/)
* [Express.js](https://expressjs.com/en/guide/routing.html)
* [Angular ](https://angular.io/docs)