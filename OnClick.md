# What is OnClick?


OnClick,is a web application developed to explore various categories across USA. People can search business on the basis of State, City,Name of the Business and Categories and help them find a favourable place to visit according to their needs. It provides all required information like ratings, reviews, address along with the location on Google Map of the business where the business do not have their own website.

## Product Description:

OnClick will provide the relevant details required by the customer. It includes information of various categories located in USA. OnClick will explore on the basis of search options provided.

### Features that will be delivered:

1. Applying various filters while searching (Name of the shop/hospital/restaurant/resort,categories,state,city).
2. Locate your selected business category on Google map using markers.
3. Applying sorting by rating given between 1 to 5 stars.
4. Login/Signup is also provided.
5. Filter your categories by searching criteria.
6. Dashboard for listings where they can provide their advance details.

### Future Scope(features that will be included later)

1. Feature of bookmarking your favourite listing.
2. Dashboard for users activities.
3. Expanding dataset and covering more regions and categories.
4. Expanding dataset and providing more features of listing and online booking.


## About

OnClick is built on all the latest technologies that include:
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

Documents: 5499

Fields : 13

Node.js Query example. Documents are returned on the basis of city name provided. Business Name and description is returned by the following query.

```JavaScript
  1.Search by city.

      var mongojs = require('mongojs');
      var db = mongojs('YELP',['yelp']);
      var cityVal = "Phoenix"
      db.yelp.aggregate([{
                         $match:{city:cityVal}},
                         {$project:{name:1,address:1,city:1,state:1,stars:1,is_open:1}}],
                         function(err,res){
                         console.log(res);
                         });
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
var db = mongojs('YELP',['yelp']);
app.use(express.static(__dirname));
//service call for list users

app.get('/list',function(req,res){console.log(req.params.categories);
    db.yelp.aggregate([{$match:{}},{$project:{_id:0}}],function(err,docs){res.json(docs);})
});

app.get('/list/:id',function(req,res){ var uid=req.params.id; console.log(uid);
    db.yelp.aggregate([{$match:{"business_id":uid}},{$project:{_id:0}}],function(err,docs){res.json(docs);})
});
app.listen(3001);
console.log("server Running on port 3001");

```
# Help
* [MongoDB](https://docs.mongodb.com/)
* [Node.js](https://nodejs.org/en/docs/)
* [Express.js](https://expressjs.com/en/guide/routing.html)
* [Angular ](https://angular.io/docs)