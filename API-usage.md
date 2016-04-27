# API usage

The sample instance is available at [http://pik-project.herokuapp.com/](http://pik-project.herokuapp.com/). **POST** request should contain a message body of type *application/json*.

## GET
**/user** - returns a list of registered users

## POST
**/user** - registers a new user by specifying a dictionary with fields *id* and *name*
```
{"id":"test_id","name":"test_password"}
```