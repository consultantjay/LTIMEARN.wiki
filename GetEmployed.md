# What is GetEmployed?

GetEmployed is a job portal that provides a platform to users to allow and browse jobs across different industries and companies.It allow user to find a best matched job that suits his skills

## Product Description:

This is an application for job search and discovery using MEAN Stack which allows user to search and list  

### Features to be delivered:

Features that will be delivered:
1 Auto Complete Searching (on company name)
2 Applying various filters while searching (location,package,skills)
3 Plotting Jobs location on Google Map (using Angular Google Maps Component)
4 Submitting or Uploading resume Online
5 User Profile that by which it can view his applied jobs
6. Sign in/sign up with validations and session management  
7. Logger Scheduler
8 Encryption and decryption
9 Dynamic Query Generation

Future Scope(or features that will be included later)
### Future Scope:
1 Admin Module that can view all jobs that a user had applied to
2 Featured Jobs
3 Jobs Suggestion 

***

## About

GetEmployed is collaboration of 4 new technologies:
1. MongoDB
2. Node.js
3. Express.js
4. Angular


## MongoDB

MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need. MongoDB is a free and open-source cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with schemas. MongoDB is developed by MongoDB Inc., and is published under a combination of the GNU Affero General Public License and the Apache License.

### Why No SQL?

When compared to relational databases, NoSQL databases are more scalable and provide superior performance, and their data model addresses several issues that the relational model is not designed to address:

1. Large volumes of rapidly changing structured, semi-structured, and unstructured data.
2. Agile sprints, quick schema iteration, and frequent code pushes.
3. Object-oriented programming that is easy to use and flexible.
4. Geographically distributed scale-out architecture instead of expensive, monolithic architecture.

### Coding standards used for MongoDB:

1. Consistency in naming conventions and existing styles in file.
2. Unit testing for each module.
3. Proper comments included wherever necessary.
4. ReStructured Text and Typesetting: Placing spaces between nested parentheticals and elements in JavaScript examples. 
   For example, prefering { [ a, a, a ] } over {[a,a,a]}.
5. Maintaining backwards compatibility.

## Node.js

Node.js is an open-source, cross-platform JavaScript run-time environment that executes JavaScript code server-side. Historically, JavaScript was used primarily for client-side scripting, in which scripts written in JavaScript are embedded in a webpage's HTML and run client-side by a JavaScript engine in the user's web browser.

### Coding standards used for Node.js:

1. Keep lines shorter than 80 characters.
2. Tab spaces must be 2 spaces.
3. Curly braces:
     Use:

    `  function(){`

      `..}`
    
      instead of:
    
     ` function()`

      `{..}`

4. Comma first:

     Use:

     `var alpha = [ 'A'``

                `, 'B'``

                `, 'C'``

                `]`

5. Using single quotes for strings.
6. Callback should be the last argument in list.
7. Always create a new Error object with your message. Don't just return a string message to the callback. Stack traces 
   are handy.
8. Naming conventions:
  
   - Use UpperCamelCase for class names.
   - Use lowerCamelCase for identifiers.
9. Create logger using npmlog utility.
10. null, undefined:
    Don't set things to undefined. Reserve that value to mean "not yet set to anything.
    Boolean objects are forbidden.
   
## Express.js

Express.js, or simply Express, is a web application framework for Node.js, released as free and open-source software under the MIT License. It is designed for building web applications and APIs.It has been called the de facto standard server framework for Node.js.

### Coding standards used for Express.js:

1. 2 spaces – for indentation
2. Single quotes for strings
3. No semicolons
4. No unused variables
5. Always use === instead of == – but obj == null is allowed to check null || undefined.

## Angular

Angular (commonly referred to as "Angular 2+" or "Angular v2 and above") is a TypeScript-based open-source front-end web application platform led by the Angular Team at Google and by a community of individuals and corporations. Angular is a complete rewrite from the same team that built AngularJS.

### Coding standards used for Angular:

1. Proper naming conventions should be used for file structure.
2. Single responsibility feature should be used, which makes the application cleaner, easy to read and maintain.
3. Proper naming naming conventions across the project is vital for maintaining consistency. 
4. Bootstrapping: Avoid putting app logic in main.ts. Instead, consider placing it in a component or service.
5. Directive selectors: lower camel case for naming the selectors of directives.
6. Unit test file names: Naming test specification files the same as the component they test.
7. Coding conventions
   Classes: Upper camel case when naming classes.
   Constants: Declaring variables with const if their values should not change during the application lifetime.
   Properties and methods: Lower camel case to name properties and methods.

## React

In computing, React (also known as React.js or ReactJS) is a JavaScript library for building user interfaces. It is maintained by Facebook and a community of individual developers and companies.React can be used as a base in the development of single-page or mobile applications. Complex React applications usually require the use of additional libraries for state management, routing, and interaction with an API.

***

## Functionality:

MongoDB queries are used to access list of required details from the Database.
    * Documents: 22000
    * Fields : 18

Node.js Query example. 
Documents are returned on the basis of city name provided. Business Name and description is returned by the following query.
```javascript
var mongojs =  require('mongojs');
var db = mongojs('LTI',['Jobs']);
db.Jobs.aggregate([{
  $match:{
    "jobslocation_address":"Mumbai"
  }],
  
  function(err, docs){
     res.json(docs);
  } 
});
```

The REST APIs are called whenever an event is hit on the User Interface. Express APIs are written in Nodejs with callback functions to avoid any blocking, and allows other code to be run in the meantime. Express APIs are routing and middle ware web framework.
```javascript
var express = require('express');
var app = express();
var bodyParser = require('body-parser');
app.use(bodyParser.json());
var mongojs = require('mongojs');
var db = mongojs('LTI',['Jobs']);

//Search Jobs by joblocation_address:
app.get('/:address', function(req, res){
   var name = req.params.address;
   db.Jobs.aggregate([ 
      { $match: {$joblocation_address:name} },
      function(err, docs){
         res.json(docs);
      } 
   );
});
app.listen(3000);
console.log("Server is running on port 3000...");
```
# HELP
  * [MongoDB](https://docs.mongodb.com/manual/tutorial/)
  * [Node.js](https://nodejs.org/en/docs/)
  * [Express.js](https://expressjs.com/en/api.html)
  * [Angular](https://angular.io/)
