# Lecture Monday second week

Client -> server

Server becomes client 
 
Server client -> (JSON or API)

1. Initialize package JSON 	(and say yes to all questions): npm init -y

2. To install express, in your terminal type ‘npm i -S express (or any library)’

3. To install dotenv: npm i -S dotenv

Nodemon is preferred over npm start, because nodemon listens for changes and refreshes when changes are present. npm start is closer to opening an INDEX.HTML file. 

## server.js:

‘Use strict’;
 Const express = require(‘express’); //library that allows server setup
 Const cors = require(‘cors’);
 app.use(‘cors’) //tells browser that it is ok to communicate with the domain that the js isn’t running. This 
tells the browser that you want the client domain to be able to make server requests. 

 require(‘dotenv’).config(); //library that allows us to talk to .env file
 Const app = express(); //this initializes express server
 Const PORT = process.env.PORT || 3000 //(env file: PORT=3000)
 app.listen(PORT, () => console.log(`listening on ${PORT}`));  //this starts our express server

Try catch block: 
Try{
//code to try 
}
Catch{
console.error(‘something’)
}

//route for lab

app.get(‘/location’, (request, response) => { 
response.send(‘I like pizza’);
});
