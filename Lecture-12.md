There are three ways to send things to the server

request.query
, 
request.body

and 

request.params!

request.prams uses the unique ID of an object to create a unique route. 
```
index.ejs: <a href='/page/unique_id/>
```
ex: myfavoriteanimals.com/cats/cat_1

with ejs: //this changes 'View Details' into an active link that uses uniqueId


```
<a href="/page/<%= uniqueID %>"/> View Details </a>
```
access the database:
```
const taskId = request.params.task_id;

const sql = 'SELECT * FROM tasks WHERE id=$1;'
const values = [taskId];
```
display information from the database:
```
client.query(sql, values){
  .then(sqlResults => {
   response.render('pages/detail-view', {task:sqlResults.rows[0]})
} .catch{}

```
redirect instead of rendering, for usability 

//look through demo code to finish notes
