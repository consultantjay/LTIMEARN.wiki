# What is Travante? 
Travante,is a web application developed to explore various hotels along with its details across India. It provides location, rating of multiple hotels across the country. One of the greatest pleasures of travel is taking in gorgeous scenery not normally encountered in daily life. The icing on this cake: Staying at a hotel that lets you savor these views even longer. Travante helps you to find such hotels. 

# Product Description: 

Travante will provide all necessary information required by the customer. It will search hotels on the basis of hotel name, city and rating. 


# Features that will be delivered: 
1.Applying various filters while searching (Hotel Name, City , Hotel Star Rating which can be sorted according to user) 

2.Plotting hotel location on Google Map (using Angular Google Maps Component) 

3.Providing Various informative fields 


# Future Scope(features that will be included later) 
1.Booking hotels 

2.API to Mail the required information

3.Login module to add more hotel details 


# About 
Travante is built on all the latest technologies that include:
1.	MongoDB
2.	Node.js
3.	Express.js
4.	Angular

# MongoDB 
MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need. MongoDB is a free and open-source cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with schemas. MongoDB is developed by MongoDB Inc., and is published under a combination of the GNU Affero General Public License and the Apache License. 
# Why NoSQL? 
NoSQL systems are distributed, non-relational databases designed for large-scale data storage and for massively-parallel, high-performance data processing across a large number of commodity servers. They arose out of a need for agility, performance, and scale, and can support a wide set of use cases, including exploratory and predictive analytics in real-time. They arose out of a need for agility, performance, and scale, and can support a wide set of use cases, including exploratory and predictive analytics in real-time. Built by top internet companies to keep pace with the data deluge, NoSQL data base scales horizontally, and is designed to scale to hundreds of millions and even billions of users doing updates as well as reads.
#  Node.js 
Node.js is an open-source, cross-platform JavaScript run-time environment that executes JavaScript code server-side. Historically, JavaScript was used primarily for client-side scripting, in which scripts written in JavaScript are embedded in a webpage's HTML and run client-side by a JavaScript engine in the user's web browser. 
# Express.js 
Express.js, or simply Express, is a web application framework for Node.js, released as free and open-source software under the MIT License. It is designed for building web applications and APIs.It has been called the de facto standard server framework for Node.js. 
# Angular
 Angular (commonly referred to as "Angular 2+" or "Angular v2 and above") is a TypeScript-based open-source front-end web application platform led by the Angular Team at Google and by a community of individuals and corporations. Angular is a complete rewrite from the same team that built AngularJS. 
# React 
In computing, React (also known as React.js or ReactJS) is a JavaScript library for building user interfaces. It is maintained by Facebook and a community of individual developers and companies.React can be used as a base in the development of single-page or mobile applications. Complex React applications usually require the use of additional libraries for state management, routing, and interaction with an API.Functionality



 MongoDB queries are used to access list of required details from the Database. 

Documents: 4913 

Fields : 20 


Node.js Query example. 
Documents are returned on the basis of city name and rating provided. Hotel Name and description is returned by the following query. 


//*1.Search by city and hotel star rating

    var mongojs=require('mongojs');
    var db=mongojs('Pro',['trip']);
        db.trip.aggregate([{$match:{$and:[{city:"Udaipur"},{hotel_star_rating:5}]}},
             {$project: area:1,hotel_star_rating:1,area:1,property_name:1,_id:0,city:1}}], function(err,res) { 
                          console.log(res); }); 


The Service APIs are called whenever an event is hit on the User Interface. Express APIs are written in node.js with callback functions to avoid any blocking, and allows other code to be run in the meantime.


 var express = require('express'); 

    var app=express();
    var bodyParser = require('body-parser'); 
    app.use(bodyParser.json()); 
    var mongojs=require('mongojs');
    var db = mongojs('Pro',['trip']); 
    app.use(express.static(__dirname)); //to tell server that this is root folder
 
     //Service call for all hotels according to city and rating 

      app.get('/hotel_list/cityRating/:city/:rating',function(req,res) { console.log(req.params.city) 
                db.trip.aggregate([{$match:{$and:[{city:req.params.city}, 
                  {hotel_star_rating:parseInt(req.params.rating)}]}}, 
                        {$project:{area:1,hotel_star_rating:1,area:1,property_name:1,_id:0,city:1}}],function(err,docs){ 
                         res.json(docs); });
                          });
                         app.listen(8087);
       console.log("Running on port 8087");

